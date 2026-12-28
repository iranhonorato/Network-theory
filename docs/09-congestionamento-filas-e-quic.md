# 9. Congestionamento, filas e QUIC

**Neste capítulo:** como milhões de conexões dividem a rede sem travá-la, e por que filas grandes demais são ruins.
**Pré-requisito:** [capítulo 8](08-transporte-udp-e-tcp.md). O controle de fluxo protege o receptor. Falta proteger **a rede no meio**.

---

## 9.1 O problema

- Muitos emissores rápidos demais → filas cheias → perdas → retransmissões → ainda mais tráfego.
- No limite, a rede trabalha muito e entrega pouco: o **colapso por congestionamento**, que ocorreu de fato na Internet em 1986.

### A dificuldade

- O emissor não enxerga os roteadores. Precisa **deduzir** o estado da rede por sinais:
  - **perda** de pacotes;
  - **aumento do RTT**;
  - **ECN**: o roteador marca o pacote em vez de descartá-lo.

---

## 9.2 Como o TCP regula a velocidade

A **janela de congestionamento** (`cwnd`) limita os dados em trânsito:

```
taxa ≈ cwnd / RTT
em trânsito ≤ mínimo(cwnd, janela do receptor)
```

### Fase 1: partida lenta

- Começa com poucos segmentos e **dobra** a cada RTT: 1, 2, 4, 8, 16…
- Apesar do nome, cresce de forma exponencial.

### Fase 2: prevenção de congestionamento

- A partir de um limiar, soma **1 segmento** por RTT.

### Reação à perda (TCP Reno)

- **Três ACKs duplicados**: ainda há pacotes chegando. Corta a janela **pela metade**.
- **Tempo esgotado**: sinal grave. Volta a **1** segmento.

```
cwnd
 |        /|      /|      /|
 |      /  |    /  |    /  |
 |    /    |  /    |  /    |
 |  /      |/      |/
 +---------------------------- tempo
```

- Esse desenho de serra vem da regra **AIMD**: sobe somando, desce dividindo. Ela tende a dividir a capacidade de forma justa entre conexões com RTT parecido.

> É como achar a velocidade máxima de uma estrada às escuras: acelere aos poucos e freie forte ao primeiro sinal de problema.

---

## 9.3 Algoritmos modernos

- **CUBIC**: padrão no Linux. Após uma perda, volta rápido até perto do nível anterior e então avança com cautela.
- **BBR**: estima a vazão do gargalo e o RTT mínimo, em vez de esperar pela perda.

```bash
sysctl net.ipv4.tcp_congestion_control    # algoritmo em uso no Linux
```

---

## 9.4 Bufferbloat: quando a fila vira o problema

- Memória é barata, então os equipamentos ganharam filas enormes. Parecia bom: menos perdas.
- Só que o TCP baseado em perda **só freia quando perde**. Ele enche a fila inteira antes disso.
- A vazão continua ótima, mas **todos** os pacotes esperam na fila, inclusive os da chamada de vídeo.

### Exemplo

Fila de 1 MB (8 milhões de bits) em um envio de 20 Mbps:

```
8.000.000 / 20.000.000 = 0,4 s = 400 ms de espera
```

O `ping`, que era de 10 ms, passa de 400 ms durante um envio de arquivos.

### Soluções

- **AQM** (gestão ativa de filas): agir **antes** de encher.
  - **CoDel** observa há quanto tempo os pacotes esperam. **fq_codel** e **CAKE** também separam os fluxos.
  - **PIE** é usado em redes a cabo DOCSIS 3.1.
- **SQM** no roteador doméstico: limita a velocidade a um valor um pouco **abaixo** do contratado. A fila passa a se formar no seu roteador, onde você a controla, e não no modem.

### Limites do SQM

- O ajuste precisa estar no **gargalo**. Se a fila se forma no Wi-Fi, limitar só a fibra não resolve.
- Para descobrir, compare o `ping` ao **roteador** e à **Internet** durante um download (capítulo 2).

---

## 9.5 Escalonamento: quem sai primeiro?

- **FIFO**: por ordem de chegada. Simples; um download atrapalha todos.
- **Prioridade**: voz antes de arquivos. Pode deixar a classe baixa sem atendimento.
- **Round-robin**: alterna entre as classes.
- **WFQ**: alterna com pesos, garantindo uma fração a cada classe.

**QoS** é o nome geral para tratar tráfegos de forma diferente. No Wi-Fi, chama-se **WMM**.

---

## 9.6 QUIC: o transporte repensado

### Limites do TCP com TLS

- Abrir a conexão e depois negociar a criptografia custa vários RTTs.
- **Bloqueio de cabeça de fila**: um segmento perdido trava tudo o que vem depois, mesmo dados sem relação.
- O TCP vive no sistema operacional e em equipamentos intermediários. Mudá-lo leva anos.

### O que o QUIC faz

- Roda **sobre UDP**, dentro da aplicação.
- Une transporte e criptografia: **1 RTT** para começar, ou **0 RTT** ao retomar uma conversa.
- **Fluxos independentes**: a perda em um não trava os outros.
- **Identificador de conexão**: troque do Wi-Fi para o 4G sem reconectar.
- É a base do **HTTP/3** (capítulo 11).

> **Cuidado com o 0-RTT.** Os dados do primeiro envio podem ser **repetidos** por um atacante. Só servem para operações sem efeito, como uma leitura.

---

## Resumo

- O TCP aumenta a taxa até ver sinais de congestionamento e então recua.
- Vazão alta não garante boa experiência: filas longas criam atraso.
- AQM e SQM mantêm as filas curtas, desde que aplicados no gargalo.
- QUIC une transporte e criptografia, com fluxos independentes.

## Exercícios

1. `cwnd` de 100 segmentos de 1.460 bytes e RTT de 50 ms. Qual é a taxa aproximada?
2. A janela está em 64 e chegam três ACKs duplicados. Qual é o novo valor no Reno?
3. Durante um download, o `ping` ao **roteador** sobe para 300 ms. O SQM na fibra resolve?

<details><summary>Respostas</summary>

1. 100 × 1.460 × 8 ÷ 0,05 ≈ 23,4 Mbps.
2. Cerca de 32.
3. Não por si só. A fila está no trecho entre o notebook e o roteador, provavelmente no Wi-Fi.
</details>

**Fontes:** Kurose & Ross, §3.6–3.8 e §4.2.4–4.2.5; Tanenbaum, §5.3–5.4, §6.3, §6.5.10–6.6.

---

**Navegação:** ← [8. Transporte: UDP e TCP](08-transporte-udp-e-tcp.md) · [Índice](00-indice.md) · [10. DNS: os nomes da Internet](10-dns.md) →
