# 5. Wi-Fi e redes móveis

**Neste capítulo:** o que muda quando o cabo desaparece.
**Pré-requisito:** [capítulo 4](04-camada-fisica-enlace-e-ethernet.md). O Wi-Fi resolve os mesmos problemas da Ethernet (quadros, MAC, disputa pelo meio) em um ambiente muito pior.

---

## 5.1 Por que o rádio é difícil

- **Atenuação**: o sinal enfraquece com a distância e com obstáculos.
- **Interferência**: outras redes, Bluetooth, micro-ondas.
- **Multipercurso**: o sinal reflete e chega em cópias desencontradas.
- **Meio aberto**: qualquer um por perto pode ouvir. É uma questão de segurança, não só de desempenho.

### O terminal oculto

```
A  )))   ponto de acesso   (((  C
     A e C não se ouvem, mas ambos alcançam o ponto de acesso
```

A escuta, acha o canal livre e transmite. C faz o mesmo. Os sinais colidem no meio, e nenhum dos dois percebe.

---

## 5.2 A arquitetura do Wi-Fi (802.11)

- **AP** (ponto de acesso): o elo entre o rádio e a rede com fio.
- **SSID**: o nome da rede. **BSSID**: o MAC do AP.
- **Associação**: o aparelho ouve os anúncios (*beacons*), escolhe um AP, autentica-se e se associa.

> O nome da rede **não prova nada**. Qualquer pessoa pode criar um AP chamado "Cafeteria". Isso é um *evil twin*, assunto do capítulo 20.

### Bandas

| Banda | Alcance | Velocidade | Observação |
|---|---|---|---|
| 2,4 GHz | Maior | Menor | Congestionada; só os canais 1, 6 e 11 não se sobrepõem |
| 5 GHz | Médio | Maior | Muitos canais |
| 6 GHz | Menor | Maior | Wi-Fi 6E e 7; pouca interferência |

### Gerações

| Nome | Padrão | Destaque |
|---|---|---|
| Wi-Fi 4 | 802.11n | Várias antenas (MIMO) |
| Wi-Fi 5 | 802.11ac | Canais largos em 5 GHz |
| Wi-Fi 6/6E | 802.11ax | OFDMA: atende vários aparelhos de uma vez |
| Wi-Fi 7 | 802.11be | Uso simultâneo de várias bandas |

---

## 5.3 CSMA/CA: evitar em vez de detectar

- No rádio, o próprio sinal abafa os demais. Não dá para transmitir e ouvir colisões, então o CSMA/**CD** não serve.
- O Wi-Fi usa CSMA/**CA** (*collision avoidance*):

1. Escuta o canal.
2. Se estiver livre, espera um intervalo curto chamado DIFS.
3. Se estiver ocupado, sorteia uma contagem, que só avança com o canal livre.
4. Transmite o quadro **inteiro**.
5. Aguarda um **ACK**. Sem ele, supõe colisão, sorteia uma espera maior e tenta de novo.

### RTS/CTS

- Para o terminal oculto, o aparelho pode pedir licença (**RTS**). O AP responde com **CTS**, que **todos** ouvem, e os outros aguardam.

### Consequências práticas

- Só um transmite por vez no canal (OFDMA e MIMO multiusuário suavizam isso). O **tempo de ar** é o recurso escasso.
- Um aparelho distante e lento ocupa o ar por mais tempo e prejudica os demais.
- Por causa de esperas, ACKs e cabeçalhos, a vazão real fica bem abaixo da taxa anunciada na caixa.

---

## 5.4 O quadro e os três endereços

O quadro Wi-Fi usa normalmente três MACs, porque o AP é um intermediário no enlace:

1. quem recebe no rádio;
2. quem transmite no rádio;
3. o destino ou a origem na rede com fio, como o roteador.

Se a Ana andar entre dois APs da **mesma** rede local, ela mantém o IP e as conexões. O switch reaprende em qual porta ela está.

---

## 5.5 Melhorando um Wi-Fi

- **Posição**: AP no alto, central, longe de metal e do micro-ondas.
- **Banda**: prefira 5 ou 6 GHz quando estiver perto.
- **Canal**: em 2,4 GHz, use 1, 6 ou 11, o menos ocupado, com largura de 20 MHz.
- **Cabo** para o que não se move: TV, computador de mesa, console. Libera o ar para os outros.
- **Repetidores** que usam o mesmo rádio para receber e reenviar reduzem a vazão. Ligar os APs por cabo é melhor.

### Diagnóstico no Linux

```bash
iw dev wlan0 link       # sinal, frequência e taxa da conexão atual
nmcli dev wifi list     # redes próximas e seus canais
```

Troque `wlan0` pelo nome da sua interface (`ip link`).

| Sinal (dBm) | Qualidade |
|---|---|
| -30 a -50 | Excelente |
| -51 a -67 | Boa |
| -68 a -75 | Fraca |
| abaixo de -75 | Instável |

Quanto mais perto de zero, melhor.

---

## 5.6 Bluetooth e redes móveis

### Bluetooth

- Curto alcance e baixo consumo, em 2,4 GHz.
- Um aparelho central coordena até sete periféricos ativos no modo clássico.
- Salta de frequência para fugir de interferência.

### Redes celulares (4G/5G)

- O território é dividido em **células**, cada uma com sua estação rádio-base.
- O **SIM** guarda a identidade do assinante e uma chave secreta.
- **Handover**: a rede transfere o aparelho de uma célula para outra sem derrubar a conexão.
- No **4G**, voz e dados são pacotes IP. O **5G** traz mais faixas de frequência, menor atraso e funções de rede em software.

### Diferença essencial

| | Wi-Fi | Celular |
|---|---|---|
| Espectro | Livre, sujeito a interferência | Licenciado |
| Quem coordena | Disputa entre aparelhos | A estação agenda as transmissões |
| Cobertura | Dezenas de metros | Centenas de metros a quilômetros |

---

## 5.7 Efeito nas camadas de cima

- Perdas no rádio podem parecer **congestionamento** para o TCP, que então desacelera sem necessidade (capítulo 11).
- O Wi-Fi atenua isso com retransmissões locais. O preço é o aumento do **jitter**.

---

## Resumo

- O rádio é compartilhado, ruidoso e aberto a quem ouve.
- O Wi-Fi evita colisões (CSMA/CA) e confirma cada quadro.
- O tempo de ar é o recurso a economizar.
- Redes celulares agendam o uso do espectro.

## Exercícios

1. Por que o Wi-Fi precisa de ACK no enlace e a Ethernet não?
2. Um vizinho usa o canal 3 em 2,4 GHz. Quais redes ele atrapalha?
3. Por que um celular antigo no fim do corredor deixa a rede inteira mais lenta?

<details><summary>Respostas</summary>

1. Porque perdas são frequentes e a colisão não pode ser detectada durante a transmissão.
2. As dos canais 1 e 6, pois se sobrepõe a ambos.
3. Ele transmite devagar e ocupa mais tempo de ar.
</details>

**Fontes:** Kurose & Ross, cap. 7; Tanenbaum, §2.6 e §4.4–4.5. As informações sobre Wi-Fi 6E e 7 são posteriores aos livros.

---

**Navegação:** ← [4. Camada física, enlace e Ethernet](04-camada-fisica-enlace-e-ethernet.md) · [Índice](00-indice.md) · [6. IP e endereçamento](06-ip-e-enderecamento.md) →
