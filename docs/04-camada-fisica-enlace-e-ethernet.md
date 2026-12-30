# 4. Camada física, enlace e Ethernet

**O que você vai aprender:** como bits viram sinais, como um quadro chega ao aparelho certo dentro da rede local e por que essa entrega depende de confiança.
**Antes de começar:** as camadas e a diferença entre endereço de enlace (MAC) e endereço IP ([capítulo 3](03-camadas-e-encapsulamento.md)).

---

## 4.1 Um cabo, três aparelhos

Ana liga por cabo, na caixinha do provedor, o notebook, a TV e uma impressora. Quando o notebook manda uma foto à impressora, ela sai na impressora, e não na TV. Parece óbvio, mas pense: os três estão ligados à mesma caixa. Quem decidiu? E o que exatamente passou pelo fio?

Este capítulo responde às duas perguntas, começando pela segunda.

---

## 4.2 Do bit ao sinal

Um fio não transporta "zeros e uns". Ele transporta variações de tensão elétrica. A **camada física** define qual variação representa cada bit e a que ritmo elas se sucedem. O meio escolhido impõe limites:

- **Par trançado**, o cabo de rede comum: fios de cobre torcidos aos pares. A torção não é estética. Uma interferência atinge os dois fios quase igualmente, e o receptor, que olha a **diferença** entre eles, consegue ignorá-la. O alcance usual em redes locais é de 100 m.
- **Fibra óptica**: pulsos de luz em um fio de vidro. Alcança grandes distâncias a taxas altas e não sofre interferência elétrica.
- **Coaxial**: cobre com blindagem, comum em TV a cabo.
- **Rádio**: sem fio nenhum. O sinal enfraquece com a distância e com as paredes. Merece um capítulo próprio, o próximo.

### Existe um limite?

Sim, e ele não depende da habilidade do fabricante. Claude Shannon mostrou, em 1948, que a taxa máxima de um canal com ruído é:

```
taxa máxima = B × log2(1 + S/N)
```

`B` é a **banda do canal**, a largura da faixa de frequências usada, em hertz. `S/N` é a **relação sinal-ruído**: quantas vezes o sinal é mais forte que o ruído de fundo.

Um exemplo dá sentido à fórmula. Um canal de Wi-Fi com 20 MHz e sinal mil vezes mais forte que o ruído comporta, no máximo, 20 × log2(1.001) ≈ 20 × 9,97 ≈ **199 Mbps** por fluxo de dados. Se Ana for para o quarto dos fundos e o sinal cair para dez vezes o ruído, o teto passa a 20 × log2(11) ≈ **69 Mbps**. O roteador é o mesmo; o ambiente mudou.

A fórmula mostra os dois caminhos para ir mais rápido: usar uma **faixa mais larga** ou obter um **sinal mais limpo**. O primeiro é direto, pois dobrar a faixa dobra o teto se a relação sinal-ruído for mantida. O segundo rende cada vez menos, por causa do logaritmo.

### Dividindo o mesmo meio

Quando várias conversas precisam compartilhar um meio, usa-se **multiplexação**. Estações de rádio dividem o ar por **frequência** (FDM). Outra opção é dividir por **tempo** (TDM), com turnos. Em uma fibra, várias **cores de luz** viajam juntas sem se misturar (WDM), o que multiplica a capacidade sem trocar o vidro. Há ainda a divisão por **códigos** (CDM): todos transmitem ao mesmo tempo, e cada receptor separa o seu sinal por meio de um padrão matemático.

---

## 4.3 Do sinal ao quadro

O sinal entrega uma sequência contínua de bits. A **camada de enlace** lhe dá estrutura. Ela é executada principalmente na **placa de rede** (NIC, *Network Interface Card*) e tem quatro tarefas: marcar onde cada **quadro** começa e termina, endereçá-lo ao vizinho certo, detectar erros e, se o meio for disputado, decidir quem transmite.

Na **Ethernet**, a tecnologia dominante em redes locais com fio, o quadro é assim:

```
| Preâmbulo | MAC destino | MAC origem | Tipo |  Dados   | CRC |
|     8     |      6      |     6      |  2   | 46–1500  |  4  |   bytes
```

- O **preâmbulo** é um padrão fixo que avisa "vem aí um quadro" e permite ao receptor acertar o ritmo.
- Os **endereços MAC** (*Media Access Control*) identificam placas de rede. Têm 48 bits, escritos em hexadecimal: `00:1A:2B:3C:4D:5E`.
- O **tipo** diz o que há dentro, para que o receptor saiba a quem entregar: `0x0800` é IPv4, `0x86DD` é IPv6 e `0x0806` é ARP, que veremos em 4.6.
- Os **dados** têm um máximo, o **MTU** (*Maximum Transmission Unit*): 1.500 bytes na Ethernet comum. É daí que vem o tamanho típico dos pacotes.
- O **CRC** permite descobrir se algum bit mudou no caminho.

O MAC vem gravado de fábrica, mas o sistema operacional **pode anunciar outro**. Ele serve para entregar, não para provar identidade.

### Como se detecta um erro

A forma mais simples é a **paridade**: acrescentar um bit que torne par a quantidade de uns. Os bits `1011` têm três uns, então se envia `10111`. Se um bit virar, a contagem fica ímpar e o erro aparece. Se **dois** virarem, ela volta a ser par e o erro passa despercebido.

Como os erros reais costumam vir em rajadas, a Ethernet e o Wi-Fi usam o **CRC** (*Cyclic Redundancy Check*). O emissor trata os bits como um polinômio, divide-o por outro combinado de antemão e envia o resto da divisão. O receptor refaz a conta. É um cálculo barato em hardware e muito bom para erros em sequência.

Se a conta não bate, a placa **descarta o quadro em silêncio**. A Ethernet não pede reenvio, porque erros em cabo são raros e as camadas de cima sabem recuperar perdas.

> **Acidente não é ataque.** O CRC detecta ruído, não má-fé. O cálculo é público: quem altera o quadro de propósito recalcula o CRC, e o receptor aceita. Contra um adversário é preciso uma verificação que dependa de um **segredo**, tema do capítulo 19.

---

## 4.4 Quem fala agora?

Nas primeiras redes Ethernet, todos os computadores dividiam **o mesmo cabo**. Se dois transmitissem juntos, os sinais se somavam e ninguém entendia nada: uma **colisão**. Três famílias de soluções surgiram para isso.

A primeira é **dividir** o canal em fatias fixas, por tempo ou frequência. É justa, mas desperdiça: se só um aparelho quer falar, continua limitado à sua fatia. A segunda é **revezar**, com um coordenador que chama cada um ou uma ficha que circula. Funciona bem com muitos ativos, mas depende do coordenador ou da ficha. A terceira é o **acesso aleatório**: fale quando quiser e lide com as colisões.

A evolução dessa última mostra como um pouco de educação melhora uma conversa:

1. **ALOHA** (anos 1970): transmite assim que há dados. No melhor caso, aproveita 18% do canal.
2. **Slotted ALOHA**: todos começam apenas no início de intervalos marcados. Colisões parciais desaparecem, e o máximo sobe para 37%.
3. **CSMA** (*Carrier Sense Multiple Access*): **escuta antes de falar**. Ainda há colisões, porque o sinal leva um tempo para chegar aos outros; dois podem achar o canal livre no mesmo instante.
4. **CSMA/CD**, da Ethernet clássica: escuta **também enquanto fala**. Ao detectar uma colisão, para imediatamente em vez de terminar um quadro já perdido.

Depois da colisão, vem o detalhe mais engenhoso, o **recuo exponencial**. Se os dois tentassem de novo ao mesmo tempo, colidiriam para sempre. Então cada um sorteia uma espera. Após a primeira colisão, entre 0 e 1 unidades de tempo; após a segunda, entre 0 e 3; após a terceira, entre 0 e 7. Quanto mais colisões, maior a disputa, e maior o intervalo do sorteio. Os aparelhos se adaptam à multidão sem que ninguém informe o tamanho dela. Você reencontrará essa ideia no Wi-Fi e até em servidores Web.

---

## 4.5 O switch: por que a foto não sai na TV

Hoje os aparelhos não dividem o cabo. Cada um tem o seu, ligado a um **switch**. O antecessor dele, o **hub**, repetia tudo o que recebia por todas as portas, e a foto chegaria também à TV, que a ignoraria. O switch envia só pela porta certa. Mas ninguém configurou nele quem está onde. Como ele sabe?

Ele **aprende observando**. Acompanhe, com a tabela inicialmente vazia:

1. O notebook (porta 1) envia um quadro à impressora. O switch lê o MAC de **origem** e anota: "notebook, porta 1".
2. Procura o MAC de destino, a impressora. Não conhece. Então envia por **todas** as portas, menos a de chegada. Isso se chama **inundação** (*flooding*).
3. A TV recebe, vê que o MAC não é o dela e descarta. A impressora recebe e responde.
4. A resposta tem como origem a impressora, porta 4. O switch anota.
5. Daí em diante, a conversa entre os dois passa só pelas portas 1 e 4.

| MAC | Porta |
|---|---|
| notebook | 1 |
| impressora | 4 |

Anotações sem uso expiram em alguns minutos, para o caso de alguém trocar os cabos de lugar. Como cada porta é um trecho separado, e os dois lados podem falar ao mesmo tempo (*full-duplex*), as colisões deixaram de existir. O CSMA/CD virou história nas redes com fio, mas não no rádio.

A conveniência tem um preço: **o switch acredita no endereço de origem que lê**. Se um aparelho mentir, a tabela mentirá. O capítulo 20 explora essa fraqueza e suas defesas.

### Laços

Em um escritório, é comum ligar dois switches por dois cabos, para que um substitua o outro. Isso cria um laço, e aí mora um perigo. Um quadro destinado a todos entra no laço, é repetido por um switch, volta pelo outro cabo, é repetido de novo, e assim por diante. Diferente do IP, o quadro Ethernet não tem um contador que o faça "morrer". Em segundos, a rede trava.

O **STP** (*Spanning Tree Protocol*) resolve: os switches conversam, desativam enlaces até restar uma árvore sem laços e os reativam se outro falhar.

---

## 4.6 ARP: do IP ao MAC

Falta uma peça. O notebook quer enviar um pacote ao roteador e conhece seu IP, `192.168.0.1`. Mas o quadro exige um **MAC**. Como descobri-lo?

Perguntando a todos. O **ARP** (*Address Resolution Protocol*) funciona assim:

```
notebook → todos:     "Quem tem 192.168.0.1? Responda a 192.168.0.10"
roteador → notebook:  "192.168.0.1 está no MAC AA:BB:CC:00:00:01"
```

A pergunta vai ao endereço `FF:FF:FF:FF:FF:FF`, o **broadcast**, que todos na rede local recebem. Só o dono do IP responde, diretamente ao notebook. O resultado fica guardado na **tabela ARP** por alguns minutos, para não perguntar a cada pacote. No Linux, `ip neigh` a mostra.

E se o destino estiver **fora** da rede local, como o servidor da loja? Perguntar por ele não adiantaria, pois o broadcast não sai da casa. O notebook então pede o MAC do **roteador** e lhe entrega o quadro. Dentro dele, o pacote IP continua endereçado ao servidor. É a distinção do capítulo 3 em ação: MAC para o próximo salto, IP para o destino.

O ARP **não verifica** quem responde. Qualquer aparelho da rede local pode dizer "sou eu". Guarde essa fraqueza; ela volta no capítulo 7, em mais detalhe, e no 20, como ataque.

---

## 4.7 VLAN: várias redes em um switch

Meses depois, Ana e Bob alugam uma sala. Há um só switch, mas três públicos: os computadores do trabalho, o Wi-Fi de visitas e as câmeras. Todos no mesmo switch recebem os mesmos broadcasts e se alcançam diretamente. Uma câmera barata e desatualizada estaria a um passo do computador com os dados dos clientes.

Comprar três switches resolveria. Uma **VLAN** (*rede local virtual*) resolve sem comprar nada: o switch é dividido em redes lógicas, e quadros de uma não passam para outra.

- VLAN 10: trabalho
- VLAN 20: visitas
- VLAN 30: câmeras

Quando o tráfego de várias VLANs precisa passar por um mesmo cabo, entre dois switches, cada quadro recebe uma **etiqueta** com o número da sua, conforme o padrão **802.1Q**. Do outro lado, a etiqueta diz a que rede o quadro pertence.

Para ir de uma VLAN a outra, é preciso um **roteador**. E ali se podem impor regras: "o trabalho acessa as câmeras; as câmeras não acessam nada". Dividir para limitar o alcance de um problema se chama **segmentação**, uma das ideias mais úteis da defesa de redes (capítulo 22).

---

## Resumo

- A taxa de um canal depende da faixa de frequências e da qualidade do sinal.
- A camada de enlace forma quadros, entrega ao **vizinho** e descarta os corrompidos.
- O recuo exponencial adapta a espera ao tamanho da disputa.
- O switch aprende pela origem dos quadros e inunda quando não conhece o destino.
- O ARP descobre o MAC a partir do IP, sem conferir a resposta.
- VLANs separam redes no mesmo equipamento.

## Exercícios

1. Um colega propõe usar o CRC para garantir que ninguém alterou os pedidos da loja. Explique por que não funciona.
2. O switch acabou de ligar. O notebook (porta 1) envia um quadro à TV (porta 3), e ela responde. Diga por quais portas sai cada quadro e como fica a tabela.
3. Ana acessa `loja.exemplo`, em outra cidade. Qual é o MAC de destino do primeiro quadro que leva o pedido? E o IP de destino?
4. Por que o recuo exponencial dobra o intervalo do sorteio, em vez de usar sempre o mesmo?

<details><summary>Respostas</summary>

1. O CRC é uma conta pública, sem segredo. Quem altera os dados recalcula o código, e o receptor não percebe.
2. O primeiro quadro sai por todas as portas, menos a 1, e o switch anota notebook → 1. A resposta sai apenas pela porta 1, pois o notebook já é conhecido, e o switch anota TV → 3.
3. O MAC do roteador doméstico, que é o próximo salto. O IP é o do servidor da loja.
4. Um intervalo fixo curto geraria colisões repetidas quando há muitos aparelhos; um fixo longo faria esperar à toa quando há poucos. Dobrar ajusta a espera à disputa percebida.
</details>

## A seguir

No cabo, cada aparelho tem seu trecho particular. No Wi-Fi, todos voltam a dividir o mesmo meio, e com paredes no caminho. Ana sentirá a diferença quando levar o notebook para o ateliê, nos fundos da casa.

**Fontes:** Tanenbaum, cap. 2, §3.2, §4.1–4.3 e §4.7; Kurose & Ross, §1.2.2 e §6.1–6.4.

---

**Navegação:** ← [3. Camadas e encapsulamento](03-camadas-e-encapsulamento.md) · [Índice](00-indice.md) · [5. Wi-Fi e redes móveis](05-wifi-e-redes-moveis.md) →
