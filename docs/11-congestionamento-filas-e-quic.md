# 11. Congestionamento, filas e QUIC

**O que você vai aprender:** como milhões de conexões dividem a rede sem um coordenador, por que filas grandes pioram a experiência e o que levou a repensar o transporte.
**Antes de começar:** janela, ACK, RTT e perda no TCP ([capítulo 10](10-transporte-udp-e-tcp.md)); atraso de fila ([capítulo 2](02-desempenho-da-rede.md)).

---

## 11.1 Quando reenviar piora tudo

Em 1986, a Internet, ainda pequena, sofreu uma pane estranha. Entre duas instituições vizinhas na Califórnia, a vazão caiu de 32 mil bits por segundo para 40. Não havia cabo rompido. A rede estava **ocupada demais para trabalhar**.

O mecanismo é um círculo vicioso:

1. Os emissores enviam mais do que um enlace suporta.
2. A fila enche e pacotes são descartados.
3. Os emissores percebem a perda e **reenviam**, somando tráfego a um enlace já saturado.
4. Mais descartes, mais reenvios.

No limite, quase tudo o que circula é repetição, e quase nada chega. É o **colapso por congestionamento**. A confiabilidade do capítulo 10, usada sem moderação, o provoca.

A saída é cada emissor se conter. Mas até quanto? Ele não vê os roteadores, não sabe quantos outros existem e ninguém lhe informa sua cota. Precisa **deduzir** o estado da rede por sinais indiretos: a **perda** de pacotes, o **aumento do RTT**, que denuncia uma fila crescendo, ou uma marca chamada **ECN** (*Explicit Congestion Notification*), com que roteadores preparados para isso avisam antes de descartar.

---

## 11.2 Tatear no escuro

O TCP mantém um segundo limite, além da janela do receptor: a **janela de congestionamento**, ou `cwnd`. O que ele pode ter em trânsito é o menor dos dois. Como uma janela inteira é enviada a cada ida e volta:

```
taxa ≈ cwnd ÷ RTT
```

Aumentar a `cwnd` é acelerar. Pense em alguém que procura a velocidade máxima de uma estrada no escuro: acelera aos poucos e freia forte ao primeiro sinal de perigo. O TCP faz isso em fases. Veja a versão clássica, chamada **Reno**.

**Partida lenta** (*slow start*). A conexão começa com poucos segmentos e, a cada RTT sem perdas, **dobra**: 1, 2, 4, 8, 16. O nome engana: lento é só o ponto de partida.

**Prevenção de congestionamento.** Ao atingir um limiar, próximo de onde houve problema antes, a pressa vira cautela: soma apenas **1 segmento** por RTT.

**Reação à perda.** Aqui o tipo de sinal importa:

- **Três ACKs duplicados** indicam que um segmento sumiu, mas outros continuam chegando. A rede está cheia, não parada. A janela cai **pela metade**.
- **Tempo esgotado** indica que nada mais volta. O TCP recomeça com **1 segmento**, em partida lenta.

```
cwnd
 |        /|      /|      /|
 |      /  |    /  |    /  |
 |    /    |  /    |  /    |
 |  /      |/      |/
 +---------------------------- tempo
```

O desenho em dentes de serra resulta de subir **somando** e descer **dividindo**, regra conhecida como **AIMD** (*Additive Increase, Multiplicative Decrease*). Ela não foi escolhida ao acaso. Se duas conexões dividem um enlace, uma com janela 40 e outra com 10, e ambas perdem, caem para 20 e 5: a diferença encolheu de 30 para 15. Subindo juntas de 1 em 1, a diferença se mantém; na próxima perda, cai de novo pela metade. Sem combinarem nada, elas **convergem** para partes iguais.

A justiça tem limites. Conexões com RTT menor sobem mais depressa e ganham mais. E a regra vale **por conexão**: um programa que abre dez delas leva dez partes.

### Por que a primeira página demora

A partida lenta tem um efeito visível. Sistemas atuais começam com cerca de 10 segmentos de 1.460 bytes. Para enviar 100 KB à Carla:

| RTT | Envia | Total |
|---|---|---|
| 1º | 14,6 KB | 14,6 KB |
| 2º | 29,2 KB | 43,8 KB |
| 3º | 58,4 KB | 102,2 KB |

São três idas e voltas **mesmo em um enlace infinitamente rápido**. Com RTT de 100 ms, 0,3 segundo. Páginas menores e servidores mais próximos ajudam; mais banda, não.

---

## 11.3 Algoritmos atuais

Em enlaces rápidos e longos, somar 1 segmento por RTT é lento demais: depois de uma perda, recuperar uma janela grande pode levar minutos. O **CUBIC**, padrão no Linux, cresce em função do **tempo** desde a última perda. Volta depressa até perto do nível em que houve problema, avança com cuidado ao redor dele e, se nada acontecer, acelera de novo em busca de espaço.

O **BBR** (*Bottleneck Bandwidth and Round-trip propagation time*) muda a pergunta. Em vez de encher até perder, ele mede duas grandezas: a maior vazão obtida recentemente e o menor RTT observado. O produto das duas é quanto cabe no cano **sem fila**, e ele procura manter perto disso o volume em trânsito. Por não tratar toda perda como congestionamento, sai-se bem em enlaces com ruído, como os do capítulo 5. Em contrapartida, a convivência com o CUBIC é assunto em aberto: conforme o tamanho das filas, um pode tomar espaço do outro, e versões mais novas do BBR tentam corrigir isso.

```bash
sysctl net.ipv4.tcp_congestion_control    # algoritmo em uso no Linux
```

---

## 11.4 Bufferbloat: o mistério da sexta à noite

No capítulo 2, o `ping` da Ana foi de 12 para 310 ms durante o envio das fotos. Agora podemos explicar por completo.

Memória ficou barata, e os fabricantes puseram filas enormes nos equipamentos. A intenção era boa: menos descartes. Mas o TCP clássico **só freia quando perde**. Sem perda, acelera. Então ele enche a fila inteira, por maior que seja, antes de receber o primeiro sinal. Esse excesso se chama ***bufferbloat***.

O envio das fotos não sofre, porque a vazão continua máxima. Quem sofre são os **outros** pacotes, que entram no fim da mesma fila. Com uma fila de 1 MB (8 milhões de bits) e envio a 20 Mbps:

```
8.000.000 ÷ 20.000.000 = 0,4 s = 400 ms de espera
```

Uma chamada de vídeo não sobrevive a isso, embora use uma fração mínima da banda.

### O conserto

A primeira ideia é avisar o TCP **antes** que a fila encha, descartando ou marcando alguns pacotes de propósito. É a **gestão ativa de filas** (AQM). A dificuldade é saber quando agir: uma fila que se forma e some em milissegundos é saudável, pois absorve rajadas. O problema é a fila que **permanece**. O algoritmo **CoDel** mede há quanto tempo os pacotes esperam e só age se a espera se mantiver acima de um alvo. O **fq_codel** e o **CAKE** acrescentam uma fila por conversa, de modo que o envio das fotos não fique na frente da chamada. O **PIE** é usado em redes a cabo.

A segunda ideia é decidir **onde** a fila se forma. De nada adianta um bom algoritmo no roteador da Ana se a fila está no modem do provedor. O **SQM** (*Smart Queue Management*) limita o envio a um valor um pouco **abaixo** do contratado, por exemplo 18 de 20 Mbps. Ela perde 10% de velocidade máxima, e a fila passa a existir no equipamento que ela controla. O `ping` sob carga cai para perto de 20 ms.

O ajuste só funciona se estiver no **gargalo**. Se o trecho lento é o Wi-Fi do ateliê, limitar a fibra não muda nada. Para descobrir, repita o teste do capítulo 2: durante a carga, compare o `ping` ao roteador com o `ping` à Internet.

---

## 11.5 Quem sai primeiro?

Quando há fila, alguém escolhe o próximo a sair. A política escolhida define quem sofre:

- **FIFO**, por ordem de chegada. É simples, e deixa um download atrapalhar todo mundo.
- **Prioridade.** Voz sempre antes de arquivos. Ótimo para a voz; se houver muita, os arquivos nunca saem.
- ***Round-robin***, um de cada classe por vez. Ninguém fica sem atendimento, mas todos pesam igual.
- **WFQ** (*Weighted Fair Queuing*), revezamento com pesos. Se a voz tem peso 3 e os arquivos, 1, ela tem **garantidos** 75% do enlace. Se não usar, os arquivos aproveitam a sobra.

Tratar tráfegos de forma diferente se chama **QoS** (*Quality of Service*); no Wi-Fi, a variante é o **WMM**. Lembre-se do limite: QoS **não cria banda**. Ela decide quem espera. E o resto da Internet não é obrigado a respeitar as prioridades que você marcou, então seu efeito costuma terminar na saída da sua rede.

---

## 11.6 QUIC: recomeçar do zero

Carla abre a loja no ônibus. O TCP a decepciona em três pontos.

**Demora a começar.** É um RTT para a conexão e pelo menos mais um para combinar a criptografia, porque são protocolos separados.

**Um tropeço para todos.** A página pede dez imagens pela mesma conexão. Perde-se um segmento da primeira. As outras nove já chegaram, mas o TCP só entrega bytes **em ordem** e as segura. É o **bloqueio de cabeça de fila** (*head-of-line blocking*).

**A conexão morre no caminho.** Ao sair do Wi-Fi para o 4G, o IP do celular muda. Como ele é um dos quatro valores que identificam a conexão, tudo recomeça.

Corrigir o TCP seria o natural, mas ele vive no kernel de bilhões de aparelhos e em firewalls que descartam o que não reconhecem. Mudanças levam uma década. A saída foi construir um transporte novo **sobre UDP**, dentro da própria aplicação, onde pode ser atualizado junto com o navegador. É o **QUIC**. Ele refaz confirmação, retransmissão e controle de congestionamento, e corrige os três pontos:

- Une transporte e criptografia em **1 RTT**. Ao voltar a um servidor conhecido, pode enviar dados já no primeiro pacote, o **0-RTT**.
- Divide a conexão em **fluxos independentes**. A perda em uma imagem atrasa só aquela imagem.
- Identifica a conversa por um **número próprio**, não pelos endereços. Carla troca de rede e continua de onde estava.

Nada é de graça. Processar no espaço do usuário costuma custar mais CPU que o TCP, já muito otimizado. Algumas redes bloqueiam UDP, e o navegador precisa recorrer ao TCP. E, como quase tudo no QUIC viaja cifrado, inclusive os ACKs, a operadora perde sinais que usava em diagnósticos.

> **Cuidado com o 0-RTT.** Um atacante que capture esses primeiros dados pode **reenviá-los**, e o servidor talvez os aceite de novo. Ler uma página duas vezes é inofensivo; "transfira R$ 100" duas vezes, não. Use-o só em operações que podem se repetir sem efeito.

O QUIC é a base do **HTTP/3**, que veremos no capítulo 13.

---

## Resumo

- Reenviar sem moderação leva ao colapso. O TCP deduz o estado da rede e regula sua janela.
- Subir somando e descer dividindo aproxima as conexões de uma divisão justa.
- Filas enormes mantêm a vazão e arruínam o atraso. AQM e SQM as encurtam, se aplicados no gargalo.
- O QUIC une transporte e criptografia, separa os fluxos e sobrevive à troca de rede.

## Exercícios

1. Uma conexão tem `cwnd` de 100 segmentos de 1.460 bytes e RTT de 50 ms. Qual é a taxa? E se o servidor for aproximado e o RTT cair para 10 ms?
2. No Reno, a janela está em 64 segmentos. Qual é o novo valor após três ACKs duplicados? E após um tempo esgotado? Justifique a diferença.
3. Durante um download, o `ping` ao **roteador** sobe para 300 ms. Ativar o SQM na fibra resolve?
4. Quantos RTTs a tabela de 11.2 levaria para entregar 300 KB, sem perdas e continuando a dobrar?

<details><summary>Respostas</summary>

1. 100 × 1.460 × 8 ÷ 0,05 ≈ 23,4 Mbps. Com 10 ms, a mesma janela rende cerca de 117 Mbps.
2. Cerca de 32; depois, 1. No primeiro caso, ACKs continuam chegando, sinal de que a rede ainda entrega. No segundo, não há sinal nenhum, e o prudente é recomeçar.
3. Não por si só. A fila está entre o notebook e o roteador, provavelmente no Wi-Fi.
4. Cinco. O quarto RTT leva 116,8 KB (total de 219 KB), e o quinto completa.
</details>

## A seguir

O transporte está completo. Só que, em toda a história, usamos o endereço `192.0.2.80`, e Ana digitou `loja.exemplo`. Quem fez a tradução?

**Fontes:** Kurose & Ross, §3.6–3.8 e §4.2.4–4.2.5; Tanenbaum, §5.3–5.4, §6.3, §6.5.10–6.6. Os números de 1986 são os do artigo de Van Jacobson, *Congestion Avoidance and Control* (1988). A janela inicial de 10 segmentos vem da RFC 6928; SQM e CAKE foram complementados.

---

**Navegação:** ← [10. Transporte: UDP e TCP](10-transporte-udp-e-tcp.md) · [Índice](00-indice.md) · [12. DNS](12-dns.md) →
