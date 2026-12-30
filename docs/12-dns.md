# 12. DNS: os nomes da Internet

**O que você vai aprender:** como `loja.exemplo` vira um endereço IP, por que mudanças demoram a aparecer e o que acontece quando a resposta é falsa.
**Antes de começar:** UDP e portas ([capítulo 10](10-transporte-udp-e-tcp.md)); *anycast* ([capítulo 8](08-roteamento.md)).

---

## 12.1 Uma agenda para o planeta

Ana decora `loja.exemplo`, mas os roteadores só entendem `192.0.2.80`. Alguém precisa traduzir. A solução mais simples seria um arquivo com todos os nomes, e foi assim no começo: um só arquivo, copiado por todas as máquinas da rede. Quando elas passaram a ser milhares, ele vivia desatualizado.

E um servidor central? Seria um ponto único de falha, distante de quase todos, com bilhões de consultas por dia, e alguém teria de aprovar cada mudança de cada site do mundo.

O **DNS** (*Domain Name System*) distribui o problema. É um banco de dados repartido entre milhões de servidores, em que **cada organização cuida dos próprios nomes**. Costuma usar UDP na porta 53, pois pergunta e resposta cabem em um par de pacotes, e recorre ao TCP quando a resposta é grande.

---

## 12.2 A hierarquia dos nomes

O segredo está nos pontos. Um nome se lê da direita para a esquerda, do geral para o particular:

```
                 . (raiz)
          /         |        \
        com         br      exemplo      ← domínios de topo (TLD)
                    |          |
                  com.br     loja        ← domínios
                               |
                              www        ← subdomínio
```

(Usamos `.exemplo` como um domínio de topo fictício.) Cada nível **delega** o seguinte. A raiz não conhece a loja; sabe apenas quem cuida de `.exemplo`. Este não sabe o IP; sabe quem cuida de `loja.exemplo`. Quem participa:

- **Servidores raiz.** São 13 identidades, de A a M, replicadas em centenas de locais por *anycast*.
- **Servidores de TLD** (*Top-Level Domain*). Cuidam de `.com`, `.org`, `.br`. No Brasil, o responsável é o Registro.br.
- **Servidores autoritativos.** Têm a resposta oficial de um domínio. Os de `loja.exemplo` foram contratados por Bob.
- **Resolvedor**, ou servidor recursivo. Não é dono de nome nenhum: faz as perguntas por você. O DHCP indicou o do provedor, mas há resolvedores públicos, como `1.1.1.1`.

---

## 12.3 Uma consulta, passo a passo

Ana digita `loja.exemplo`. O notebook pergunta ao resolvedor do provedor, que nunca ouviu falar da loja:

```
notebook   → resolvedor:   "IP de loja.exemplo?"
resolvedor → raiz:         "IP de loja.exemplo?"  ← "não sei; pergunte aos de .exemplo"
resolvedor → .exemplo:     "IP de loja.exemplo?"  ← "não sei; pergunte a ns1.loja.exemplo"
resolvedor → autoritativo: "IP de loja.exemplo?"  ← "192.0.2.80, válido por 3600 s"
resolvedor → notebook:     "192.0.2.80"
```

Há dois tipos de pergunta aí. A do notebook é **recursiva**: "traga-me a resposta final". As do resolvedor são **iterativas**: "diga o que souber, e eu continuo". O trabalho pesado fica no resolvedor, e isso tem uma razão, que é a próxima peça.

Um leitor atento notará um ovo e uma galinha: para achar `ns1.loja.exemplo`, é preciso perguntar a... `ns1.loja.exemplo`. Por isso o servidor de `.exemplo` envia, junto com o nome, o IP dele, em um registro apelidado de ***glue*** (cola).

### Cache

Junto com cada resposta vem um **TTL**, em segundos: por quanto tempo ela pode ser guardada. (É outro TTL, sem relação com o do cabeçalho IP.) Na hora seguinte, qualquer cliente do mesmo provedor que peça a loja recebe a resposta na hora, sem uma única pergunta externa. Sem esse **cache**, os servidores raiz não dariam conta.

A contrapartida é a desatualização. Quando Bob mudar a loja de servidor, quem tiver a resposta antiga guardada continuará indo ao endereço velho até o TTL vencer. Com TTL de 86.400 segundos, até um dia depois. O procedimento correto:

1. Alguns dias antes, reduzir o TTL para 300 segundos.
2. Esperar o prazo **antigo** vencer, para que todos já tenham a versão curta.
3. Mudar o endereço, mantendo os dois servidores ativos por um tempo.
4. Confirmar e voltar a aumentar o TTL.

Reduzir o TTL na hora da mudança não adianta: quem já guardou a resposta guardou também o prazo antigo. Aliás, respostas negativas também ficam em cache. Consultar um nome **antes** de criá-lo pode fazê-lo parecer inexistente por mais algum tempo.

---

## 12.4 O que há nos registros

O DNS guarda mais do que endereços. Cada entrada tem um tipo:

| Tipo | Conteúdo | Exemplo |
|---|---|---|
| A | IPv4 | `192.0.2.80` |
| AAAA | IPv6 | `2001:db8::80` |
| CNAME | Apelido para outro nome | `www.loja.exemplo → loja.exemplo` |
| MX | Servidor que recebe e-mail | `10 mail.loja.exemplo` |
| NS | Servidores autoritativos | `ns1.loja.exemplo` |
| TXT | Texto livre | Políticas de e-mail, provas de posse |
| PTR | Do IP para o nome | Consulta reversa |
| CAA | Quem pode emitir certificados | `0 issue "letsencrypt.org"` |

Um nome pode ter vários registros A, o que distribui visitantes entre servidores de forma simples, embora sem saber se algum caiu. E, com o CNAME, se dez nomes apontam para um só, mudar o IP exige alterar um único lugar.

Experimente com domínios reais:

```bash
dig example.com A +short      # só a resposta
dig example.com A             # repita e veja o TTL diminuir: veio do cache
dig example.com MX            # servidores de e-mail
dig +trace example.com        # refaz o caminho desde a raiz
```

---

## 12.5 E se a resposta for falsa?

O DNS clássico não assina nada. O resolvedor aceita a primeira resposta que **pareça** corresponder à pergunta: mesmo nome, mesmo identificador de 16 bits, porta certa. Isso abre uma corrida:

1. O resolvedor pergunta ao autoritativo.
2. Antes da resposta verdadeira, um atacante, em outro lugar da rede, envia respostas falsas com o IP de origem do autoritativo.
3. Se uma delas acertar o identificador, o resolvedor a aceita **e guarda**. A verdadeira chega depois e é ignorada.

É o **envenenamento de cache**. O estrago é amplificado pela própria virtude do cache: um acerto engana todos os clientes do resolvedor até o TTL vencer.

Havia uma proteção acidental. Perdida a corrida, a resposta verdadeira ficava em cache, e o atacante tinha de esperar o TTL para tentar de novo. Em 2008, Dan Kaminsky mostrou como contorná-la: perguntar por nomes que **não existem**, como `a1.loja.exemplo`, `a2.loja.exemplo`, cada um abrindo uma corrida nova. E a resposta falsa não dizia o IP de `a1`; dizia "o servidor de **todo** o `loja.exemplo` é este aqui".

O remendo foi aumentar o que se precisa adivinhar. O identificador tem cerca de 65 mil valores. Sorteando também a **porta de origem**, as combinações vão para a casa dos bilhões. O ataque fica muito mais difícil, mas não impossível, e nada muda para quem está **no caminho** e lê a pergunta. O capítulo 20 volta ao tema.

O outro problema é mais simples: as consultas viajam em texto claro. Quem está no caminho sabe quais sites cada pessoa visita, mesmo que os sites usem HTTPS.

---

## 12.6 Assinar e esconder

São dois problemas, e as soluções são diferentes.

O **DNSSEC** trata da **autenticidade**. Cada zona assina seus registros, e a zona de cima confirma a chave da de baixo, em uma corrente que parte da raiz. O resolvedor confere as assinaturas e recusa o que foi forjado. O conteúdo continua visível.

O **DoT** (*DNS over TLS*, porta 853) e o **DoH** (*DNS over HTTPS*, porta 443) tratam do **sigilo**. Cifram a conversa entre o notebook e o resolvedor. O DoH ainda se confunde com o tráfego Web comum.

| | Impede resposta forjada | Esconde a consulta de quem está no caminho | Esconde do resolvedor |
|---|---|---|---|
| DNSSEC | Sim, em domínios assinados | Não | Não |
| DoT e DoH | Só no trecho até o resolvedor | Sim, no mesmo trecho | Não |

Eles se complementam, e nenhum elimina a necessidade de confiar em alguém. Com DoH, o provedor deixa de ver suas consultas e o operador do resolvedor passa a vê-las. Em empresas há outro efeito: um navegador que usa DoH por conta própria contorna os filtros e registros de DNS da rede, e a equipe de segurança perde uma fonte valiosa.

### O que Bob precisa cuidar

Quem controla o DNS de um domínio controla o site e o e-mail dele. Por isso:

- **Proteja a conta** no registrador com autenticação em dois fatores. É, na prática, a chave da loja.
- **Apague registros sem uso.** Bob criou `promo.loja.exemplo` como CNAME para um serviço externo e depois cancelou o serviço. Se o fornecedor permitir que outra pessoa registre aquele mesmo nome, ela publicará o que quiser sob o domínio da loja. É a **tomada de subdomínio**.
- **Restrinja a transferência de zona**, recurso com que um servidor copia a lista completa para outro. Aberta a todos, entrega o inventário da empresa.

---

## 12.7 O e-mail, um cliente do DNS

Carla faz um pedido, e a loja lhe envia uma confirmação. O servidor de e-mail da loja consulta o registro **MX** do domínio de Carla, descobre quem recebe por ela e entrega a mensagem por **SMTP** (*Simple Mail Transfer Protocol*). Carla a lê depois, por **IMAP** ou por uma página Web.

O SMTP, porém, nasceu na mesma época de confiança geral: aceita **qualquer remetente** que se declare. Um golpista pode escrever a Carla como `vendas@loja.exemplo` e pedir um pagamento. A solução foi usar o DNS, que só o dono do domínio controla, para publicar provas em registros TXT:

- **SPF** (*Sender Policy Framework*) lista quais servidores podem enviar pelo domínio. Quem recebe compara com o IP que se conectou.
- **DKIM** (*DomainKeys Identified Mail*) traz a chave pública com que se confere a **assinatura** posta em cada mensagem. Ela sobrevive a reencaminhamentos, desde que o conteúdo não mude.
- **DMARC** amarra os dois ao remetente **que a pessoa vê** e diz o que fazer em caso de falha: nada, quarentena ou recusa.

O último elo é essencial. O SPF, sozinho, confere um endereço técnico de envio, que não aparece para Carla. Um golpista passa no SPF do domínio **dele** e mostra o nome da loja. O DMARC exige que os domínios coincidam. Nenhum dos três, contudo, impede alguém de registrar `loja-exemplo.com` e enviar mensagens perfeitamente autenticadas a partir dali.

---

## Resumo

- O DNS é hierárquico: cada nível delega o seguinte, e o resolvedor percorre a cadeia.
- O cache o torna viável e atrasa mudanças. Reduza o TTL **antes** de mudar.
- Respostas clássicas não têm prova de origem. DNSSEC as assina; DoT e DoH escondem a consulta.
- SPF, DKIM e DMARC usam o DNS para dizer quem pode enviar e-mail por um domínio.

## Exercícios

1. Bob muda o IP às 14h e reduz o TTL de 86.400 para 300 no mesmo instante. Até quando alguém pode ver o endereço antigo?
2. O domínio da loja usa DNSSEC. O provedor da Ana ainda vê quais nomes ela consulta? E se ela usar DoH com um resolvedor público?
3. Por que perguntar por nomes inexistentes tornou o envenenamento de cache muito mais prático?
4. Carla recebe um e-mail de `vendas@loja.exemplo` que passou no SPF, mas falhou no DMARC. Como isso é possível?

<details><summary>Respostas</summary>

1. Até por volta das 14h do dia seguinte, se guardou a resposta pouco antes da mudança.
2. Sim, porque o DNSSEC assina e não cifra. Com DoH, o provedor não vê a consulta, mas o operador do resolvedor vê. O provedor ainda enxerga os IPs acessados.
3. Cada nome novo obriga o resolvedor a perguntar outra vez. O atacante abre quantas corridas quiser, sem esperar o TTL.
4. O SPF validou o domínio técnico de envio, que pertence ao golpista. O DMARC exigiu que ele coincidisse com o domínio mostrado a Carla, e não coincidiu.
</details>

## A seguir

O navegador já tem o IP e sabe abrir uma conexão. Chegou a hora de dizer o que quer: a página do vaso.

**Fontes:** Kurose & Ross, §2.3–2.4; Tanenbaum, §7.1–7.2, §8.2.3 (Kaminsky) e §8.12.2 (DNSSEC). SPF, DKIM, DMARC, DoT, DoH e tomada de subdomínio foram complementados (RFCs 7208, 6376, 7489, 7858 e 8484).

---

**Navegação:** ← [11. Congestionamento, filas e QUIC](11-congestionamento-filas-e-quic.md) · [Índice](00-indice.md) · [13. HTTP e a Web](13-http-e-a-web.md) →
