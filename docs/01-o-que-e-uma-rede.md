# 1. O que é uma rede

**O que você vai aprender:** quais peças formam a Internet, o que é um protocolo e por que os dados viajam divididos em pacotes.
**Antes de começar:** nada. O livro parte do zero.

---

## 1.1 A história que vamos acompanhar

Ana faz peças de cerâmica e quer vendê-las pela Internet. Seu amigo Bob, que programa, está montando o site: `loja.exemplo`. Por enquanto, tudo o que existe é um notebook na mesa da sala, uma TV e a caixinha que o provedor instalou na parede. O site fica em um computador alugado, em outra cidade.

Ana digita o endereço, e a foto de um vaso aparece. Levou menos de um segundo. O que aconteceu nesse segundo?

Essa pergunta sustenta o livro inteiro. Vamos respondê-la aos poucos: primeiro o caminho dos dados, depois o que pode dar errado e, por fim, quem pode querer que dê errado. À medida que a loja crescer, a rede dela também crescerá, e os problemas ficarão mais interessantes.

Aqui está o ponto de partida:

```
[notebook da Ana] ~~Wi-Fi~~ [roteador doméstico] ==fibra== [provedor] == Internet == [servidor da loja]
[TV] ------------cabo------------^
```

---

## 1.2 As peças do caminho

Uma **rede de computadores** é um conjunto de aparelhos capazes de trocar dados. Os aparelhos das pontas, que produzem ou consomem esses dados, chamam-se **hosts** (ou *sistemas finais*). O notebook é um host. A TV também, assim como o servidor da loja, um celular ou uma câmera de segurança. O tamanho não importa; o que define um host é rodar programas que usam a rede.

Dois hosts quase nunca estão ligados diretamente. Entre o notebook e o servidor há uma sequência de **enlaces**, que são as ligações físicas: o rádio do Wi-Fi, a fibra que sai da casa, os cabos do provedor. Cada enlace tem uma **taxa de transmissão**, medida em bits por segundo. Um **bit** é a menor unidade de informação, um 0 ou um 1; 100 Mbps significa cem milhões deles por segundo.

Onde um enlace termina e outro começa, alguém precisa receber os dados e decidir para onde mandá-los. Esse é o papel dos **comutadores de pacotes**. Há dois tipos principais, e a diferença entre eles acompanhará você por muitos capítulos:

- O **switch** liga aparelhos **dentro** de uma mesma rede local, como os computadores de um escritório.
- O **roteador** liga redes **diferentes**. É ele que permite que a rede da casa da Ana converse com a do provedor, e a do provedor com o resto do mundo.

A caixinha na parede da Ana é chamada de "roteador", mas acumula funções: roteia entre a casa e o provedor, tem um pequeno switch para os cabos, cria a rede Wi-Fi e filtra conexões. Em uma empresa, cada função costuma ser um equipamento separado. Neste livro, cada uma ganhará seu próprio capítulo.

Por fim, alguém precisa ligar a casa ao resto. É o **provedor de acesso**, ou ISP (*Internet Service Provider*). O trecho entre a casa e o primeiro roteador do provedor se chama **rede de acesso**, e sua tecnologia determina boa parte da experiência:

| Tecnologia | Meio | O que muda na prática |
|---|---|---|
| Fibra até a casa (FTTH) | Vidro, com pulsos de luz | Taxa alta e pouca interferência |
| Cabo (HFC) | Fibra até o bairro, cabo coaxial até a casa | A capacidade é dividida entre vizinhos |
| DSL | Par de fios do telefone | A taxa cai com a distância até a central |
| 4G e 5G | Rádio | Mobilidade; a capacidade é dividida entre quem está na mesma célula |
| Satélite | Rádio | Alcança quase qualquer lugar; se o satélite for geoestacionário, a distância enorme gera atraso |

---

## 1.3 O que a rede oferece aos programas

Descrever as peças é uma forma de explicar a Internet. Outra é perguntar para que ela serve a quem escreve programas.

Quando Bob programou a loja, não precisou saber quantos roteadores existem entre o servidor e os clientes. Seu programa entrega os dados ao sistema operacional, diz qual é o destino e confia que a rede cuidará do resto. Desse ponto de vista, a Internet é uma **plataforma para aplicações distribuídas**: programas que rodam em máquinas diferentes e cooperam trocando mensagens.

> **Analogia dos correios.** Você escreve uma carta, põe o endereço e a deixa na caixa. Há caminhões e centros de triagem, mas você não precisa conhecê-los para usar o serviço.
>
> **Onde a analogia falha:** os correios assumem responsabilidade pela carta. A Internet, em sua camada básica, não: ela *tenta* entregar e, se perder, não avisa. Quem quiser garantia precisa construí-la, e veremos como no capítulo 10.

Nessa conversa entre programas, há dois papéis. O **cliente** toma a iniciativa e pede algo; o **servidor** fica à espera e responde. O navegador da Ana é o cliente, e o programa da loja, o servidor. Repare que são papéis de **programas**, não tipos de máquina. Se Ana hospedar um jogo no notebook e Bob entrar na partida, o notebook será o servidor. Em sistemas **P2P** (*peer-to-peer*, "entre pares"), como o BitTorrent, cada participante faz os dois papéis ao mesmo tempo.

---

## 1.4 Protocolos: como desconhecidos se entendem

O navegador da Ana foi feito por uma empresa, o roteador por outra, e o programa da loja por Bob. Nenhum deles combinou nada com os outros. Como conversam?

Porque todos seguem os mesmos **protocolos**. Pense em como você pergunta as horas a um desconhecido:

```
Você                         Desconhecido
  | ------- "Oi" ----------->  |
  | <------ "Oi" ------------  |
  | -- "Que horas são?" ---->  |
  | <------ "14h" -----------  |
```

Há um acordo implícito aqui. Primeiro se cumprimenta, e só depois se pergunta. Se a resposta ao "oi" for "não me incomode", você desiste. Se não houver resposta, talvez repita mais alto. Um protocolo de rede define exatamente essas coisas:

1. o **formato** das mensagens: quais campos existem e o que significam;
2. a **ordem** em que são trocadas;
3. as **ações** a tomar ao enviar, ao receber ou quando algo esperado não acontece.

A diferença é que pessoas improvisam e computadores não. Por isso cada situação, inclusive o silêncio, precisa estar prevista por escrito. Os protocolos da Internet são publicados pela **IETF** (*Internet Engineering Task Force*) em documentos chamados **RFC** (*Request for Comments*). Ethernet e Wi-Fi são padronizados pelo **IEEE**, uma associação de engenheiros. As tecnologias das páginas Web, pelo **W3C** e pelo **WHATWG**.

> **Guarde esta ideia para a segurança.** O que acontece se alguém enviar uma mensagem que o protocolo não previu, ou que o programador supôs que ninguém enviaria? Boa parte dos ataques que veremos começa com essa pergunta.

---

## 1.5 Por que pacotes?

A foto do vaso tem, digamos, 300 mil bytes (um **byte** são 8 bits). Existem duas formas de levá-la do servidor até a casa.

A primeira é a da telefonia antiga, a **comutação de circuitos**. Antes da conversa, a rede reserva um caminho inteiro, com capacidade exclusiva em cada enlace. A vantagem é a garantia: ninguém mais usa aquela fatia. A desvantagem é o desperdício, porque a reserva continua ocupada mesmo quando ninguém fala. E navegar na Web é quase todo silêncio: Ana carrega uma página em um segundo e passa um minuto lendo.

A segunda é a **comutação de pacotes**, que a Internet adotou. O servidor corta a foto em pedaços, os **pacotes**, e põe em cada um o endereço de destino. Nada é reservado. Cada roteador recebe um pacote por inteiro, lê o endereço, escolhe a próxima saída e o envia. Isso se chama **armazenar e encaminhar**. Os pacotes da Ana seguem misturados aos de milhares de outras pessoas, nos mesmos enlaces.

### Quanto se ganha com isso?

Suponha um enlace de 1 Mbps (1.000 kbps) dividido por usuários que precisam de 100 kbps quando estão ativos, mas só ficam ativos 10% do tempo.

- Com **circuitos**, cada um precisa da sua reserva: 1.000 ÷ 100 = **10 usuários**, e nenhum a mais.
- Com **pacotes**, admita 35 usuários. Em média, só 3,5 estarão ativos em um dado instante. O problema aparece apenas se 11 ou mais ficarem ativos juntos, e a chance disso é de cerca de **0,0004**, ou 4 em cada 10 mil instantes.

O mesmo enlace atende mais que o triplo de pessoas, e quase sempre todas são bem servidas. Esse ganho se chama **multiplexação estatística**: apostar que nem todos usarão a rede ao mesmo tempo. A conta supõe que cada pessoa age de forma independente. Em uma final de campeonato, em que todos ligam a transmissão no mesmo minuto, a aposta falha.

E o que acontece quando falha? Chegam mais pacotes do que o enlace consegue escoar. Os excedentes esperam em uma **fila** na memória do roteador e, se ela encher, são **descartados**. Esse é o preço da comutação de pacotes, e o próximo capítulo trata dele.

---

## 1.6 Uma rede de redes

O provedor da Ana não tem cabos até o servidor da loja, que está ligado a outro provedor. Nenhuma empresa é dona da Internet: ela é a **ligação voluntária** de dezenas de milhares de redes independentes. Daí o nome, *inter-net*, "entre redes".

Essa ligação segue uma lógica comercial. Provedores de acesso **pagam** a provedores maiores para alcançar o resto do mundo, serviço chamado de **trânsito**. No topo estão alguns poucos provedores conhecidos como **Tier 1**, que trocam tráfego entre si sem pagar. Mas pagar a um intermediário custa caro, então duas redes que trocam muito tráfego podem se ligar diretamente, em um acordo chamado **peering**. Muitas delas se encontram em **pontos de troca de tráfego** (IXP). No Brasil, o maior conjunto deles é o **IX.br**.

As grandes empresas de conteúdo levaram isso ao extremo. Google e Netflix, por exemplo, mantêm redes próprias e instalam servidores perto dos provedores ou dentro deles. Quando Ana assiste a um filme, é provável que ele venha de poucos quilômetros de distância. A foto do vaso, não: ela atravessa várias redes, cada uma com seus donos, suas regras e seus problemas.

---

## Resumo

- Hosts ficam nas pontas; enlaces os ligam; switches encaminham dentro de uma rede e roteadores, entre redes.
- Um protocolo define o formato, a ordem e as ações de uma conversa, inclusive diante do silêncio.
- A comutação de pacotes aproveita os momentos ociosos de cada um. Em troca, admite filas e perdas.
- A Internet é formada por redes independentes, unidas por acordos técnicos e comerciais.

## Exercícios

1. Ana hospeda um jogo no notebook, e Bob entra na partida a partir da casa dele. Quem é o cliente e quem é o servidor? Por que a resposta não depende do tipo de computador?
2. No exemplo do enlace de 1 Mbps, por que a rede não pode aceitar 35 usuários se usar circuitos? O que teria de mudar no comportamento deles para que os pacotes também deixassem de funcionar bem?
3. Escreva um miniprotocolo para pedir uma pizza por telefone: formato, ordem e o que fazer se ninguém atender.
4. Cite uma situação em que reservar um circuito seria melhor que usar pacotes.

<details><summary>Respostas</summary>

1. O programa de Bob é o cliente, porque iniciou a conexão; o jogo no notebook da Ana é o servidor, porque esperava por ela. São papéis na conversa, e qualquer máquina pode assumir qualquer um.
2. Com circuitos, a capacidade fica reservada mesmo sem uso, e 10 reservas esgotam o enlace. Com pacotes, o ganho depende de as pessoas ficarem ociosas em momentos diferentes. Se todas passassem a transmitir o tempo todo, os 35 usuários pediriam 3,5 Mbps de um enlace de 1 Mbps.
3. Resposta livre. O importante é prever os casos de falha: ninguém atende, sabor em falta, endereço não atendido.
4. Quando a taxa precisa ser constante e garantida, como no controle remoto de um equipamento médico.
</details>

## A seguir

Os pacotes de todos dividem os mesmos enlaces e às vezes esperam em filas. Na noite de sexta-feira, Ana percebe o efeito: o site da loja, que abria na hora, demora. O capítulo 2 mostra como medir essa demora e descobrir em que ponto do caminho ela nasce.

**Fontes:** Kurose & Ross, §1.1–1.3 (inclui o exemplo dos 35 usuários); Tanenbaum, §1.1–1.4 e §1.7.

---

**Navegação:** [Índice](00-indice.md) · [2. Desempenho: atraso, perda e vazão](02-desempenho-da-rede.md) →
