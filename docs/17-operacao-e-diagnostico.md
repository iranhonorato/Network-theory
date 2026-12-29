# 17. Operação e diagnóstico

**Neste capítulo:** manter a rede saudável e, quando ela falha, achar a causa sem adivinhar.
**Pré-requisito:** [capítulo 16](16-analise-de-protocolos.md). Você já sabe capturar e interpretar pacotes. Agora vai decidir **quando** e **onde** olhar.

---

## 17.1 O método

1. **Defina o problema.** "Está lento" não basta. Quem? Para onde? Desde quando? Sempre ou às vezes?
2. **O que mudou?** Atualização, regra de firewall, cabo, certificado.
3. **Delimite.** Um usuário ou todos? Um site ou todos? Wi-Fi e cabo?
4. **Formule uma hipótese** e escolha o teste que melhor a derruba.
5. **Mude uma coisa por vez** e anote.
6. **Confirme** a correção e registre a causa.

### Três formas de percorrer as camadas

| Estratégia | Quando usar |
|---|---|
| **De baixo para cima** | Nada funciona |
| **De cima para baixo** | Só uma aplicação falha |
| **Dividir ao meio** | Caso geral: teste o `ping`; se passar, suba; se não, desça |

---

## 17.2 Testes por camada

| Camada | Pergunta | Comando | Sinal de problema |
|---|---|---|---|
| Enlace | A interface está ativa? | `ip -s link` | `DOWN`, erros crescendo |
| Vizinhança | O gateway responde? | `ip neigh` | `FAILED` |
| Rede | Tenho IP e rota? | `ip route get 1.1.1.1` | Sem rota ou interface errada |
| Caminho | Onde se perde? | `mtr -n 1.1.1.1` | Perda que **continua até o fim** |
| DNS | O nome resolve? | `dig loja.exemplo` | `SERVFAIL`, `NXDOMAIN`, demora |
| Transporte | A porta abre? | `nc -vz loja.exemplo 443` | Recusada ou sem resposta |
| TLS | O certificado vale? | `openssl s_client -connect loja.exemplo:443` | Expirado, nome errado |
| Aplicação | O que ela responde? | `curl -v https://loja.exemplo` | 4xx, 5xx, demora |

### Recusada ou em silêncio?

- **`Connection refused`**: a máquina respondeu com RST. O caminho funciona; o **serviço** não está escutando.
- **`Connection timed out`**: ninguém respondeu. Pense em firewall, rota ou máquina desligada.

---

## 17.3 Conectividade e rotas

```bash
ping -c 20 192.168.0.1      # rede local
ping -c 20 1.1.1.1          # Internet
mtr -rwn -c 50 1.1.1.1      # perda e atraso por salto
```

- Perda só **em um salto intermediário** costuma ser um roteador que limita respostas ICMP. Perda **daquele salto até o destino** é real.
- O caminho de volta pode ser outro. Quando possível, teste dos **dois lados**.
- `ping` normal funciona, mas dados grandes travam? Suspeite de MTU:

```bash
ping -M do -s 1472 1.1.1.1  # 1472 + 28 de cabeçalhos = 1500, sem fragmentar
```

### Medir a vazão sem se enganar

- Entre duas máquinas **suas**: `iperf3 -s` em uma, `iperf3 -c IP -P 4` na outra. Isso separa "a rede é lenta" de "o servidor é lento".
- Uma única conexão TCP costuma não encher um enlace rápido. Use várias em paralelo; quatro é um bom começo.
- Ignore o início do teste: a **partida lenta** do TCP puxa a média para baixo.
- Teste por cabo, perto do roteador. Pelo Wi-Fi, você talvez meça o rádio do notebook, e não o provedor.
- Vazão não é tudo. Acima de certo ponto, um vídeo ou uma chamada depende mais de **latência, jitter e perda** do que de Mbps. Meça a **experiência**: demora a começar, trava, corta?

### Lentidão sem enlace cheio

| Causa | Exemplo |
|---|---|
| **Desequilíbrio** | Enlace de 1 Gbps e servidor sem CPU para acompanhar |
| **Sobrecarga sincronizada** | A energia volta, e centenas de máquinas pedem DHCP e arquivos ao mesmo tempo |
| **Ajuste ruim** | Buffer pequeno demais limita a janela do TCP |
| **Prazo mal escolhido** | *Timeout* curto gera retransmissões inúteis; longo, demora a reagir à perda |

---

## 17.4 DNS

```bash
dig loja.exemplo                # pelo resolvedor configurado
dig @1.1.1.1 loja.exemplo       # por outro resolvedor
dig +trace loja.exemplo         # desde a raiz
getent hosts loja.exemplo       # como os programas veem, com /etc/hosts
```

| Resultado | Interprete |
|---|---|
| `NXDOMAIN` | O nome não existe: erro de digitação ou registro ausente |
| `SERVFAIL` | O resolvedor falhou: autoritativo fora do ar ou DNSSEC inválido |
| Responde em um resolvedor, não em outro | Cache antigo ou filtro |
| `dig` certo e programa errado | `/etc/hosts`, cache local ou DNS próprio do navegador |

- Antes de mudar um registro, **reduza o TTL** com antecedência. Depois da mudança, espere o TTL antigo vencer.

---

## 17.5 Registros (logs)

Um log responde: **o que aconteceu, quando, onde e com quem?**

```bash
journalctl -u nginx --since "10 min ago"
journalctl -p err -b            # erros desde a inicialização
tail -f /var/log/nginx/access.log
```

- Prefira logs **estruturados** (JSON), fáceis de pesquisar.
- Use um **identificador de requisição** que atravesse todos os serviços.
- Sincronize os relógios com **NTP** e registre o fuso. Sem isso, a ordem dos fatos mente.
- Não grave senhas, tokens nem dados pessoais desnecessários.

Aqui os logs servem à operação. O capítulo 24 usa os mesmos registros para investigar invasões.

---

## 17.6 Métricas

### De onde elas vêm

A gerência de rede tem cinco peças:

| Peça | Papel |
|---|---|
| **Servidor de gerência** | Coleta, analisa e envia comandos |
| **Dispositivo gerenciado** | Roteador, switch, servidor |
| **Dados** | Configuração, estado (vizinhos, rotas) e estatísticas (pacotes descartados) |
| **Agente** | Programa no dispositivo que responde ao servidor |
| **Protocolo** | SNMP, NETCONF (capítulo 8) |

- O servidor pode **perguntar** de tempos em tempos, ou o agente pode **avisar** sozinho quando algo muda (*trap*), como um enlace que caiu.
- Configurar equipamento por equipamento, digitando comandos, é sujeito a erro e não escala. Em redes grandes, use NETCONF/YANG ou outra automação.
- **Fluxos** (IPFIX) resumem quem falou com quem e quanto. Custam muito menos que guardar cada pacote, mas mostram menos. Escolha conforme a pergunta.

### Quatro sinais para acompanhar

Log conta **um evento**; métrica mostra **a tendência**.

| Sinal | Exemplo |
|---|---|
| **Latência** | Tempo de resposta |
| **Tráfego** | Pedidos por segundo, Mbps |
| **Erros** | % de respostas 5xx, pacotes perdidos |
| **Saturação** | Enlace a 95%, fila cheia, memória no fim |

### Média engana

Cem pedidos: 95 levam 50 ms e 5 levam 4.000 ms.

- Média: (95 × 50 + 5 × 4.000) ÷ 100 = **247,5 ms**. Nenhum usuário viveu isso.
- **Mediana** (p50): 50 ms. **p99**: 4.000 ms.
- Acompanhe **percentis**. O p99 mostra quem está sofrendo.

### Linha de base

- Guarde o retrato de um dia **normal**: latência, tráfego, erros, conexões.
- Sem ele, você não sabe se 200 ms é problema. A detecção de anomalias em segurança usa a mesma ideia (capítulo 22).

### Alertas que ajudam

- Alerte sobre **sintomas** que o usuário sente, não sobre cada causa possível.
- Defina uma meta (**SLO**), como "99,9% dos pedidos sem erro no mês".
- Todo alerta deve ter uma **ação**. Se ninguém faz nada, remova-o.

---

## 17.7 Casos resolvidos

### Caso 1: "a Internet caiu"

- `ip addr`: ok. `ping 192.168.0.1`: ok. `ping 1.1.1.1`: ok. `dig loja.exemplo`: sem resposta. `dig @1.1.1.1 loja.exemplo`: ok.
- **Causa:** o resolvedor configurado está fora do ar. **Camada:** aplicação (DNS).

### Caso 2: a loja não abre depois da manutenção

- DNS ok, `ping` ok. `nc -vz loja.exemplo 443`: `Connection refused`.
- No servidor, `ss -tlnp` mostra o serviço em `127.0.0.1:443`.
- **Causa:** a nova configuração mudou o endereço de escuta.

### Caso 3: lento só à noite

- `ping` ao roteador: 2 ms. À Internet: 15 ms de dia e 280 ms durante o backup noturno.
- **Causa:** fila no enlace de subida (*bufferbloat*, capítulo 11). **Correção:** limitar a taxa do backup ou ativar AQM no roteador.

---

## 17.8 Operar para não apagar incêndio

- [ ] Diagrama da rede e inventário atualizados
- [ ] Configurações com cópia e histórico
- [ ] Mudanças com plano de **retorno** e horário combinado
- [ ] Validade de certificados e domínios monitorada
- [ ] Capacidade acompanhada antes de esgotar
- [ ] Análise **sem culpados** depois de cada falha

---

## Resumo

- Defina, delimite, teste uma hipótese por vez.
- Recusa e silêncio apontam para causas diferentes.
- Logs explicam eventos; métricas mostram tendências; a linha de base dá sentido às duas.
- Percentis revelam o que a média esconde.

## Exercícios

Para cada caso, aponte a **camada** provável e o **próximo teste**.

1. `ip neigh` mostra o gateway como `FAILED`.
2. `mtr` mostra 60% de perda no salto 4 e 0% nos saltos 5 a 9.
3. `curl` acusa certificado expirado, mas ontem funcionava.
4. O `ping` funciona, o site abre por cabo e trava pelo Wi-Fi em um cômodo.

<details><summary>Respostas</summary>

1. Enlace. Verifique cabo, Wi-Fi e VLAN com `ip -s link` e teste outro aparelho.
2. Provavelmente nenhuma: o salto 4 limita respostas ICMP. Teste a aplicação.
3. TLS. Veja as datas com `openssl s_client` e `openssl x509 -noout -dates`; investigue a renovação automática. Confira também o relógio do cliente.
4. Física/enlace. Meça o sinal e as retransmissões e teste em outro ponto ou faixa.
</details>

**Fontes:** Tanenbaum, §6.7.1–6.7.4 (problemas de desempenho, medição de vazão e qualidade da experiência) e §5.6.4 (telemetria); Kurose & Ross, §1.4, §5.6 e §5.7 (gerência de rede); McDonald, cap. 5 (registros, monitoramento e relato de erros). O roteiro por camada, percentis e SLO foram complementados.

---

**Navegação:** ← [16. Análise de protocolos](16-analise-de-protocolos.md) · [Índice](00-indice.md) · [18. Fundamentos de segurança](18-fundamentos-de-seguranca.md) →
