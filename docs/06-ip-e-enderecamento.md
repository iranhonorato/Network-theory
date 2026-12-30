# 6. IP e endereçamento

**O que você vai aprender:** como um endereço IP é construído, como dividir redes e como cada máquina decide para onde mandar um pacote.
**Antes de começar:** a diferença entre MAC, que vale por trecho, e IP, que vale de ponta a ponta ([capítulo 3](03-camadas-e-encapsulamento.md)), e o papel do ARP ([capítulo 4](04-camada-fisica-enlace-e-ethernet.md)).

---

## 6.1 Por que o MAC não basta

Todo aparelho já tem um endereço MAC, supostamente único no mundo. Por que inventar outro?

Porque o MAC diz **quem** é o aparelho, mas não **onde** ele está. É como um CPF: identifica a pessoa, mas não ajuda o carteiro. Se a Internet usasse só MACs, cada roteador precisaria de uma lista com todos os aparelhos do planeta, atualizada cada vez que alguém mudasse de lugar.

O endereço **IP** (*Internet Protocol*) resolve isso com **hierarquia**. Uma parte dele identifica a rede, e a outra, o aparelho dentro dela. Um roteador distante só precisa saber como chegar à **rede**. Os detalhes ficam para quem está perto, do mesmo modo que um centro de triagem lê primeiro a cidade e só no fim a rua.

O serviço do IP é modesto. Ele tenta entregar cada **datagrama** (o pacote da camada de rede) do host de origem ao de destino, por **melhor esforço**: sem garantia de entrega, de ordem, de prazo ou de que não haverá duplicatas. Quem precisar de mais, que construa por cima.

---

## 6.2 O que vai no cabeçalho

O cabeçalho do IPv4, a versão mais usada por décadas, tem 20 bytes na forma básica. Os campos que importam agora são estes:

| Campo | Para que serve |
|---|---|
| Versão | Vale 4 |
| Tamanho total | Cabeçalho mais dados; no máximo 65.535 bytes |
| Identificação, flags, deslocamento | Remontar datagramas que foram divididos |
| **TTL** | Limitar a vida do pacote |
| **Protocolo** | Dizer o que há dentro: 1 é ICMP, 6 é TCP, 17 é UDP |
| Checksum | Detectar erro **no cabeçalho** |
| **IP de origem e de destino** | 32 bits cada |

O **TTL** (*Time to Live*) existe por causa de um acidente possível. Se dois roteadores, por engano, apontarem um para o outro, um pacote circularia entre eles para sempre. Então cada roteador subtrai 1 do TTL e, ao chegar a zero, descarta o pacote. Um erro de configuração vira perda, não colapso.

A **fragmentação** resolve outro caso: o pacote é maior que o MTU do próximo enlace. No IPv4, um roteador pode dividi-lo, e o destino o remonta. Mas perder um único fragmento perde o todo, e remontar dá trabalho. Por isso, hoje se prefere descobrir o menor MTU do caminho e já enviar no tamanho certo.

E repare no **IP de origem**: ele é preenchido por **quem envia**. Nada no protocolo confere se é verdadeiro, do mesmo modo que ninguém confere o remetente escrito em um envelope. Esse detalhe sustenta vários ataques do capítulo 20.

---

## 6.3 Lendo um endereço

O notebook da Ana tem o endereço `192.168.0.10/24`. São 32 bits, escritos como quatro números de 0 a 255, um para cada grupo de 8 bits. O endereço pertence à **interface de rede**, não à máquina: um roteador, ligado a várias redes, tem um IP em cada uma.

O `/24` é o **prefixo**. Ele diz que os primeiros 24 bits identificam a rede, e os 8 restantes, o host:

```
192.168.0  .  10
└─ rede ─┘   └host┘
máscara: 255.255.255.0   (24 bits em 1, 8 bits em 0)
```

Essa notação se chama **CIDR** (*Classless Inter-Domain Routing*). A **máscara** é outra forma de escrever a mesma informação.

Com 8 bits para hosts, há 2⁸ = 256 combinações. Duas são reservadas: a primeira (`192.168.0.0`) é o nome da rede, e a última (`192.168.0.255`) é o **broadcast**, que alcança todos nela. Sobram **254** para aparelhos. Cada bit a mais no prefixo corta a rede ao meio:

| Prefixo | Máscara | Endereços | Hosts utilizáveis |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /30 | 255.255.255.252 | 4 | 2 |

### Dividindo a rede do escritório

Na sala nova, Ana e Bob criaram três VLANs: trabalho, visitas e câmeras. Cada uma precisa da própria **sub-rede**. Bob tem o bloco `192.168.0.0/24` e resolve dividi-lo com prefixos /26, que dão 62 hosts cada.

O raciocínio é: /26 deixa 6 bits para hosts, logo blocos de 2⁶ = 64 endereços. Os blocos começam em múltiplos de 64:

| Sub-rede | Uso | Hosts | Broadcast |
|---|---|---|---|
| 192.168.0.0/26 | Trabalho | .1 a .62 | .63 |
| 192.168.0.64/26 | Visitas | .65 a .126 | .127 |
| 192.168.0.128/26 | Câmeras | .129 a .190 | .191 |
| 192.168.0.192/26 | Reserva | .193 a .254 | .255 |

A que rede pertence um aparelho com `192.168.0.100/26`? Procure o múltiplo de 64 imediatamente abaixo de 100: é 64. Ele está na rede de visitas. Esse é todo o truque, e funciona com qualquer prefixo: descubra o tamanho do bloco e veja em qual deles o número cai.

---

## 6.4 A decisão que todo host toma

Antes de enviar qualquer pacote, o notebook se pergunta: **o destino está na minha rede?** Ele responde aplicando sua própria máscara aos dois endereços e comparando.

```
O destino está na minha sub-rede?
 ├─ sim → ARP pelo MAC do destino, e entrega direta
 └─ não → ARP pelo MAC do gateway padrão, e entrega a ele
```

O **gateway padrão** é o roteador que leva para fora. Veja dois casos com o notebook em `192.168.0.10/24`:

- Impressora em `192.168.0.30`: os 24 primeiros bits coincidem. É local, e o quadro vai direto a ela.
- Loja em `192.0.2.80`: não coincidem. O quadro vai ao gateway, `192.168.0.1`.

E se a máscara estiver errada? Suponha que alguém configure o notebook com `/16`. Ele passará a achar que `192.168.7.20`, em outra rede, é vizinho. Fará um ARP que ninguém responderá, e a conexão falhará, enquanto todo o resto funciona. É um erro clássico, difícil de achar por quem não conhece essa decisão.

---

## 6.5 A decisão que todo roteador toma

O roteador tem uma **tabela de encaminhamento**, que associa prefixos a saídas:

| Destino | Próximo salto |
|---|---|
| 10.0.0.0/8 | A |
| 10.1.0.0/16 | B |
| 0.0.0.0/0 | C |

Chega um pacote para `10.1.5.5`. Três linhas servem: ele está em `10.0.0.0/8`, em `10.1.0.0/16` e em `0.0.0.0/0`, que significa "qualquer endereço" e se chama **rota padrão**. Qual usar? A regra é o **prefixo mais longo**: vence a linha mais específica, `/16`, e o pacote vai para B.

A regra faz sentido. Uma rota geral diz "para essa região, vá por aqui"; uma específica diz "mas, para este bairro, pegue o atalho". A exceção deve prevalecer sobre a regra. Um pacote para `8.8.8.8` só combina com a rota padrão e segue para C.

O notebook também tem uma tabela dessas, pequena:

```bash
ip route                 # a tabela completa
ip route get 1.1.1.1     # qual rota seria usada para este destino
```

Convém separar dois trabalhos. **Encaminhar** é consultar a tabela para **cada pacote**, em nanossegundos; chama-se **plano de dados**. **Rotear** é calcular o que a tabela deve conter, em segundos; chama-se **plano de controle**. Um motorista encaminha a cada trevo; roteou antes, ao planejar a viagem. Por ora, supomos a tabela pronta. O capítulo 8 mostra quem a escreve.

---

## 6.6 Endereços com significado especial

Alguns blocos têm uso reservado, e reconhecê-los de vista economiza tempo em diagnósticos:

| Bloco | Significado |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | **Privados**: qualquer um pode usar dentro de casa; não circulam na Internet |
| 127.0.0.0/8 | A própria máquina (*loopback*) |
| 169.254.0.0/16 | Endereço que a máquina se atribui quando não consegue configuração |
| 100.64.0.0/10 | Usado por provedores entre eles e os clientes |
| 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | Reservados para documentação, como este livro |

Os privados explicam por que milhões de casas têm um `192.168.0.1`. Não há conflito, porque esses endereços só valem dentro de cada uma. Mas isso cria um enigma: se o endereço do notebook não circula na Internet, como a loja responde a ele? O próximo capítulo resolve.

---

## 6.7 IPv6: endereços de sobra

Trinta e dois bits dão cerca de 4,3 bilhões de endereços, menos que a quantidade de pessoas no planeta. O **IPv6** usa **128 bits**. Escreve-se em hexadecimal, em oito grupos, e uma sequência de zeros pode ser abreviada uma vez com `::`

```
2001:0db8:0000:0000:0000:0000:0000:0001   →   2001:db8::1
```

O projeto aproveitou para corrigir incômodos. O cabeçalho tem tamanho fixo e não traz checksum, que obrigava cada roteador a refazer a conta quando mudava o TTL. Roteadores não fragmentam mais; se o pacote for grande demais, avisam a origem. O broadcast deu lugar ao **multicast**, que alcança só os interessados. E toda interface tem um endereço que começa com `fe80::`, válido apenas no enlace local.

As duas versões não se entendem diretamente, e a troca não pôde ser feita em um dia. A convivência usa principalmente a **pilha dupla**, em que a máquina fala IPv4 e IPv6 ao mesmo tempo, e **túneis**, em que pacotes de uma versão viajam dentro dos da outra.

> **Erro comum de segurança.** Bob configura um firewall para o servidor pensando só em IPv4. O provedor também entregou um endereço IPv6, e por ele todas as portas estão abertas. Pilha dupla significa **duas** portas de entrada para vigiar.

---

## Resumo

- O IP é hierárquico: rede e host. É isso que torna viável rotear o mundo inteiro.
- O prefixo define o tamanho do bloco e a que rede cada endereço pertence.
- O host pergunta "é local?". O roteador procura o prefixo mais longo.
- O endereço de origem não é verificado, e o TTL impede que pacotes circulem para sempre.
- O IPv6 traz espaço de sobra e exige a mesma atenção que o IPv4.

## Exercícios

1. Quantos hosts cabem em um /27? Mostre a conta.
2. `10.0.0.20/28` e `10.0.0.40/28` estão na mesma sub-rede? Se não, por onde passa um pacote entre eles?
3. Uma tabela tem `10.0.0.0/8` via A, `10.2.0.0/16` via B e `0.0.0.0/0` via C. Para onde vão pacotes destinados a `10.2.9.1`, `10.9.9.9` e `192.0.2.80`?
4. Um computador do escritório está em `192.168.0.70/26`, com gateway configurado como `192.168.0.1`. Ele alcança as máquinas de visitas, mas não a Internet. Por quê?

<details><summary>Respostas</summary>

1. 32 − 27 = 5 bits; 2⁵ = 32 endereços; menos 2 reservados = 30.
2. Não. Um /28 forma blocos de 16: o primeiro está em 16–31 e o segundo em 32–47. O pacote passa por um roteador.
3. B (a mais específica), A (só a /8 e a padrão combinam, e a /8 é mais longa) e C.
4. Ele está no bloco 64–127, e o gateway `.1` fica no bloco 0–63. Para o computador, o gateway não é um vizinho, e ele não tem como lhe entregar quadros. O gateway deveria ser um endereço da sub-rede de visitas, como `.65`.
</details>

## A seguir

Falamos do endereço como se o notebook já nascesse com ele. Quem o atribuiu? E como um endereço privado consegue conversar com a Internet? O capítulo 7 apresenta os quatro ajudantes que fazem o IP funcionar no dia a dia.

**Fontes:** Kurose & Ross, §4.1 e §4.3; Tanenbaum, §5.5 e §5.7.1–5.7.3.

---

**Navegação:** ← [5. Wi-Fi e redes móveis](05-wifi-e-redes-moveis.md) · [Índice](00-indice.md) · [7. DHCP, ARP/NDP, NAT e ICMP](07-dhcp-arp-nat-e-icmp.md) →
