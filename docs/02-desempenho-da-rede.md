# 2. Desempenho: atraso, perda e vazão

**O que você vai aprender:** de onde vem a lentidão de uma rede, por que "mais megas" nem sempre ajudam e como localizar o trecho lento.
**Antes de começar:** o [capítulo 1](01-o-que-e-uma-rede.md), em especial a ideia de que pacotes dividem enlaces e podem formar filas.

---

## 2.1 "A Internet está lenta"

É sexta à noite. Ana reclama que a loja demora a abrir e pensa em contratar um plano mais caro. Bob pede calma: "lento" pode ser quatro coisas diferentes, e o plano só resolve uma delas.

Para entender, acompanhe **um** pacote dentro de **um** roteador.

1. O roteador lê o endereço, confere se há erros e escolhe a saída. É o atraso de **processamento**, em geral de microssegundos.
2. Se outros pacotes já aguardam aquela saída, o nosso espera a vez. É o atraso de **fila**, que pode ser zero ou enorme.
3. Chegada a vez, o roteador empurra os bits para o enlace, um após o outro. É o atraso de **transmissão**.
4. Já no enlace, cada bit precisa viajar até a outra ponta. É o atraso de **propagação**.

```
atraso em cada nó = processamento + fila + transmissão + propagação
```

O atraso total é a soma disso em todos os nós do caminho.

| Atraso | Depende de | Aumentar a banda ajuda? |
|---|---|---|
| Processamento | Do equipamento | Não |
| Fila | De quanto tráfego disputa a saída | Às vezes |
| Transmissão | Tamanho do pacote ÷ taxa do enlace | **Sim** |
| Propagação | Distância ÷ velocidade do sinal | **Não** |

---

## 2.2 Transmitir não é propagar

Esses dois atrasos são os mais confundidos, e a confusão custa dinheiro. Uma imagem ajuda.

> **Analogia do pedágio.** Dez carros viajam em caravana a 100 km/h. Há um pedágio a cada 100 km, que atende um carro a cada 12 segundos.
>
> - Para a caravana inteira passar pelo pedágio: 10 × 12 s = **2 minutos**. É a transmissão.
> - Para dirigir até o próximo: 100 km a 100 km/h = **1 hora**. É a propagação.
> - Até a caravana estar reunida no pedágio seguinte: **62 minutos**.
>
> Cada carro é um bit, a caravana é o pacote, e o pedágio é o roteador.
>
> **Onde a analogia falha:** carros podem andar a velocidades diferentes. Em um enlace, todos os bits viajam à mesma velocidade.

Contratar mais banda equivale a acelerar o **atendimento no pedágio**. A estrada continua com o mesmo comprimento.

Vamos aos números. Um pacote de 1.500 bytes (12.000 bits) sai de um roteador por um enlace de 100 Mbps com 2.000 km de fibra. Na fibra, o sinal viaja a cerca de 200 milhões de metros por segundo, dois terços da velocidade da luz no vácuo.

- Transmissão: 12.000 bits ÷ 100.000.000 bits/s = 0,00012 s = **0,12 ms**.
- Propagação: 2.000.000 m ÷ 200.000.000 m/s = 0,01 s = **10 ms**.

Se Bob dobrar a banda para 200 Mbps, a transmissão cai para 0,06 ms, e o total passa de 10,12 ms para 10,06 ms. Ninguém percebe. Para reduzir os 10 ms, só há um jeito: **aproximar** o servidor. É por isso que grandes sites espalham cópias pelo mundo, assunto do capítulo 13.

A situação se inverte quando o volume é grande. Baixar um vídeo de 1 GB exige transmitir oito bilhões de bits, e aí a banda manda. A pergunta útil é sempre: neste caso, o que domina?

---

## 2.3 A fila, o atraso que muda com a hora

A distância até a loja é a mesma às 10h e às 21h. Se a demora só aparece à noite, processamento, transmissão e propagação são inocentes: eles não olham o relógio. Resta a fila.

Uma fila se forma quando pacotes chegam mais depressa do que saem. Medimos essa pressão com a **intensidade de tráfego**:

```
intensidade = (L × a) ÷ R

L = tamanho médio do pacote, em bits
a = pacotes que chegam por segundo
R = taxa do enlace, em bits por segundo
```

O numerador é o que chega por segundo; o denominador, o que consegue sair. Com pacotes de 12.000 bits em um enlace de 100 Mbps:

- 4.000 pacotes por segundo: 48 Mbps ÷ 100 Mbps = **0,48**. Quase não há fila.
- 8.000 por segundo: **0,96**. Qualquer rajada cria uma fila que demora a esvaziar.
- 9.000 por segundo: **1,08**. Chega mais do que sai. A fila cresce sem parar.

O ponto importante é que o atraso **não cresce em linha reta**. De 0,2 para 0,4, pouco muda. De 0,90 para 0,95, pode dobrar. Acontece o mesmo em uma avenida: com metade da ocupação tudo flui, mas perto do limite uma única freada provoca engarrafamento. A razão é que os pacotes não chegam espaçados como em um relógio, e sim em rajadas; quanto menor a folga, menos chance o enlace tem de se recuperar entre uma e outra.

### Quando a fila enche

A memória do roteador é finita. Com a fila cheia, o próximo pacote é **descartado**. O roteador não avisa ninguém e não guarda cópia. São os hosts, nas pontas, que percebem a falta e reenviam o que se perdeu, como veremos no capítulo 10. Do ponto de vista da Ana, a perda aparece como mais demora, porque reenviar leva tempo.

---

## 2.4 Vazão: quem manda é o trecho mais estreito

O atraso diz quanto tempo um pacote leva. A **vazão** (*throughput*) diz quantos bits chegam por segundo. Não a confunda com a **largura de banda**, que é a capacidade máxima de um enlace: a banda é o que o cano comporta, a vazão é o que de fato sai na torneira.

Um caminho com vários enlaces nunca é mais rápido que o mais lento deles, o **gargalo**:

```
servidor --1 Gbps-- roteador --500 Mbps-- roteador doméstico --40 Mbps, Wi-Fi do quarto-- notebook
                                                                ^ gargalo
```

Ana paga por 500 Mbps e recebe 40 no quarto. O plano mais caro alargaria um trecho que já está folgado. O dinheiro seria mais bem gasto em um cabo ou em um ponto de Wi-Fi mais próximo.

Há ainda uma armadilha de unidades. Provedores anunciam **bits** por segundo (Mbps, com "b" minúsculo), e programas mostram **bytes** (MB/s, com "B" maiúsculo). Como 1 byte tem 8 bits, um plano de 100 Mbps nunca mostrará mais que 12,5 MB/s. Não é propaganda enganosa, é conversão.

---

## 2.5 Investigando a noite de sexta

Bob sugere medir em vez de adivinhar. Duas ferramentas bastam.

### `ping`: quanto tempo leva ir e voltar?

O `ping` envia uma mensagem pequena e mede o **RTT** (*round-trip time*, tempo de ida e volta). Ele mostra também quantas se perderam e o quanto o tempo oscila. Essa oscilação se chama **jitter** e prejudica chamadas de voz mesmo quando a média é boa, porque a fala chega aos trancos.

```bash
ping -c 20 192.168.0.1    # até o roteador da casa
ping -c 20 1.1.1.1        # até um servidor na Internet
```

A escolha dos dois destinos é o segredo. O primeiro mede só a casa; o segundo, a casa **mais** o provedor. Comparando os dois, Bob isola o trecho:

| Até o roteador | Até a Internet | Conclusão |
|---|---|---|
| 2 ms | 12 ms | Tudo normal |
| 90 ms | 100 ms | O problema está dentro de casa, provavelmente no Wi-Fi |
| 2 ms | 180 ms | A casa está bem; o problema vem depois |

### `traceroute`: por onde passa?

O `traceroute` lista os roteadores do caminho e o tempo até cada um:

```
1  192.168.0.1      1 ms
2  100.64.0.1       5 ms
3  198.51.100.9     8 ms
4  203.0.113.4    115 ms
5  192.0.2.80     117 ms
```

Do salto 3 ao 4, o tempo pula de 8 para 115 ms e **permanece alto** no salto seguinte. Isso sugere um enlace longo, talvez um cabo submarino, ou uma fila naquele ponto. Se apenas o salto 4 fosse alto e o 5 voltasse a 9 ms, não haveria problema: seria só um roteador que dá baixa prioridade a responder testes. Um `*` indica falta de resposta, comum e quase sempre inofensiva.

### O teste que revela filas

Bob repete o `ping` para `1.1.1.1` em dois momentos: com a rede parada, 12 ms; durante o envio das fotos do novo catálogo, 310 ms. A distância não mudou. Os 298 ms a mais são **fila**, formada na saída da própria casa.

Mistério resolvido: toda sexta à noite o notebook envia o backup das fotos. O plano mais caro talvez aliviasse o sintoma, mas a causa é uma fila longa demais, problema chamado de *bufferbloat*, com solução própria no capítulo 11.

---

## 2.6 Rápido para quê?

"Internet rápida" não significa a mesma coisa para todos os usos. Um download de 10 GB não se importa com 200 ms de atraso, desde que a vazão seja alta. Uma chamada de voz usa menos de 0,1 Mbps, mas se torna impossível com meio segundo de atraso, porque as pessoas começam a falar ao mesmo tempo.

| Aplicação | Precisa de | Tolera |
|---|---|---|
| Baixar arquivo | Vazão | Atraso |
| Vídeo gravado | Vazão estável | Algum atraso: o player guarda alguns segundos de reserva |
| Chamada de voz | Atraso e jitter baixos | Pequenas perdas |
| Jogo on-line | Atraso baixo | Vazão modesta |

Por isso, antes de otimizar, pergunte **qual** desempenho faz falta.

---

## Resumo

- Um pacote sofre quatro atrasos: processamento, fila, transmissão e propagação.
- A banda reduz a transmissão. Só a proximidade reduz a propagação.
- A fila é o atraso que varia; ela dispara quando o enlace se aproxima do limite e, cheia, descarta pacotes.
- A vazão de um caminho é a do seu gargalo.
- Medir por trechos, e com a rede parada e carregada, mostra onde está o problema.

## Exercícios

1. Calcule o atraso de transmissão de um pacote de 1.500 bytes em um enlace de 10 Mbps. Compare com o valor em 100 Mbps.
2. O `ping` até o roteador dá 2 ms. Até a Internet, 15 ms de manhã e 180 ms toda noite. Qual atraso é o suspeito? Por que não pode ser a propagação?
3. Quanto tempo leva, no mínimo, para baixar um arquivo de 1 GB (8 × 10⁹ bits) a 80 Mbps? Cite dois motivos para demorar mais que isso.
4. Uma empresa em Recife usa um sistema hospedado em Tóquio, e cada clique demora. O diretor quer dobrar a banda. O que você pergunta e o que sugere?

<details><summary>Respostas</summary>

1. 12.000 ÷ 10.000.000 = 1,2 ms, dez vezes os 0,12 ms do enlace dez vezes mais rápido.
2. Fila, em algum ponto fora de casa. A propagação depende da distância, que não muda com a hora.
3. 8 × 10⁹ ÷ 80 × 10⁶ = 100 s. Pode demorar mais por perdas e reenvios, por outro tráfego dividindo o enlace ou por um gargalo em outro ponto.
4. Pergunte o RTT e o tamanho do que é transferido a cada clique. Se são poucos dados, a propagação domina e a banda não ajuda. Sugira aproximar o servidor dos usuários ou reduzir o número de idas e voltas por clique.
</details>

## A seguir

Seguimos o pacote por fora e medimos seu tempo. Falta abri-lo. Como o roteador sabe onde está o endereço, e como o navegador sabe que aquilo é a foto de um vaso? O capítulo 3 mostra como a rede organiza essas informações em camadas.

**Fontes:** Kurose & Ross, §1.4 (inclui a analogia do pedágio); Tanenbaum, §6.7.

---

**Navegação:** ← [1. O que é uma rede](01-o-que-e-uma-rede.md) · [Índice](00-indice.md) · [3. Camadas e encapsulamento](03-camadas-e-encapsulamento.md) →
