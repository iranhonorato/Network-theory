# 2. Desempenho: atraso, perda e vazão

**Neste capítulo:** por que uma rede é "lenta" e como descobrir qual parte está lenta.
**Pré-requisito:** [capítulo 1](01-o-que-e-uma-rede.md). Vimos que pacotes dividem os enlaces e podem formar filas. Agora vamos medir isso.

---

## 2.1 Os quatro atrasos

Em cada roteador, um pacote sofre quatro atrasos:

| Atraso | O que é | Depende de |
|---|---|---|
| **Processamento** | Ler o cabeçalho e decidir a saída | Do equipamento; em geral microssegundos |
| **Fila** | Esperar a vez de sair | Do congestionamento; **varia muito** |
| **Transmissão** | Colocar todos os bits no enlace | Tamanho do pacote (L) ÷ taxa (R) |
| **Propagação** | O bit viajar até o outro lado | Distância (d) ÷ velocidade (s) |

```
atraso do nó = processamento + fila + transmissão + propagação
```

### Transmissão e propagação não são a mesma coisa

> **Analogia do pedágio.** Uma caravana de 10 carros viaja a 100 km/h. Os pedágios ficam a cada 100 km e atendem um carro a cada 12 segundos.
>
> - Liberar a caravana inteira leva 10 × 12 s = **2 minutos** (transmissão).
> - Dirigir até o próximo pedágio leva **1 hora** (propagação).
> - Total: **62 minutos**.
>
> Cada carro é um bit, a caravana é o pacote e o pedágio é o roteador.

- Contratar mais banda acelera o **pedágio**. Não encurta a **estrada**.
- Por isso, 1 Gbps não elimina o atraso até um servidor em outro continente.

### Exemplo numérico

Pacote de 1.500 bytes (12.000 bits), enlace de 100 Mbps, distância de 2.000 km, sinal a 2 × 10⁸ m/s:

- Transmissão: 12.000 ÷ 100.000.000 = **0,12 ms**
- Propagação: 2.000.000 ÷ 200.000.000 = **10 ms**

Aqui a distância domina. Dobrar a banda economizaria 0,06 ms.

---

## 2.2 A fila: o atraso que muda

### Intensidade de tráfego

```
intensidade = (L × a) / R

L = bits por pacote
a = pacotes que chegam por segundo
R = taxa do enlace, em bits por segundo
```

- **Perto de 0:** quase não há fila.
- **Perto de 1:** a fila cresce muito depressa.
- **Acima de 1:** chega mais do que sai. A fila só aumenta.

> Uma estrada com 50% de ocupação flui bem. Com 95%, qualquer freada vira engarrafamento. O atraso **não** cresce em linha reta.

### Perda de pacotes

- A memória do roteador é finita. Fila cheia significa pacote **descartado**.
- Quem percebe e reenvia são as pontas (capítulo 10), não o roteador.

---

## 2.3 Vazão e gargalo

- **Largura de banda**: a capacidade do enlace.
- **Vazão** (*throughput*): o que de fato chega por segundo.
- A vazão de um caminho é limitada pelo **enlace mais estreito**, o **gargalo**.

```
servidor --1 Gbps-- roteador --500 Mbps-- roteador doméstico --40 Mbps (Wi-Fi)-- notebook
                                                              ^ gargalo
```

A Ana contratou 500 Mbps, mas o Wi-Fi do quarto entrega 40. Mudar de plano não ajuda; melhorar o Wi-Fi, sim.

### Bits e bytes

- Provedores anunciam **bits** por segundo (Mbps). Programas costumam mostrar **bytes** (MB/s).
- 1 byte = 8 bits. Logo, 100 Mbps equivalem a no máximo 12,5 MB/s.

---

## 2.4 Medindo

### Vocabulário

- **RTT** (*round-trip time*): tempo de ida e volta.
- **Jitter**: variação do atraso. Atrapalha chamadas e jogos mesmo quando a média é boa.

### `ping`: mede RTT e perda

```bash
ping -c 20 192.168.0.1    # até o seu roteador
ping -c 20 1.1.1.1        # até um servidor na Internet
```

- RTT alto **já no roteador**: o problema está dentro de casa, geralmente no Wi-Fi.
- RTT bom no roteador e ruim depois: o problema está adiante.

### `traceroute`: mostra o caminho

```
1  192.168.0.1      1 ms
2  100.64.0.1       5 ms
3  200.0.2.9        8 ms
4  203.0.113.4    115 ms   <- salto grande: provável enlace longo
5  198.51.100.7   117 ms
```

- Um aumento que **se mantém** nos saltos seguintes sugere distância ou fila naquele trecho.
- Um valor alto **isolado** costuma ser só um roteador que responde devagar a testes. Não indica problema.
- `*` significa sem resposta. Muitos roteadores ignoram esse tipo de pacote.

### O teste mais revelador: ping sob carga

1. Rode `ping` com a rede parada.
2. Inicie um download grande e observe o `ping`.
3. Se subir de 10 ms para 300 ms, há **fila excessiva** no gargalo. Isso se chama *bufferbloat*, e o capítulo 11 explica.

---

## 2.5 O que cada aplicação precisa

| Aplicação | Precisa de | Tolera |
|---|---|---|
| Download | Vazão | Atraso |
| Vídeo gravado | Vazão estável | Algum atraso (usa memória de reserva) |
| Chamada de voz | Atraso e jitter baixos | Pequenas perdas |
| Jogo online | Atraso baixo | Vazão baixa |

"Internet rápida" quer dizer coisas diferentes para cada uso.

---

## Resumo

- Atraso = processamento + fila + transmissão + propagação.
- Banda reduz a transmissão, não a propagação.
- A fila dispara quando o enlace se aproxima do limite.
- A vazão é ditada pelo gargalo.
- Medir por trechos mostra **onde** está o problema.

## Exercícios

1. Calcule o atraso de transmissão de 1.500 bytes em 10 Mbps.
2. `ping` até o roteador: 2 ms. Até a Internet: 180 ms, só à noite. Qual atraso é o suspeito?
3. Um arquivo de 1 GB (8 × 10⁹ bits) a 80 Mbps leva quanto tempo?

<details><summary>Respostas</summary>

1. 12.000 ÷ 10.000.000 = 1,2 ms.
2. Fila, fora de casa. A propagação não muda com o horário.
3. 100 segundos.
</details>

**Fontes:** Kurose & Ross, §1.4 (inclui a analogia do pedágio); Tanenbaum, §6.7.

---

**Navegação:** ← [1. O que é uma rede](01-o-que-e-uma-rede.md) · [Índice](00-indice.md) · [3. Camadas e encapsulamento](03-camadas-e-encapsulamento.md) →
