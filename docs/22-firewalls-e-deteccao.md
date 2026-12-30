# 22. Firewalls, detecção e arquitetura de defesa

**O que você vai aprender:** a decidir quais conversas podem existir, a dividir a rede para conter estragos e a entender por que tantos alarmes são falsos.
**Antes de começar:** portas e conexões ([capítulo 10](10-transporte-udp-e-tcp.md)), sub-redes e VLANs ([capítulos 4](04-camada-fisica-enlace-e-ethernet.md) e [6](06-ip-e-enderecamento.md)).

---

## 22.1 Uma câmera de R$ 90

Ana compra uma câmera barata para vigiar o estoque e a liga na tomada de rede mais próxima. Ela tem um defeito conhecido e nunca será atualizada. Meses depois, alguém a invade. A pergunta que decide o tamanho do problema não é "como entraram?", e sim: **com quem essa câmera consegue falar?**

Se a resposta for "com todos", a câmera de R$ 90 é a porta para o computador com os dados dos clientes. Controlar isso é o trabalho do **firewall**: um ponto por onde o tráfego passa e onde cada conversa é permitida ou negada.

---

## 22.2 Três níveis de entendimento

A diferença entre os tipos está em quanto eles **compreendem** do que veem.

**Sem estado.** O filtro de pacotes mais simples decide olhando cada um isoladamente: IPs, portas, protocolo, flags. Suponha a regra "os computadores podem acessar sites". As respostas precisam entrar. Como reconhecê-las? A saída antiga é aceitar qualquer pacote com a flag ACK, já que o primeiro de uma conexão não a tem. Mas um atacante também sabe ligar a flag ACK em um pacote que não responde a nada.

**Com estado** (*stateful*). O firewall mantém uma **tabela de conexões**. Quando o notebook abre uma conversa, ele anota os quatro valores que a identificam. Um pacote que chega de fora só entra se pertencer a uma conversa anotada. O falso ACK é descartado. É a mesma ideia da tabela do NAT, agora com intenção de segurança. O custo é memória: a tabela pode encher.

**De aplicação.** Entende o conteúdo, como HTTP ou DNS, e atua como intermediário. O **WAF** (*Web Application Firewall*) compara pedidos com padrões de ataque. Um **NGFW** (*Next-Generation Firewall*) reúne estado, identificação de aplicações e prevenção de intrusão. O custo é maior, e há um limite: em tráfego cifrado, só vê o conteúdo se puder abrir o TLS, como o proxy do capítulo 15.

| | Sem estado | Com estado | De aplicação |
|---|---|---|---|
| Decide com base em | Um pacote | Pacote e conexão | Conteúdo |
| Custo | Baixo | Médio | Alto |
| Percebe um falso ACK? | Não | Sim | Sim |
| Vê uma injeção de SQL? | Não | Não | Às vezes |

---

## 22.3 Escrever regras

Bob começa pelo que **precisa** funcionar e nega o resto. É o padrão seguro do capítulo 18. Em muitos firewalls, as regras são lidas de cima para baixo, e vale a primeira que combina:

| # | Origem | Destino | Porta | Ação |
|---|---|---|---|---|
| 1 | Qualquer | Conexões já estabelecidas | — | Permitir |
| 2 | Internet | Servidor Web | TCP 443 | Permitir |
| 3 | Trabalho | Internet | TCP 443 | Permitir |
| 4 | Administração | Servidores | TCP 22 | Permitir |
| 5 | Qualquer | Qualquer | Qualquer | **Negar e registrar** |

Siga a câmera invadida: ela tenta o computador do trabalho na porta 445. A regra 1 não vale, pois não há conexão; 2, 3 e 4 têm outras origens ou destinos; a 5 nega **e registra**. O ataque falhou e deixou rastro.

A ordem é parte do significado. Uma regra "permitir trabalho → qualquer lugar" colocada antes de "negar trabalho → câmeras" torna a segunda inútil, sem nenhum aviso.

No Linux, o servidor da loja se protege com o **nftables**:

```
table inet filtro {
  chain entrada {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    ip saddr 192.168.0.0/24 tcp dport 22 accept
    tcp dport 443 accept
  }
}
```

A linha `policy drop` é a regra 5: o que ninguém aceitou é descartado. `ct state` consulta a tabela de conexões. O ICMP é aceito pelos motivos do capítulo 7. E `inet` faz a tabela valer para IPv4 **e** IPv6, evitando a porta dos fundos do capítulo 6.

> **Cuidado.** Em um servidor remoto, uma regra errada tranca você do lado de fora. Tenha um acesso alternativo, como o console do provedor, antes de aplicar.

### A saída também conta

A maioria das redes controla quem entra e libera tudo para sair. Mas um programa malicioso precisa **ligar para casa**, para receber ordens ou enviar o que roubou. Se o servidor da loja só deveria falar com o banco e com o serviço de pagamento, qualquer outra tentativa de saída é barrada e, melhor ainda, é um alarme quase sem ambiguidade.

---

## 22.4 Dividir para conter

Um firewall na borda não ajuda se tudo atrás dele estiver junto. **Segmentar** é criar compartimentos, como os de um navio: um furo alaga um deles, não o casco inteiro.

A divisão clássica separa o que é acessado de fora:

```
Internet ── [firewall] ── DMZ: servidor Web
                 │
            [firewall] ── rede interna: banco, arquivos
```

A **DMZ** ("zona desmilitarizada") recebe as visitas. Se o servidor Web for invadido, o atacante ainda terá um firewall entre ele e o banco, que só aceita conexões do servidor Web, em uma única porta.

Dentro do escritório, as VLANs do capítulo 4 recebem regras entre si: o trabalho acessa as câmeras; as câmeras não iniciam conversa com ninguém. O objetivo é impedir o **movimento lateral**.

### Confiança zero

A segmentação ainda supõe que dentro de cada zona há confiança. O modelo ***zero trust*** retira também essa suposição: estar na rede não dá direito a nada, e cada acesso é avaliado por identidade, aparelho e contexto, venha de onde vier. É a mediação completa do capítulo 18 aplicada à rede. Não se trata de um produto que se compra, e sim de uma direção: trocar aos poucos "de onde você vem?" por "quem é você, com que aparelho e para quê?".

---

## 22.5 O que um firewall não vê

Uma injeção de SQL chega pela porta 443, permitida pela regra 2. Um funcionário mal-intencionado já está dentro. Um notebook infectado em casa entra pela porta da frente na segunda-feira. O conteúdo cifrado passa sem ser lido. Nenhum desses casos é defeito do firewall: ele decide quem **conversa** com quem, não se a conversa é honesta.

Por isso, ao lado de quem barra, é preciso alguém que **observe**.

---

## 22.6 Detectar intrusões

Um **IDS** (*Intrusion Detection System*) analisa o tráfego e **avisa**. Um **IPS** (*Intrusion Prevention System*) fica no caminho e **bloqueia**. A diferença parece pequena, mas muda o custo do erro. Se o IDS se engana, alguém perde dez minutos. Se o IPS se engana, um cliente não consegue comprar. Podem observar a rede (Snort, Suricata, Zeek) ou o interior de uma máquina.

Há dois métodos. Por **assinatura**, compara-se com ataques conhecidos: é preciso, e cego ao que é novo. Por **anomalia**, compara-se com o comportamento normal, a linha de base do capítulo 17: pode achar o inédito, mas o incomum nem sempre é mau. A primeira grande promoção da loja parecerá um ataque.

### A armadilha da taxa-base

Um fabricante oferece a Ana um detector "com 99% de acerto". Parece excelente. Façamos as contas, supondo 1.000.000 de eventos por dia, dos quais 10 são ataques, e que o detector identifique 99% dos ataques e se engane em 1% dos eventos normais:

- ataques detectados: 99% de 10 ≈ **10**;
- alarmes falsos: 1% de 999.990 ≈ **10.000**.

De cada mil alarmes, **um** é verdadeiro. A equipe investiga os primeiros cinquenta, não acha nada e passa a ignorar. No dia do ataque, o alarme tocará, e ninguém vai olhar.

Não há erro no detector. O problema é que ataques são **raros**, e uma pequena taxa de engano sobre um número enorme supera qualquer acerto sobre um número minúsculo. Se os falsos caíssem de 1% para 0,01%, seriam 100 por dia, e um em onze seria real: já dá para trabalhar. Daí a prioridade: **reduzir alarmes falsos vale mais do que detectar mais uma técnica**.

### A isca

O ***honeypot*** inverte a taxa-base. É um sistema falso, sem uso legítimo: um "servidor de backup" que nenhum funcionário conhece. Ninguém tem motivo para tocá-lo, então **qualquer** acesso é suspeito. Poucos alarmes, quase todos verdadeiros. Deve ficar bem isolado, para não virar um ponto de apoio.

---

## Resumo

- Um firewall aplica uma política: negar por padrão, permitir o necessário, na entrada **e** na saída.
- O firewall com estado reconhece respostas pela conexão, não por uma flag.
- Segmentar decide até onde vai uma invasão.
- IDS avisa e IPS bloqueia; errar custa diferente em cada um.
- Como ataques são raros, até bons detectores geram principalmente alarmes falsos.

## Exercícios

1. Explique por que um filtro sem estado pode aceitar um pacote que o firewall com estado recusa.
2. Uma regra "permitir trabalho → qualquer" está na linha 2, e "negar trabalho → câmeras", na 6. O que acontece? Como corrigir?
3. Onde deve ficar o banco de dados: DMZ ou rede interna? Que conexões deve aceitar?
4. Um detector acerta 90% dos ataques e se engana em 0,1% dos eventos normais. Com 500.000 eventos e 5 ataques por dia, quantos alarmes haverá, e que fração será verdadeira?

<details><summary>Respostas</summary>

1. O filtro sem estado vê a flag ACK e supõe que é uma resposta. O com estado procura a conexão em sua tabela e não a encontra.
2. A linha 2 combina primeiro, e a 6 nunca é usada. Ponha a negação antes.
3. Na rede interna. Apenas as que vêm do servidor da aplicação, na porta do banco.
4. Verdadeiros: 4,5. Falsos: 0,1% de 499.995 ≈ 500. Menos de 1% dos alarmes é real.
</details>

## A seguir

A rede está dividida, e as conversas, controladas. Então alguém se conecta à VPN com o nome e a senha do Bob. Todas as regras dizem "permitir". E agora?

**Fontes:** Kurose & Ross, §4.5 e §8.9; Tanenbaum, §8.3 (firewalls, IDS e a falácia da taxa-base); McDonald, caps. 5 e 17. *Zero trust* foi complementado (NIST SP 800-207).

---

**Navegação:** ← [21. TLS, VPN e Wi-Fi seguro](21-tls-vpn-e-wifi-seguro.md) · [Índice](00-indice.md) · [23. Identidade e endpoints](23-identidade-e-endpoints.md) →
