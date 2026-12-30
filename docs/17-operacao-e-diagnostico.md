# 17. Operação e diagnóstico

**O que você vai aprender:** a encontrar a causa de uma falha sem adivinhar e a perceber problemas antes que os clientes liguem.
**Antes de começar:** as etapas do [capítulo 14](14-a-vida-de-uma-requisicao.md) e as ferramentas do [capítulo 15](15-captura-de-trafego.md).

---

## 17.1 "Caiu tudo"

São 9h de segunda. Ana liga: "caiu tudo!". A reação natural é reiniciar o roteador, depois o servidor, depois trocar um cabo. Às vezes funciona, e ninguém fica sabendo por quê. Na semana seguinte, cai de novo.

Bob faz diferente. Antes de tocar em qualquer coisa, pergunta:

- **O que, exatamente?** A loja não abre, ou nada abre?
- **Quem?** Só o seu notebook ou todos? Só o Wi-Fi?
- **Desde quando?** Sempre ou às vezes?
- **O que mudou?** Alguém atualizou, trocou, mexeu?

Em dois minutos, "caiu tudo" virou "desde ontem à noite, depois da manutenção, a loja não abre para ninguém, mas outros sites abrem". Metade das causas possíveis foi eliminada sem um único comando.

O método inteiro cabe em seis passos: **definir** o problema, perguntar o que **mudou**, **delimitar** o alcance, formular uma **hipótese** e testá-la, mudar **uma coisa por vez** e, no fim, **confirmar e registrar**. O quarto passo tem uma sutileza: escolha o teste que melhor **derrubaria** sua hipótese, não o que a confirmaria. É fácil achar indícios do que já se acredita.

O quinto protege você de si mesmo. Se três coisas mudaram e o problema sumiu, você não sabe qual delas resolveu nem se as outras duas criaram outro defeito.

### Por onde começar na pilha

- **De baixo para cima**, do cabo à aplicação: quando nada funciona.
- **De cima para baixo**: quando só uma aplicação falha.
- **Dividindo ao meio**: teste algo no centro da pilha, como o `ping`. Se passar, tudo abaixo está bom, e você sobe. Se falhar, desce. É como procurar uma palavra no dicionário abrindo pelo meio.

---

## 17.2 Uma pergunta por camada

| Camada | Pergunta | Comando | Sinal de problema |
|---|---|---|---|
| Enlace | A interface está ativa? | `ip -s link` | `DOWN`, erros crescendo |
| Vizinhança | O gateway responde? | `ip neigh` | `FAILED` |
| Rede | Tenho IP e rota? | `ip route get 1.1.1.1` | Sem rota, ou interface errada |
| Caminho | Onde se perde? | `mtr -n 1.1.1.1` | Perda que **continua até o fim** |
| DNS | O nome resolve? | `dig loja.exemplo` | `SERVFAIL`, `NXDOMAIN`, demora |
| Transporte | A porta abre? | `nc -vz loja.exemplo 443` | Recusada, ou sem resposta |
| TLS | O certificado vale? | `openssl s_client -connect loja.exemplo:443 -servername loja.exemplo` | Vencido, nome errado |
| Aplicação | O que ela responde? | `curl -v https://loja.exemplo` | 4xx, 5xx, demora |

Uma distinção resolve sozinha muitos casos, e você a conhece do capítulo 10:

- **`Connection refused`**: alguém respondeu "não". O caminho funciona, a máquina está viva, e o **serviço** não está escutando ali.
- **`Connection timed out`**: ninguém respondeu. Pense em firewall, rota ou máquina desligada.

A primeira manda você olhar dentro do servidor. A segunda, o caminho até ele.

---

## 17.3 Conectividade, sem se enganar

```bash
ping -c 20 192.168.0.1      # a rede local
ping -c 20 1.1.1.1          # a Internet
mtr -rwn -c 50 1.1.1.1      # perda e atraso em cada salto
```

O `mtr` junta `ping` e `traceroute`, e sua saída engana quem a lê depressa:

```
                 Perda   Média
1. 192.168.0.1    0%      2 ms
2. 100.64.0.1     0%      6 ms
3. 198.51.100.9  60%      9 ms
4. 203.0.113.4    0%     11 ms
5. 1.1.1.1        0%     12 ms
```

Parece que o salto 3 perde 60% dos pacotes. Mas os saltos 4 e 5 só recebem o que **passa pelo 3**, e não perdem nada. Logo, o 3 encaminha bem; apenas limita as respostas ICMP que ele mesmo gera. Perda real aparece em um salto **e em todos os seguintes**.

Lembre também que a ida e a volta podem usar caminhos diferentes. O `mtr` mostra só a ida. Se puder, teste dos dois lados.

Outro caso traiçoeiro: o `ping` funciona, páginas pequenas abrem, e envios grandes travam. Suspeite do MTU (capítulo 7) e teste com um pacote do tamanho máximo, proibindo a fragmentação:

```bash
ping -M do -s 1472 1.1.1.1  # 1472 + 8 (ICMP) + 20 (IP) = 1500
```

### Medir a vazão

Um cliente diz que "a rede é lenta". A rede, ou o servidor dele? O `iperf3` separa as duas coisas, pois gera tráfego entre duas máquinas **suas**, sem disco nem aplicação envolvidos:

```bash
iperf3 -s                   # em uma das máquinas
iperf3 -c IP -P 4           # na outra, com 4 conexões em paralelo
```

Por que quatro? Uma única conexão TCP às vezes não enche um enlace rápido, por limite de janela ou por uma perda ocasional. Ignore os primeiros segundos, em que a partida lenta puxa a média para baixo, e teste por cabo; senão, medirá o Wi-Fi.

Mesmo um resultado ótimo pode não resolver a queixa. Acima de certo ponto, uma chamada depende de **latência, jitter e perda**, e não de megabits. Pergunte o que a pessoa sente: demora a começar, trava no meio ou corta?

### Lento, com enlace folgado

| Causa | Exemplo |
|---|---|
| **Desequilíbrio** | Enlace de 1 Gbps e servidor sem CPU para acompanhar |
| **Sobrecarga sincronizada** | A energia volta, e centenas de máquinas pedem DHCP e arquivos ao mesmo tempo |
| **Ajuste ruim** | Memória pequena demais limita a janela do TCP |
| **Prazo mal escolhido** | Curto, gera reenvios inúteis; longo, demora a reagir |

---

## 17.4 DNS: o suspeito habitual

```bash
dig loja.exemplo                # pelo resolvedor configurado
dig @1.1.1.1 loja.exemplo       # por outro resolvedor
dig +trace loja.exemplo         # desde a raiz
getent hosts loja.exemplo       # como os programas veem, incluindo /etc/hosts
```

A força está em **comparar**. Cada par de respostas elimina uma parte do caminho:

| Resultado | Interprete |
|---|---|
| `NXDOMAIN` | O nome não existe: erro de digitação ou registro ausente |
| `SERVFAIL` | O resolvedor não conseguiu concluir: autoritativo fora do ar ou DNSSEC inválido |
| Um resolvedor responde, e outro não | Cache antigo ou filtro |
| `dig` certo e programa errado | `/etc/hosts`, cache local ou DNS próprio do navegador |

---

## 17.5 Logs: o diário do servidor

Um **log** é um registro do que aconteceu, quando, onde e com quem.

```bash
journalctl -u nginx --since "10 min ago"    # um serviço, em um período
journalctl -p err -b                        # erros desde que a máquina ligou
tail -f /var/log/nginx/access.log           # ao vivo
```

Bons logs são preparados **antes** do problema. Quatro cuidados fazem a diferença:

- **Formato estruturado**, como JSON, que permite perguntar "todos os erros 500 do cliente X" sem malabarismo.
- **Identificador de requisição.** Um pedido da Carla passa pelo proxy, pela aplicação e pelo banco. Se os três registram o mesmo número, uma busca reconstrói a viagem.
- **Relógios sincronizados** pelo protocolo **NTP** (*Network Time Protocol*), com o fuso registrado. Com três segundos de diferença entre máquinas, o efeito aparece antes da causa.
- **Sem segredos.** Senhas, tokens e dados pessoais desnecessários não entram. Muita gente lê logs.

Aqui eles servem para consertar. O capítulo 24 usa os mesmos registros para investigar invasões.

---

## 17.6 Métricas: ver a tendência

Um log conta **um evento**. Uma **métrica** é um número ao longo do tempo, e mostra que o disco vai encher na quinta-feira.

Quem as fornece? Nos equipamentos, um pequeno programa chamado **agente** guarda configuração, estado (vizinhos, rotas) e estatísticas (pacotes, erros, descartes). Um **servidor de gerência** pergunta a ele de tempos em tempos, por protocolos como o SNMP (capítulo 8). O agente também pode avisar por conta própria quando algo grave ocorre, como um enlace que cai; esse aviso se chama ***trap***. Perguntar garante dados regulares; avisar garante rapidez. Usam-se os dois.

Para saber **quem** está consumindo o enlace, há os **fluxos** (padrão **IPFIX**): resumos do tipo "este IP falou com aquele, nesta porta, tantos bytes". Comparados a uma captura, são como a conta telefônica diante da gravação das ligações: dizem quem ligou e por quanto tempo, custam pouco e não revelam o que foi dito.

### O que acompanhar

Quatro sinais cobrem quase tudo:

| Sinal | Na loja |
|---|---|
| **Latência** | Tempo de resposta das páginas |
| **Tráfego** | Pedidos por segundo |
| **Erros** | Percentual de respostas 5xx |
| **Saturação** | O recurso mais próximo do limite: disco, memória, enlace |

### A média que não aconteceu com ninguém

De cem pedidos, 95 levam 50 ms e 5 levam 4.000 ms. A média é (95 × 50 + 5 × 4.000) ÷ 100 = **247,5 ms**. O painel mostra "247 ms, tudo bem". Só que nenhum cliente viveu 247 ms: quase todos tiveram uma loja ótima, e um em cada vinte esperou quatro segundos, talvez na hora de pagar.

**Percentis** contam essa história. O **p50**, ou mediana, é o valor que metade dos pedidos não ultrapassa: 50 ms. O **p99**, o que 99% não ultrapassam: 4.000 ms. O p50 descreve a experiência típica, e o p99, a de quem está sofrendo.

### Linha de base e alertas

200 ms é muito? Depende do que é normal. Guarde o retrato de uma semana comum, a **linha de base**. Sem ela, no dia do problema, todo número parece suspeito.

Sobre os alertas, a tentação é criar um para cada métrica. Em um mês, chegam cinquenta por dia, e ninguém mais lê. Alerte sobre **sintomas que o cliente sente**, como "mais de 1% de erros nos últimos 10 minutos", e use as demais métricas para investigar. Ajuda definir uma meta, o **SLO** (*Service Level Objective*): "99,9% dos pedidos sem erro no mês". E aplique uma regra: se um alerta tocou e ninguém precisou fazer nada, corrija-o ou apague-o.

---

## 17.7 Três segundas-feiras

**A primeira: a manutenção.** Voltemos à ligação da Ana. Outros sites abrem, então a rede do escritório está bem. Bob começa pelo meio:

```
$ dig +short loja.exemplo          → 192.0.2.80          nome certo
$ ping -c 3 192.0.2.80             → responde            caminho e máquina bons
$ nc -vz loja.exemplo 443          → Connection refused  o serviço não escuta ali
```

"Recusada" o leva para dentro do servidor:

```
$ ss -tlnp | grep 443
LISTEN  127.0.0.1:443   users:(("nginx",pid=812))
```

O processo está vivo, mas escuta só para a própria máquina. A nova configuração mudou o endereço. Correção em um minuto, sem reiniciar nada. Bob registra a causa e acrescenta à rotina de manutenção um teste **feito de fora**.

**A segunda: "a Internet caiu".** Nenhum site abre no escritório. `ping 192.168.0.1` responde; `ping 1.1.1.1`, também. Então há Internet. `dig loja.exemplo` não responde, e `dig @1.1.1.1 loja.exemplo`, sim. O defeito é do **resolvedor** configurado. Contorno: trocar de resolvedor no DHCP. Lição: ter dois.

**A terceira: lento só à noite.** Até o roteador, 2 ms sempre. Até a Internet, 15 ms de dia e 280 ms às 22h. É o padrão de **fila** dos capítulos 2 e 11. O que roda às 22h? O backup. Bob poderia culpar o provedor, mas testa a hipótese: pausa o backup, e o `ping` volta a 15. Limita a taxa dele, e o problema some.

Nos três casos, os usuários descreveram a mesma coisa: "não funciona". A diferença estava nas perguntas.

---

## 17.8 Trabalhar para que a segunda-feira seja tranquila

Boa parte do diagnóstico é preparada com antecedência. Bob adota alguns hábitos:

- [ ] Diagrama da rede e lista de equipamentos atualizados
- [ ] Configurações com cópia e histórico, para comparar o antes e o depois
- [ ] Toda mudança com horário combinado e plano de **retorno**
- [ ] Validade de certificados e domínios monitorada
- [ ] Capacidade acompanhada antes de esgotar
- [ ] Análise **sem culpados** depois de cada falha

O último item é o que sustenta os outros. Se quem errou é punido, os próximos erros serão escondidos. A pergunta produtiva não é "quem fez isso?", e sim "por que foi possível fazer isso sem que nada avisasse?".

---

## Resumo

- Defina, delimite, pergunte o que mudou e teste uma hipótese por vez.
- "Recusada" leva ao servidor; silêncio leva ao caminho.
- Perda só conta se persistir até o destino.
- Logs explicam eventos, métricas mostram tendências, e a linha de base dá sentido a ambos.
- Percentis revelam quem a média esconde.

## Exercícios

Nos casos 1 a 4, diga a camada provável e o **próximo teste**.

1. `ip neigh` mostra o gateway como `FAILED`.
2. O `curl` acusa certificado vencido. Ontem funcionava.
3. O site abre por cabo e trava no Wi-Fi, em um cômodo.
4. `nc` para a porta 443 dá tempo esgotado, mas o `ping` para o mesmo servidor responde.
5. De 200 pedidos, 190 levam 100 ms e 10 levam 3.000 ms. Calcule a média, o p50 e o p99. Qual deles você mostraria a Ana, e por quê?

<details><summary>Respostas</summary>

1. Enlace. Veja `ip -s link` e teste outro aparelho na mesma rede: se também falhar, suspeite do roteador, do switch ou da VLAN.
2. TLS. Confira as datas com `openssl s_client ... | openssl x509 -noout -dates` e a renovação automática. Verifique também o relógio do cliente.
3. Física ou enlace. Meça o sinal e teste em outro cômodo e outra banda.
4. A máquina e o caminho estão bem; algo descarta a porta 443, provavelmente um firewall. Teste a partir de outra rede e veja as regras no servidor e no provedor.
5. Média: (190 × 100 + 10 × 3.000) ÷ 200 = 245 ms. p50: 100 ms. p99: 3.000 ms. Mostre o p99 junto do p50: a experiência é boa para a maioria, mas 5% dos clientes esperam 3 segundos.
</details>

## A seguir

Até aqui, supomos que as falhas eram acidentes. Certa manhã, Bob encontra nos logs milhares de tentativas de login vindas de um endereço desconhecido. Ninguém errou um cabo. Alguém está tentando entrar.

**Fontes:** Tanenbaum, §6.7.1–6.7.4 (problemas de desempenho, medição de vazão e qualidade da experiência) e §5.6.4 (telemetria); Kurose & Ross, §1.4, §5.6 e §5.7 (gerência de rede); McDonald, cap. 5 (registros e monitoramento). O roteiro por camada, os percentis e o SLO foram complementados. Os casos foram construídos para este livro.

---

**Navegação:** ← [16. Análise de protocolos](16-analise-de-protocolos.md) · [Índice](00-indice.md) · [18. Fundamentos de segurança](18-fundamentos-de-seguranca.md) →
