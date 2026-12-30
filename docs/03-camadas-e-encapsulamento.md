# 3. Camadas e encapsulamento

**O que você vai aprender:** como a rede divide um problema enorme em partes, o que há dentro de um pacote e quem lê cada pedaço.
**Antes de começar:** saber o que são hosts, switches, roteadores e pacotes ([capítulo 1](01-o-que-e-uma-rede.md)) e que um pacote atravessa vários enlaces ([capítulo 2](02-desempenho-da-rede.md)).

---

## 3.1 Ana troca o cabo pelo Wi-Fi

Ana desconecta o cabo do notebook e passa a usar o Wi-Fi. Os bits, que eram variações elétricas em um fio, agora são ondas de rádio. Muda quase tudo na parte física. E o navegador? Continua funcionando, sem atualização e sem perceber.

Isso não é sorte, é projeto. Entre o clique e a foto do vaso há problemas de natureza muito diferente: transformar bits em sinais, achar o aparelho vizinho, atravessar o mundo, recuperar o que se perdeu, entender que os bytes formam uma imagem. Se um único programa cuidasse de tudo, cada mudança quebraria o resto.

A solução foi dividir o trabalho em **camadas**. Cada uma resolve um tipo de problema, usa os serviços da camada de baixo e oferece um serviço à de cima. Desde que o serviço oferecido continue o mesmo, o interior de uma camada pode mudar à vontade. O Wi-Fi e o cabo prestam o mesmo serviço ("entrego estes dados ao aparelho vizinho"), então quem está acima não nota a troca.

---

## 3.2 As cinco camadas da Internet

O modelo usado na prática, conhecido como **TCP/IP** pelos seus dois protocolos mais famosos, pode ser descrito em cinco camadas. Leia a tabela de cima para baixo, como quem acompanha o pedido da Ana saindo do navegador:

| Camada | Pergunta que responde | Exemplos | Nome da unidade de dados |
|---|---|---|---|
| **5. Aplicação** | O que quero dizer? | HTTP (Web), DNS (nomes), SMTP (e-mail) | mensagem |
| **4. Transporte** | Para qual programa? Com garantia de entrega? | TCP, UDP | segmento |
| **3. Rede** | Para qual máquina, em qualquer lugar do mundo? | IP | datagrama, ou pacote |
| **2. Enlace** | Como chego ao **próximo** aparelho? | Ethernet, Wi-Fi | quadro |
| **1. Física** | Como um bit vira sinal? | Cobre, fibra, rádio | bit |

Não se preocupe em decorar as siglas; cada uma terá seu capítulo. O importante é a **divisão de responsabilidades**. A camada de rede sabe chegar à máquina certa, mas não garante que o pacote chegue. A de transporte sabe reenviar o que se perdeu, mas não conhece o caminho. Uma completa a outra.

Vale distinguir três palavras que parecem sinônimas:

- **Serviço** é *o que* a camada faz para a de cima: "entrego dados em ordem".
- **Interface** é *como* se pede esse serviço dentro da mesma máquina.
- **Protocolo** é *como* a camada conversa com a camada **igual** na outra máquina. O TCP do notebook fala com o TCP do servidor, embora os bits desçam e subam por todas as outras camadas no caminho.

### E o modelo OSI?

Você vai ouvir falar de sete camadas. É o modelo **OSI** (*Open Systems Interconnection*), uma referência teórica que separa, entre transporte e aplicação, duas camadas adicionais: **sessão** e **apresentação**. Na Internet, essas tarefas ficam com a própria aplicação. O modelo sobreviveu no vocabulário: um "switch de camada 2" trabalha com quadros, e um "firewall de camada 7" examina o conteúdo da aplicação. A camada 7 do OSI corresponde à nossa camada 5.

---

## 3.3 Encapsulamento: o pacote por dentro

Ana pede a página. Acompanhe a descida pelas camadas do notebook:

1. O navegador escreve uma mensagem: `GET /vaso.html`, "me dê esta página".
2. A camada de transporte acrescenta um **cabeçalho**, um bloco de informações no início, que identifica os programas envolvidos.
3. A camada de rede acrescenta outro, com o endereço IP de origem e o de destino.
4. A camada de enlace acrescenta um terceiro, com o endereço do próximo aparelho, e um código de verificação no fim (CRC).
5. A camada física transforma tudo em sinal.

```
Aplicação                          [ GET /vaso.html ]
Transporte                  [ TCP | GET /vaso.html ]
Rede                   [ IP | TCP | GET /vaso.html ]
Enlace      [ Ethernet | IP | TCP | GET /vaso.html | CRC ]
```

Isso é o **encapsulamento**. Para cada camada, tudo o que veio de cima é **carga útil** (*payload*): ela transporta sem precisar entender. No servidor ocorre o inverso. Cada camada lê e remove o seu cabeçalho e entrega o restante à de cima, até que o programa de Bob receba exatamente `GET /vaso.html`.

> **Analogia.** Uma carta vai em um envelope, dentro de um malote, dentro de um caminhão. Cada etapa lê só a própria etiqueta.
>
> **Onde a analogia falha:** o caminhão leva o mesmo malote até o fim. Na rede, a embalagem externa é **trocada** a cada trecho, como veremos agora.

---

## 3.4 Quem lê o quê

Os equipamentos do caminho não abrem o pacote inteiro. Cada um lê só até a camada de que precisa.

- O **switch** lê o cabeçalho de enlace, camada 2. Basta para entregar dentro da rede local.
- O **roteador** lê até a camada 3. Ele retira o quadro que chegou, consulta o endereço IP de destino, escolhe a saída e cria um **quadro novo** para o próximo enlace.
- O **host** de destino lê todas as camadas.

A troca de quadro no roteador tem uma consequência que explica muita coisa adiante. Existem dois endereços em jogo:

```
              trecho 1                trecho 2                 trecho 3
notebook ----------------> roteador ----------------> roteador ----------> servidor
quadro:   notebook→rot. A            rot. A→rot. B              rot. B→servidor
IP:       notebook→servidor          notebook→servidor          notebook→servidor
```

O endereço de **enlace**, chamado de MAC, diz quem recebe **neste trecho** e muda a cada salto. O endereço **IP** diz quem é o destino **final** e se mantém de ponta a ponta. (Há uma exceção, o NAT, que o capítulo 7 explica.) Por que dois? Porque respondem a perguntas diferentes: "a quem entrego agora?" e "aonde isto precisa chegar?".

### Camadas fora da ordem habitual

Como a carga útil é opaca, nada impede de pôr um pacote inteiro dentro de outro. Uma **VPN** (*rede privada virtual*, capítulo 21) faz isso para proteger o tráfego. Programas maliciosos também fazem: escondem ordens dentro de pedidos HTTP com aparência comum (capítulo 16). Quem analisa só o envelope não vê a carta.

---

## 3.5 Quanto custa a embalagem

Cabeçalhos ocupam espaço. Em uma Ethernet comum, cada quadro leva até 1.500 bytes de carga. Desses, 20 são do cabeçalho IP e 20 do TCP, em seus tamanhos mínimos. Sobram **1.460 bytes** para os dados, um aproveitamento de 97% do datagrama.

Agora imagine um programa que envia uma letra por vez. Cada letra viaja com os mesmos 40 bytes de cabeçalho: 41 bytes para levar 1, menos de 3% de aproveitamento. A lição é prática: muitas mensagens minúsculas desperdiçam a rede, e por isso programas costumam agrupar dados antes de enviar.

---

## 3.6 Inteligência nas pontas

Por que os roteadores não garantem a entrega, já que estão no caminho? Porque os projetistas da Internet preferiram manter o núcleo simples. Ele faz o **melhor esforço**: tenta entregar e não promete nada. Confiabilidade, ordem e sigilo ficam a cargo dos hosts. Essa ideia se chama **princípio fim a fim**.

Há um bom argumento a favor. Mesmo que cada roteador garantisse sua parte, um erro ainda poderia ocorrer dentro de um deles, e as pontas teriam de conferir de qualquer forma. Se a verificação final é indispensável, repeti-la no meio encarece tudo sem dispensá-la.

O ganho foi enorme: Bob pôs a loja no ar sem pedir permissão a nenhum provedor nem mudar um único roteador. O custo também: os protocolos originais supunham que todos os participantes eram confiáveis. Nenhum campo do pacote prova quem o enviou, e nada impede que alguém no caminho o leia. Os capítulos 18 a 24 tratam dessa herança.

---

## Resumo

- Camadas separam problemas. Uma pode mudar sem afetar as outras, desde que mantenha o serviço prestado.
- Encapsular é acrescentar um cabeçalho por camada; no destino, eles são removidos na ordem inversa.
- O switch lê o quadro, e o roteador lê o IP e troca o quadro. MAC vale por trecho; IP vale de ponta a ponta.
- O núcleo da Internet é simples, e as pontas cuidam de garantias e segurança.

## Exercícios

1. Em qual camada está cada item: o código CRC, a identificação do programa de destino, o endereço IP, o texto `GET /vaso.html`?
2. Um pacote passa por 3 roteadores entre o notebook e o servidor. Quantos quadros diferentes o transportam? Quantos pares de endereços IP, se não houver NAT?
3. Bob quer que o switch do escritório bloqueie apenas o site `jogos.exemplo`. Por que um switch de camada 2 não consegue fazer isso?
4. Um programa envia leituras de temperatura de 4 bytes, uma por segundo, cada uma em um pacote com 40 bytes de cabeçalho. Qual é o aproveitamento? O que muda se ele juntar 60 leituras, e qual é o preço?

<details><summary>Respostas</summary>

1. Enlace; transporte; rede; aplicação.
2. Quatro quadros, um por enlace. Um único par de IPs.
3. Ele lê somente o cabeçalho do quadro. O nome do site está na camada de aplicação, que para ele é apenas carga.
4. 4 ÷ 44 ≈ 9%. Com 60 leituras, 240 ÷ 280 ≈ 86%. O preço é o atraso: a primeira leitura espera quase um minuto para sair.
</details>

## A seguir

Temos o mapa. Nos próximos capítulos, vamos subir a pilha, camada por camada, na mesma ordem em que um bit chega à casa da Ana. O capítulo 4 começa embaixo: como um bit vira sinal e como um quadro encontra o aparelho certo dentro da casa.

**Fontes:** Kurose & Ross, §1.5; Tanenbaum, §1.5–1.6; Forshaw, cap. 1.

---

**Navegação:** ← [2. Desempenho: atraso, perda e vazão](02-desempenho-da-rede.md) · [Índice](00-indice.md) · [4. Camada física, enlace e Ethernet](04-camada-fisica-enlace-e-ethernet.md) →
