# 5. Wi-Fi e redes móveis

**O que você vai aprender:** por que o rádio é mais difícil que o cabo, como o Wi-Fi organiza a disputa pelo ar e o que fazer para melhorá-lo.
**Antes de começar:** quadros, endereços MAC, colisões e recuo exponencial ([capítulo 4](04-camada-fisica-enlace-e-ethernet.md)).

---

## 5.1 O ateliê nos fundos

Na sala, o notebook da Ana baixa a 300 Mbps. No ateliê, a dez metros e duas paredes dali, a 12. E, quando ela esquenta a argila no micro-ondas, a chamada de vídeo congela. O provedor não tem nada a ver com isso. Bem-vinda ao rádio.

Quatro características tornam o ar um meio difícil:

- **Atenuação.** O sinal se espalha e enfraquece com a distância, e cada parede absorve uma parte.
- **Interferência.** Outros emissores usam a mesma faixa: a rede do vizinho, aparelhos Bluetooth, o micro-ondas.
- **Multipercurso.** O sinal ricocheteia em paredes e móveis, e cópias dele chegam em instantes ligeiramente diferentes, embaralhando-se.
- **Meio aberto.** Qualquer um ao alcance pode ouvir. Um cabo exige acesso físico; o rádio atravessa a janela.

O último item é de segurança e volta no capítulo 21. Os três primeiros explicam a queda no ateliê: pelo limite de Shannon, sinal mais fraco e ruído maior significam teto menor. O Wi-Fi reage escolhendo automaticamente uma codificação mais lenta e mais resistente.

---

## 5.2 Quem são os participantes

O nome técnico do Wi-Fi é **IEEE 802.11**. No centro está o **ponto de acesso**, ou **AP** (*Access Point*), que liga o rádio à rede com fio. Em casa, ele fica dentro da caixinha do provedor.

Antes de trocar dados, o notebook precisa entrar na rede:

1. O AP anuncia sua presença várias vezes por segundo, em quadros chamados ***beacons***. Eles trazem o **SSID**, o nome da rede ("Casa da Ana"), e o **BSSID**, o MAC do AP.
2. O notebook ouve os anúncios de todos os canais e escolhe uma rede conhecida.
3. **Autentica-se**, provando que sabe a senha.
4. **Associa-se**: o AP passa a tratá-lo como membro da rede e a repassar seus quadros.

Só então ele pede um endereço IP, etapa que veremos no capítulo 7.

> **O nome não prova nada.** O SSID é apenas um texto anunciado. Qualquer pessoa pode criar uma rede chamada "Cafeteria" ou "Casa da Ana". Esse golpe se chama *evil twin*, o gêmeo malvado, e está no capítulo 20.

### Bandas e gerações

O AP escolhe em que faixa de frequência trabalhar. A regra geral é que frequências mais altas têm mais espaço, mas atravessam pior as paredes.

| Banda | Alcance | Velocidade | Observação |
|---|---|---|---|
| 2,4 GHz | Maior | Menor | Lotada; nela também operam Bluetooth e micro-ondas |
| 5 GHz | Médio | Maior | Muito mais canais |
| 6 GHz | Menor | Maior | A mais nova e vazia; exige aparelhos recentes |

Cada banda se divide em **canais**. Em 2,4 GHz, os canais vizinhos se sobrepõem, e só três convivem sem se atrapalhar: **1, 6 e 11**.

As gerações foram atacando os problemas um a um. O Wi-Fi 4 (802.11n) passou a usar várias antenas ao mesmo tempo, técnica chamada **MIMO**, que transforma o multipercurso de defeito em vantagem: caminhos diferentes levam fluxos diferentes. O Wi-Fi 5 (802.11ac) alargou os canais em 5 GHz. O Wi-Fi 6 (802.11ax) trouxe o **OFDMA**, que divide um canal entre vários aparelhos em uma mesma transmissão, e sua variante 6E abriu a banda de 6 GHz. O Wi-Fi 7 (802.11be) usa várias bandas simultaneamente.

---

## 5.3 A disputa pelo ar

O notebook, o celular e a TV dividem o mesmo canal. Isso parece a Ethernet antiga, com seu "escute enquanto fala e pare ao detectar colisão". No rádio, porém, esse método falha por dois motivos.

O primeiro é que, ao transmitir, o próprio sinal ensurdece o aparelho: chega à antena com força muitíssimo maior que a de qualquer outro. O segundo é que uma colisão pode ocorrer onde o emissor não está. É o caso do **terminal oculto**:

```
notebook no ateliê )))     AP na sala     ((( celular na varanda
       os dois alcançam o AP, mas não ouvem um ao outro
```

O notebook escuta, acha o ar livre e transmite. O celular faz o mesmo. Os sinais se destroem **no AP**, e nenhum dos dois percebe.

Se não dá para detectar, é preciso **evitar**. Daí o CSMA/**CA** (*Collision Avoidance*):

1. O notebook quer transmitir e escuta o canal.
2. Se estiver livre, ainda aguarda um intervalo curto obrigatório.
3. Se estiver ocupado, sorteia um número e faz uma contagem regressiva, que só avança enquanto o canal está livre. O sorteio evita que todos disparem juntos assim que o ar se liberar.
4. Ao chegar a zero, transmite o quadro **inteiro**. Não há como parar no meio.
5. O receptor confere o CRC e devolve uma confirmação, o **ACK** (*acknowledgment*).
6. Sem ACK, o notebook supõe que houve colisão, dobra o intervalo do sorteio e recomeça.

Repare na diferença: a Ethernet não confirma quadros porque erros em cabo são raros. No Wi-Fi, a perda é rotina, e esperar que as camadas de cima a corrigissem seria lento demais.

Para o terminal oculto, há um recurso opcional. O notebook envia um pedido curto, o **RTS** (*Request to Send*), e o AP responde com um **CTS** (*Clear to Send*). O celular pode não ter ouvido o pedido, mas ouve a resposta, pois está ao alcance do AP, e fica em silêncio pelo tempo indicado. Como os dois quadros extras custam tempo, o recurso só compensa para quadros grandes.

---

## 5.4 O recurso escasso é o tempo

Só um aparelho transmite por vez em um canal. (O OFDMA e o MIMO multiusuário suavizam a regra, sem aboli-la.) Logo, o que se divide não são megabits, e sim **tempo de ar**. A consequência é contraintuitiva.

Imagine o notebook a 300 Mbps e um celular antigo, longe do AP, a 6 Mbps. Cada um quer enviar um quadro de 1.500 bytes (12.000 bits):

- Notebook: 12.000 ÷ 300.000.000 = **0,04 ms**.
- Celular: 12.000 ÷ 6.000.000 = **2 ms**.

Alternando um quadro para cada, o celular ocupa 98% do tempo. O notebook fica reduzido a pouco menos de 6 Mbps, embora sua conexão seja excelente. Um aparelho lento prejudica **todos**.

A conta ignora esperas, ACKs e cabeçalhos, que consomem ainda mais. É por isso também que a vazão real fica bem abaixo do número impresso na caixa do roteador: ele é a taxa bruta máxima, em condições ideais, às vezes somando bandas que um mesmo aparelho nem usa juntas.

### Um quadro com três endereços

O quadro Ethernet tem dois MACs; o do Wi-Fi costuma ter três. O motivo é que o AP é um intermediário **dentro** do mesmo enlace. Quando o notebook envia algo ao roteador, o quadro precisa dizer quem recebe no rádio (o AP), quem transmite no rádio (o notebook) e a quem se destina na rede com fio (o roteador). O AP então monta um quadro Ethernet comum e o entrega.

Isso traz uma vantagem. Se a casa tiver dois APs na mesma rede local, Ana pode caminhar entre eles sem perder a chamada: o endereço IP não muda, e o switch apenas reaprende em qual porta o notebook está.

---

## 5.5 Consertando o Wi-Fi do ateliê

Com o mecanismo na cabeça, as soluções deixam de ser superstição. Bob começa medindo:

```bash
iw dev wlan0 link       # sinal, frequência e taxa da conexão atual
nmcli dev wifi list     # redes próximas e seus canais
```

Troque `wlan0` pelo nome da interface mostrado em `ip link`. O sinal aparece em **dBm**, uma escala logarítmica em que números mais próximos de zero são melhores. A cada 10 a menos, a potência cai dez vezes.

| Sinal | Qualidade |
|---|---|
| -30 a -50 dBm | Excelente |
| -51 a -67 dBm | Boa; suficiente para chamadas |
| -68 a -75 dBm | Fraca |
| abaixo de -75 dBm | Instável |

As faixas são orientações práticas, não limites do padrão. No ateliê, o sinal é de -76 dBm. As opções, da mais simples à mais trabalhosa:

1. **Mover o AP** para um lugar alto e central, longe de metal. Menos paredes, mais sinal.
2. **Trocar de canal** se o vizinho ocupar o mesmo. Em 2,4 GHz, escolha entre 1, 6 e 11.
3. **Escolher a banda.** Perto do AP, 5 ou 6 GHz. No ateliê, 2,4 GHz talvez chegue melhor.
4. **Usar cabo** no que não se move. Cada TV ou computador de mesa retirado do ar devolve tempo aos demais.
5. **Instalar um segundo AP** no ateliê, ligado por **cabo**. Um repetidor que recebe e reenvia pelo mesmo rádio transmite cada quadro duas vezes e gasta o dobro do tempo de ar.

Ana passa um cabo até o ateliê e instala ali um segundo AP. O notebook volta a 250 Mbps.

---

## 5.6 Fora de casa: redes celulares

Na feira de artesanato, Ana usa o celular para mostrar a loja. A rede agora é outra, com uma filosofia diferente.

O território é dividido em **células**, cada uma atendida por uma estação rádio-base. O **SIM** (o chip) guarda a identidade do assinante e uma chave secreta, usada para provar essa identidade à operadora. Quando Ana caminha e se afasta de uma antena, a rede a transfere para a próxima, sem derrubar a conexão; é o **handover**. No 4G, até a voz viaja em pacotes IP. O 5G acrescenta novas faixas de frequência e atrasos menores.

A diferença essencial está em quem manda no ar:

| | Wi-Fi | Celular |
|---|---|---|
| Espectro | Livre; qualquer um usa | Licenciado; só a operadora usa |
| Quem decide a vez | Cada aparelho disputa | A estação agenda cada transmissão |
| Alcance | Dezenas de metros | De centenas de metros a quilômetros |

A agenda central aproveita melhor o espectro com muitos usuários, ao custo de uma infraestrutura cara. O Wi-Fi troca eficiência por simplicidade: qualquer pessoa monta uma rede sem pedir licença.

O **Bluetooth**, por sua vez, é para distâncias curtas e pouca energia. Um aparelho central coordena alguns periféricos, até sete ativos no modo clássico, e o conjunto salta de frequência centenas de vezes por segundo para fugir de interferências.

---

## 5.7 O que as camadas de cima percebem

Em princípio, a troca de cabo por rádio é invisível para o navegador. Na prática, algo vaza. O TCP, protocolo que garante a entrega (capítulo 10), interpreta perdas como sinal de rede **congestionada** e reage diminuindo o ritmo (capítulo 11). Mas no rádio um pacote pode se perder só porque alguém abriu a porta do micro-ondas. Desacelerar, nesse caso, não ajuda ninguém.

As retransmissões rápidas do próprio Wi-Fi escondem a maioria dessas perdas. O preço é a variação: um quadro passa na primeira tentativa, outro na quinta. É daí que vem boa parte do **jitter** que atrapalha as chamadas da Ana.

---

## Resumo

- O rádio é compartilhado, sujeito a perdas e audível por qualquer um próximo.
- Como não dá para detectar colisões, o Wi-Fi as evita com esperas sorteadas e confirma cada quadro.
- O tempo de ar é o recurso escasso. Um aparelho lento atrasa todos.
- Posição, canal, banda e cabos para o que é fixo resolvem a maioria dos problemas.
- Redes celulares agendam as transmissões; o Wi-Fi as disputa.

## Exercícios

1. Por que o Wi-Fi confirma cada quadro e a Ethernet não?
2. O vizinho usa o canal 3 em 2,4 GHz. Quais dos canais recomendados ele atrapalha? Para qual você iria?
3. Refaça a conta da seção 5.4 para um celular a 54 Mbps em vez de 6. Que fração do tempo ele ocupa? O que isso ensina sobre tirar um único aparelho antigo da rede?
4. Um cliente instalou um repetidor sem fio, e o sinal no quarto ficou excelente, mas a velocidade caiu pela metade. Explique.

<details><summary>Respostas</summary>

1. No ar as perdas são frequentes, e o emissor não consegue detectar a colisão enquanto transmite. No cabo, erros são raros e não há colisão com switches.
2. Os canais 1 e 6, pois o 3 se sobrepõe a ambos. O melhor é o 11, se estiver livre.
3. 12.000 ÷ 54.000.000 ≈ 0,22 ms. O celular ocupa 0,22 ÷ (0,22 + 0,04) ≈ 85% do tempo, e o notebook sobe para cerca de 46 Mbps. Melhorar ou retirar o aparelho mais lento beneficia toda a rede.
4. O sinal bom indica apenas a qualidade do trecho até o repetidor. Cada quadro é transmitido duas vezes no mesmo rádio, gastando o dobro do tempo de ar. Ligar o segundo ponto por cabo resolve.
</details>

## A seguir

Com cabo ou rádio, já sabemos alcançar o **vizinho**. Mas a loja está em outra cidade. Para atravessar redes que não se conhecem, é preciso um endereço que faça sentido no mundo inteiro: o IP.

**Fontes:** Kurose & Ross, cap. 7; Tanenbaum, §2.6 e §4.4–4.5. As informações sobre Wi-Fi 6E e 7 são posteriores aos livros; as faixas de sinal em dBm são regras práticas.

---

**Navegação:** ← [4. Camada física, enlace e Ethernet](04-camada-fisica-enlace-e-ethernet.md) · [Índice](00-indice.md) · [6. IP e endereçamento](06-ip-e-enderecamento.md) →
