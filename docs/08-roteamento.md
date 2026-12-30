# 8. Roteamento

**O que você vai aprender:** como milhares de roteadores descobrem caminhos sozinhos, por que o melhor caminho nem sempre é o mais curto e como um erro em um país pode tirar um site do ar no mundo todo.
**Antes de começar:** tabela de encaminhamento e regra do prefixo mais longo ([capítulo 6](06-ip-e-enderecamento.md)); a Internet como redes ligadas por acordos comerciais ([capítulo 1](01-o-que-e-uma-rede.md)).

---

## 8.1 Uma escavadeira corta um cabo

Às 15h, em algum ponto entre a casa da Ana e a loja, uma escavadeira rompe uma fibra. Ana está com o site aberto. A página seguinte demora alguns segundos a mais, e depois tudo volta ao normal. Ninguém ligou para ninguém. Os roteadores perceberam a falha, procuraram outro caminho e reescreveram suas tabelas.

No capítulo 6, a tabela de encaminhamento já estava pronta. Aqui vemos quem a escreve: os **protocolos de roteamento**.

Para raciocinar sobre caminhos, desenhamos a rede como um **grafo**: os roteadores são pontos e os enlaces são linhas. Cada linha tem um **custo**, um número escolhido pelo administrador, que pode refletir atraso, preço ou pouca capacidade. O objetivo é achar o caminho de menor custo **total**.

```
      2
  A ----- B
  |       |
 5|       |1
  |       |
  C ----- D
      1
```

De A até C há um enlace direto, de custo 5. Dando a volta por B e D, o custo é 2 + 1 + 1 = **4**. O caminho com mais saltos é o melhor. Isso é fácil de ver no papel, onde enxergamos tudo. O roteador A enxerga apenas os seus cabos. Como ele descobre?

Há duas respostas clássicas: dar a todos o mapa inteiro ou confiar no que dizem os vizinhos.

---

## 8.2 Estado de enlace: todos com o mesmo mapa

Na primeira abordagem, cada roteador conta a **todos** o pouco que sabe com certeza: quem são seus vizinhos e quanto custa chegar a eles. A mensagem de B, por exemplo, diz "ligo-me a A com custo 2 e a D com custo 1". Ela é repassada de vizinho em vizinho até chegar à rede inteira, processo chamado de **inundação**. Números de sequência evitam que a mesma mensagem circule para sempre ou que uma velha substitua uma nova.

Reunindo todas as mensagens, cada roteador monta **o mesmo mapa**. Então calcula sozinho, a partir de si, o menor caminho até cada destino, com o **algoritmo de Dijkstra**. A ideia é expandir a partir da origem, confirmando sempre o ponto mais próximo que ainda falta. Veja A em ação:

| Passo | Confirmados | Até B | Até D | Até C |
|---|---|---|---|---|
| 0 | A | **2** | ∞ | 5 |
| 1 | A, B | 2 | **3**, via B | 5 |
| 2 | A, B, D | 2 | 3 | **4**, via D |

- **Passo 0:** A conhece só os vizinhos. O mais próximo é B, a 2. Pode confirmá-lo: qualquer outro caminho até B começaria por C, que já custa 5.
- **Passo 1:** partindo de B, chega-se a D por 2 + 1 = 3. É o mais próximo dos que restam, e fica confirmado.
- **Passo 2:** partindo de D, chega-se a C por 3 + 1 = 4, melhor que os 5 conhecidos. A corrige sua anotação.

Na tabela de encaminhamento, A não guarda o caminho todo. Guarda só o **próximo salto**: "para C, entregue a B". Isso basta, porque B fez a mesma conta com o mesmo mapa e sabe o que fazer. Se os mapas divergirem por alguns instantes, logo após uma falha, dois roteadores podem apontar um para o outro. É o laço temporário contra o qual existe o TTL.

---

## 8.3 Vetor de distância: perguntar aos vizinhos

A segunda abordagem dispensa o mapa. Cada roteador mantém uma lista de distâncias e a mostra **apenas aos vizinhos**. Ao receber a lista de um deles, aplica uma regra simples, conhecida como **Bellman-Ford**:

> Minha distância até X é a menor soma entre o custo até um vizinho e a distância **dele** até X.

É como pedir informação na estrada: você não tem mapa, mas a placa diz "por aqui faltam 30 km". Escolhe a placa com o menor total e segue. A analogia tem um limite revelador: placas de estrada são fixas e feitas por quem mediu a distância. Aqui, cada placa foi escrita com base em **outras placas**. Se uma estiver velha, o erro se propaga.

É exatamente o que acontece quando algo quebra. Considere três nós em linha, com custo 1 em cada enlace:

```
A ----- B ----- X
```

B está a 1 de X; A está a 2, passando por B. Agora o enlace entre B e X se rompe:

1. B perde seu caminho, mas ouve A dizer "estou a 2 de X". B não sabe que esse caminho passa **por ele mesmo**. Anota 3, via A.
2. A ouve que B agora está a 3 e corrige para 4.
3. B corrige para 5. A, para 6. E assim por diante.

É a **contagem ao infinito**. Enquanto ela dura, os pacotes para X ficam quicando entre A e B. O protocolo RIP, que usa essa técnica, limita o estrago definindo que 16 significa "inalcançável". Outra medida é o ***poisoned reverse***: se A usa B para chegar a X, A diz a B que sua distância até X é infinita. Isso resolve o caso de dois nós, mas não laços com três ou mais.

A lição vale para além do roteamento: a boa notícia corre, porque um caminho melhor é adotado na hora; a má notícia se arrasta, porque sempre há alguém repetindo informação antiga.

| | Estado de enlace | Vetor de distância |
|---|---|---|
| O que cada um conhece | O mapa completo | As distâncias ditas pelos vizinhos |
| Quem recebe as mensagens | Todos | Só os vizinhos |
| Reação a falhas | Rápida | Pode ser lenta |
| Se um roteador mente ou erra | Atinge sobretudo os enlaces que ele descreve | O erro é repassado adiante |
| Exemplo | OSPF | RIP |

---

## 8.4 Dentro de casa e entre vizinhos

Nenhuma das duas técnicas serve, sozinha, para a Internet inteira. O primeiro obstáculo é o tamanho: ninguém consegue manter e recalcular o mapa de todos os roteadores do mundo. O segundo é a autonomia: um provedor não quer revelar sua rede nem deixar um concorrente decidir seus custos.

A solução foi dividir em **sistemas autônomos** (AS), cada um formado pelas redes sob uma mesma administração e identificado por um número, o **ASN**. Provedores, universidades e grandes empresas têm o seu. O roteamento passa a ter dois níveis, com objetivos diferentes:

- **Dentro** de um AS, há um só dono. Busca-se o caminho mais **eficiente**. O protocolo mais comum é o **OSPF** (*Open Shortest Path First*), que usa estado de enlace e Dijkstra. Em redes grandes, ele agrupa os roteadores em **áreas**, para que uma falha em um prédio não obrigue todos os outros a recalcular. Também permite autenticar as mensagens, de modo que um aparelho intruso não possa inventar enlaces.
- **Entre** sistemas autônomos, há interesses diversos. Busca-se o caminho mais **conveniente**. O protocolo é um só no mundo inteiro: o **BGP**.

Quando a escavadeira cortou a fibra dentro de um provedor, foi provavelmente o OSPF que a contornou, e o resto da Internet nem soube.

---

## 8.5 BGP: a cola da Internet

No **BGP** (*Border Gateway Protocol*), cada AS diz aos vizinhos quais prefixos alcança e **por qual caminho**:

```
Prefixo: 192.0.2.0/24
AS-PATH: 64500 64496 64511
```

Lê-se: "entregue a mim os pacotes para 192.0.2.0/24; eu os passo ao 64500, depois ao 64496, e chegam ao 64511, dono da rede". Cada AS acrescenta seu número antes de repassar. O **AS-PATH** (caminho de ASs) resolve com elegância o problema da contagem ao infinito: se um AS vê o **próprio** número na lista, sabe que o anúncio deu uma volta e o descarta.

### Escolhendo entre dois anúncios

Um AS costuma receber vários anúncios para o mesmo prefixo. De forma simplificada, decide nesta ordem:

1. **Preferência local**, um valor definido pelo administrador. É a política da empresa, e vem antes de tudo.
2. **AS-PATH mais curto.**
3. **Saída mais próxima**, a chamada *batata quente*: entre opções equivalentes, livre-se do pacote pelo ponto de saída mais barato para você.
4. Critérios de desempate.

Por que a política vem primeiro? Por causa do dinheiro. Um provedor prefere mandar tráfego por um cliente, que lhe paga, a um parceiro de *peering*, que é gratuito, e só em último caso usa o trânsito, que ele próprio paga. A lógica também decide o que **anunciar**. Suponha uma empresa ligada a dois provedores, por segurança. Se ela repassasse a um as rotas aprendidas com o outro, viraria ponte entre os dois, e carregaria de graça o tráfego de estranhos. Então ela anuncia apenas os próprios prefixos.

Isso explica um fato que surpreende iniciantes: um pacote entre duas empresas da mesma cidade pode passar por outro país. O caminho não é o mais curto, é o que os contratos permitem.

### Anycast: um endereço, muitos lugares

E se o **mesmo** prefixo for anunciado de São Paulo, de Lisboa e de Tóquio? Cada AS escolherá o anúncio que lhe convém, e cada usuário acabará em um local próximo, em termos de rotas. Isso se chama ***anycast***. Servidores de DNS e redes de distribuição de conteúdo o usam para ficar perto dos usuários e, de quebra, para repartir ataques de volume entre muitos lugares. O "próximo" é o do BGP, que nem sempre coincide com o do mapa.

---

## 8.6 Quando o vizinho está errado

O BGP nasceu entre poucas redes que se conheciam. Por projeto, um AS **acredita** no que o vizinho anuncia. Se alguém anunciar um prefixo que não é seu, parte do mundo pode mandar para lá o tráfego alheio. É o **sequestro de prefixo**.

Um caso mostra a mecânica completa. Em fevereiro de 2008, o governo do Paquistão mandou bloquear o YouTube, e um provedor do país resolveu fazê-lo com uma rota falsa:

1. O YouTube anunciava um bloco /22. O provedor criou internamente uma rota /24, contida nele, que levava a lugar nenhum. Até aí, só os clientes dele seriam afetados.
2. Por erro, a rota **vazou** para o fornecedor internacional do provedor.
3. O fornecedor não filtrou, e a repassou ao mundo.
4. Em toda parte, os roteadores comparavam um /22 com um /24. A regra do **prefixo mais longo** escolheu o /24. O tráfego do YouTube foi para o Paquistão e desapareceu.
5. O YouTube reagiu anunciando ele próprio blocos iguais e depois ainda mais específicos, até que o fornecedor retirou a rota falsa. Durou cerca de duas horas.

Ninguém invadiu nada. Uma regra correta foi aplicada sobre uma informação falsa. As defesas atacam justamente a confiança sem verificação:

- **Filtros**: o provedor sabe quais prefixos pertencem a cada cliente e recusa os demais. Teria bastado aqui.
- **RPKI** (*Resource Public Key Infrastructure*): o dono de um bloco publica um registro **assinado** que diz qual AS pode anunciá-lo e até que tamanho de prefixo. Os outros comparam e rejeitam o que não confere.

A RPKI tem um limite: ela confere a **origem**, o último AS da lista, e não o caminho inteiro. Um atacante pode pôr o número do dono legítimo no fim e ainda atrair tráfego. Por isso ela reduz acidentes e ataques simples, mas não substitui a criptografia ponta a ponta do capítulo 21, que protege os dados **mesmo quando a rota é ruim**.

---

## 8.7 Um cérebro central: SDN

Até aqui, cada roteador pensa por conta própria. Em um centro de dados com milhares de equipamentos sob um só dono, isso vira incômodo: mudar uma política exige configurar um por um.

As **redes definidas por software** (SDN, *Software-Defined Networking*) separam as duas funções do capítulo 6. O plano de controle vai para um programa central, o **controlador**, que conhece a rede inteira. Os equipamentos ficam só com o plano de dados e obedecem:

```
[aplicações: rotas, balanceamento, firewall]
                 |
           [controlador]
          /      |      \
      switch  switch  switch
```

As ordens têm sempre a mesma forma, **combinação e ação**:

| Se o pacote tiver | Faça |
|---|---|
| destino 10.1.0.0/16 | envie pela porta 3 |
| porta TCP 23 | descarte |
| origem 10.2.0.0/16 | envie ao balanceador |

Repare no que isso revela. A primeira linha é um roteador; a segunda, um firewall; a terceira, um balanceador de carga. Equipamentos que pareciam distintos são a mesma ideia com regras diferentes. As redes virtuais de nuvem, que a loja usará no capítulo 34, são construídas sobre esse princípio.

O preço é a concentração. Quem controla o controlador controla a rede, e se ele parar, ninguém recebe ordens novas. Por isso ele precisa ser redundante e muito bem protegido.

### Gerenciar os equipamentos

Com ou sem SDN, alguém precisa saber como estão os aparelhos. O **SNMP** (*Simple Network Management Protocol*) consulta contadores, como bytes por porta e erros, e recebe alertas. Use a **versão 3**: as versões 1 e 2c enviam em texto claro até a senha de acesso. Para configurar, há o **NETCONF**, que trabalha com descrições estruturadas em uma linguagem chamada **YANG**, próprias para automação.

---

## Resumo

- Com estado de enlace, todos têm o mapa e calculam com Dijkstra. Com vetor de distância, cada um confia nos vizinhos, e más notícias demoram.
- OSPF busca eficiência dentro de um AS. BGP aplica políticas entre eles.
- O AS-PATH evita laços e informa o caminho, mas nada garante que seja verdadeiro.
- Sequestros de rota exploram a confiança no vizinho e a regra do prefixo mais longo. Filtros e RPKI reduzem o risco.
- A SDN centraliza as decisões e programa os equipamentos.

## Exercícios

1. No grafo de 8.1, o enlace B–D passa a custar 10. Refaça a tabela de Dijkstra a partir de A. Quais são os custos até D e até C?
2. No exemplo A—B—X, aplique o *poisoned reverse* antes da queda do enlace. O que A diz a B sobre X, e por que isso evita a contagem?
3. Uma empresa ligada a dois provedores começa, por engano, a repassar a um as rotas aprendidas com o outro. O que pode acontecer com os enlaces dela?
4. A loja está em `192.0.2.0/24`. Um atacante anuncia `192.0.2.0/25`. Para onde vai o tráfego de `192.0.2.80`? O HTTPS ajuda em alguma coisa?

<details><summary>Respostas</summary>

1. Confirma-se B (2); C passa a ser o mais próximo, com 5; a partir de C, D custa 6. Até D: 6, por C. Até C: 5, direto.
2. A diz que sua distância até X é infinita, porque usa B para chegar lá. Quando o enlace B–X cai, B não encontra alternativa em A e marca X como inalcançável.
3. Os provedores podem passar a usá-la como caminho entre eles. O tráfego de terceiros satura os enlaces dela. É um vazamento de rotas.
4. Para o atacante, pela regra do prefixo mais longo, nos lugares onde o anúncio for aceito. Muitas redes filtram prefixos menores que /24, o que limita o alcance. O HTTPS não evita o desvio nem a queda, mas impede que o atacante se passe pela loja sem um certificado válido.
</details>

## A seguir

O pacote chegou à máquina certa, em outra cidade. E agora? Lá dentro há dezenas de programas em execução. Antes de ver como ele encontra o programa da loja, precisamos abrir essa máquina e entender o que há nela.

**Fontes:** Kurose & Ross, §4.4 e cap. 5; Tanenbaum, §5.2, §5.6 e §5.7.6–5.7.7. O caso do YouTube (relatado pelo RIPE NCC em 2008) e a RPKI (RFC 6480) complementam os livros.

---

**Navegação:** ← [7. DHCP, ARP/NDP, NAT e ICMP](07-dhcp-arp-nat-e-icmp.md) · [Índice](00-indice.md) · [9. Fundamentos de sistemas](09-fundamentos-de-sistemas.md) →
