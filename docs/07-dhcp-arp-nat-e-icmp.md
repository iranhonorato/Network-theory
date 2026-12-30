# 7. DHCP, ARP/NDP, NAT e ICMP

**O que você vai aprender:** como um aparelho recebe sua configuração, encontra os vizinhos, sai para a Internet com um endereço privado e fica sabendo de problemas no caminho.
**Antes de começar:** sub-redes, gateway padrão e endereços privados ([capítulo 6](06-ip-e-enderecamento.md)) e a ideia básica do ARP ([capítulo 4](04-camada-fisica-enlace-e-ethernet.md)).

---

## 7.1 O notebook chega em casa

Ana volta da feira, abre o notebook, e em dois segundos ele está na Internet. Ela não digitou nenhum endereço. Nesses dois segundos, o notebook precisou responder a quatro perguntas, e para cada uma há um protocolo auxiliar:

| Pergunta | Quem responde |
|---|---|
| Qual é o meu IP, meu gateway e meu servidor de nomes? | **DHCP** |
| Qual é o MAC do gateway? | **ARP**, ou **NDP** no IPv6 |
| Como saio com um IP que não circula na Internet? | **NAT** |
| Se algo der errado no caminho, quem me avisa? | **ICMP** |

Vamos na ordem em que acontecem.

---

## 7.2 DHCP: receber uma configuração

O notebook acabou de entrar no Wi-Fi e não sabe nada: nem o próprio endereço, nem se há alguém para perguntar. Só lhe resta gritar. O **DHCP** (*Dynamic Host Configuration Protocol*) organiza essa conversa em quatro mensagens:

1. **Discover**, do notebook para todos: "há um servidor DHCP aí?"
2. **Offer**, do servidor: "ofereço 192.168.0.10".
3. **Request**, do notebook para todos: "quero esse, do servidor tal".
4. **ACK**, do servidor: "é seu por 24 horas".

Os endereços usados revelam a situação de quem ainda não existe na rede:

| Mensagem | Origem | Destino |
|---|---|---|
| Discover | `0.0.0.0` ("ainda não tenho endereço") | `255.255.255.255` ("todos aqui") |
| Offer | IP do servidor | `255.255.255.255`, neste exemplo |

Por que o *Request* também vai para todos, se o notebook já sabe quem ofereceu? Porque pode haver mais de um servidor, e os preteridos precisam saber que sua oferta foi recusada para liberar o endereço.

Além do IP, vêm a **máscara**, o **gateway** e o **servidor DNS**, que traduz nomes em endereços (capítulo 12). É tudo de que o notebook precisa para tomar a decisão "é local ou não?".

### Por que por 24 horas?

O endereço é **emprestado**, em um contrato chamado *lease*. Se fosse definitivo, cada celular de visita que saísse sem avisar levaria um endereço embora para sempre, e um dia a faixa acabaria. Com prazo, o que não é renovado volta ao estoque. Em uso normal, o cliente tenta renovar por volta da metade do prazo, sem que Ana perceba.

O prazo ideal depende do ambiente. No escritório, com as mesmas máquinas todo dia, um prazo longo reduz o tráfego. No Wi-Fi da feira, com centenas de pessoas de passagem, um curto evita que a faixa se esgote.

### Redes maiores e falhas

Broadcast não atravessa roteadores. Em um prédio com vinte sub-redes, seriam vinte servidores. Em vez disso, configura-se em cada roteador um **relay DHCP**, que recolhe os pedidos locais e os leva a um servidor central.

Quando ninguém responde, muitos sistemas escolhem sozinhos um endereço `169.254.x.x`. Ver esse número é um diagnóstico pronto: o aparelho pediu configuração e não recebeu. As causas comuns são servidor desligado, faixa esgotada ou VLAN errada.

Por fim, note o que falta: o notebook aceita a primeira oferta que lhe parecer boa. **Nada prova** que ela veio do servidor legítimo. Um aparelho malicioso pode responder antes e indicar um gateway sob seu controle. O capítulo 20 trata disso.

---

## 7.3 ARP com lupa

Configurado, o notebook quer enviar seu primeiro pacote ao gateway. Conhece o IP, e o ARP descobre o MAC, como vimos no capítulo 4. Agora podemos olhar os detalhes que fazem diferença em um diagnóstico.

O primeiro é uma regra decorrente da decisão do capítulo 6: **o ARP nunca pergunta por um IP de outra rede**. Se o destino é local, pergunta por ele; se não é, pergunta pelo gateway. Ver em uma captura pedidos ARP por endereços externos indica máscara errada.

O segundo é o **cache**. O resultado é guardado por alguns minutos, e o respondente também aproveita para anotar quem perguntou, já que provavelmente vai conversar com ele em seguida.

```bash
ip neigh
# 192.168.0.1 dev wlan0 lladdr aa:bb:cc:00:00:01 REACHABLE
```

| Estado | Significa |
|---|---|
| `REACHABLE` | Confirmado há pouco |
| `STALE` | Conhecido, mas antigo; será conferido no próximo uso. É normal |
| `FAILED` | Perguntou e ninguém respondeu |

`FAILED` no gateway é uma pista preciosa: o problema está **dentro** da rede local, e não adianta ligar para o provedor.

O terceiro é o **ARP gratuito**. Ao receber um endereço, a máquina pode perguntar pelo **próprio** IP. Se alguém responder, há dois aparelhos com o mesmo endereço, erro que causaria falhas intermitentes. Se ninguém responder, os vizinhos já aproveitam o anúncio para atualizar suas tabelas.

---

## 7.4 NDP: a versão do IPv6

No IPv6 não há broadcast nem ARP. O **NDP** (*Neighbor Discovery Protocol*) assume a função e vai além, usando mensagens do ICMPv6:

| Mensagem | Diz | Equivale a |
|---|---|---|
| *Neighbor Solicitation* | "Quem tem este IPv6?" | Pedido ARP |
| *Neighbor Advertisement* | "Eu, neste MAC" | Resposta ARP |
| *Router Solicitation* | "Há um roteador aí?" | — |
| *Router Advertisement* (RA) | "Sim, e o prefixo desta rede é este" | Parte do papel do DHCP |

A última linha traz uma novidade. Com o prefixo anunciado pelo roteador, o notebook pode **montar o próprio endereço**, escolhendo a parte do host, sem servidor nenhum. Isso se chama **SLAAC** (*Stateless Address Autoconfiguration*). Antes de usá-lo, ele pergunta à rede se alguém já o tem, na mesma lógica do ARP gratuito.

A fraqueza também foi herdada. Por padrão, ninguém verifica quem envia um RA. Um anúncio falso transforma um aparelho qualquer em "roteador" da rede, e isso funciona até em escritórios que acham que não usam IPv6, porque os sistemas modernos o trazem ligado. Switches gerenciáveis oferecem o **RA Guard**, que só aceita esses anúncios das portas certas.

---

## 7.5 NAT: um endereço público para a casa toda

Resolvamos o enigma do capítulo 6. O notebook, em `192.168.0.10`, pede a página à loja, em `192.0.2.80`. Se o pacote saísse assim, a loja responderia a `192.168.0.10`, endereço que existe em milhões de casas e em nenhuma rota da Internet. A resposta se perderia.

O roteador doméstico faz então a **tradução de endereços**, ou **NAT** (*Network Address Translation*). Para isso ele usa a **porta**, um número que, por enquanto, basta entender como o ramal que identifica cada conversa dentro de uma máquina. O capítulo 10 a explica direito.

1. O notebook envia: origem `192.168.0.10`, porta 51000; destino `192.0.2.80`, porta 80.
2. O roteador escolhe uma porta livre, 40001, e troca a origem pelo seu endereço público: `203.0.113.5`, porta 40001. Anota a troca na **tabela NAT**.
3. A loja recebe o pedido e responde a `203.0.113.5`, porta 40001. Para ela, o cliente é o roteador.
4. O roteador consulta a tabela, desfaz a troca e entrega ao notebook.

```
Dentro                      Fora
192.168.0.10:51000  <->  203.0.113.5:40001     (notebook)
192.168.0.11:51000  <->  203.0.113.5:40002     (TV)
```

O notebook e a TV usaram a mesma porta interna, e não há confusão, porque a externa é diferente.

### O que se ganha e o que se perde

O ganho é claro: a casa inteira usa **um** endereço público, o que adiou por décadas o fim do IPv4. A perda é que a tabela só tem linhas criadas de **dentro para fora**. Se alguém na Internet enviar um pacote à porta 40005, sem anotação, o roteador não sabe a quem entregar e o descarta.

Quando Bob quer mostrar a Ana um protótipo rodando no computador de casa, precisa criar a linha à mão: "o que chegar na porta 8443, entregue a 192.168.0.20". É o **redirecionamento de portas**, ou **DNAT**, pois traduz o **destino**. O caso comum, que troca a origem, chama-se **SNAT**.

Alguns provedores também têm falta de endereços e aplicam um segundo NAT, o **CGNAT**, pondo vários clientes atrás de um só IP público. Nesse caso, o redirecionamento feito no roteador do Bob não funciona, por mais correto que esteja: há outro NAT adiante, que ele não controla. O sinal é o roteador mostrar, do lado de fora, um endereço `100.64.x.x` a `100.127.x.x`.

As linhas da tabela expiram se ficarem sem uso. Uma conexão longa e silenciosa pode "morrer" sem que nenhum dos lados saiba, e por isso alguns programas enviam de tempos em tempos uma mensagem vazia, o *keepalive*.

> **NAT não é firewall.** Ele barra entradas por efeito colateral, não por decisão. Não examina o conteúdo e não impede que um programa malicioso, já dentro da casa, inicie uma conexão para fora. No IPv6, em que o NAT é dispensável, essa falsa proteção desaparece e a regra de firewall precisa existir de verdade.

---

## 7.6 ICMP: a rede avisa

O IP não garante entrega, mas pode, quando algo falha, tentar explicar. Para isso existe o **ICMP** (*Internet Control Message Protocol*), cujas mensagens viajam dentro de pacotes IP comuns. Um aviso de erro carrega o cabeçalho e o começo do pacote que o provocou, para que a origem saiba **qual** envio falhou.

| Mensagem | Significa |
|---|---|
| *Echo request* / *echo reply* | "Está aí?" / "Estou". É o `ping` |
| *Destination unreachable* | A rede, a máquina ou a porta não pôde ser alcançada |
| *Fragmentation needed* (IPv4), *Packet too big* (IPv6) | O pacote é maior que o MTU de um enlace adiante |
| *Time exceeded* | O TTL chegou a zero |

### Traceroute: um uso engenhoso de um erro

A mensagem de TTL esgotado foi criada para avisar sobre laços. Alguém percebeu que ela também serve para desenhar o caminho:

1. Envie um pacote com TTL = 1. O primeiro roteador o zera, descarta e avisa. O aviso traz o endereço **dele**.
2. Envie outro com TTL = 2. Quem se revela é o segundo roteador.
3. Continue aumentando. Na versão clássica, a sonda é destinada a uma porta improvável; ao chegar ao destino, ele responde "porta inalcançável", e o programa sabe que terminou.

Nenhum roteador precisou de um recurso especial para isso.

### "Bloqueie o ICMP, é mais seguro"

O conselho aparece com frequência e causa um defeito curioso. Lembre que os hosts evitam a fragmentação descobrindo o menor MTU do caminho. Eles o descobrem justamente pelo aviso de "pacote grande demais". Se um firewall o bloqueia, a origem nunca fica sabendo. O sintoma: a conexão abre, mensagens pequenas passam, e tudo **trava** no primeiro pacote cheio. No IPv6 é pior, porque o próprio NDP depende do ICMPv6 e a rede local deixa de funcionar. O certo é permitir os tipos necessários e limitar a taxa.

---

## 7.7 Os dois segundos, completos

Ana abre o notebook e executa `ping 1.1.1.1`. Agora você consegue narrar:

1. Associa-se ao Wi-Fi. O **DHCP** lhe dá IP, máscara, gateway e DNS.
2. `1.1.1.1` não está em `192.168.0.0/24`. O pacote deve ir ao gateway.
3. O **ARP** descobre o MAC de `192.168.0.1`.
4. O roteador recebe o pacote, aplica o **NAT** e o encaminha. (Mensagens de `ping` não têm porta; o roteador usa o identificador que existe nelas.)
5. O destino responde com um **ICMP** *echo reply*.
6. O roteador desfaz a tradução, e o notebook mostra o tempo.

Confira na sua máquina, observando a peça correspondente em cada saída:

```bash
ip addr                 # o IP que o DHCP entregou
ip route                # o gateway
ip neigh                # o MAC do gateway, via ARP
ping -c 3 1.1.1.1       # ICMP de ida e volta
traceroute -n 1.1.1.1   # TTL esgotado, salto a salto
```

---

## Resumo

- O DHCP empresta uma configuração por prazo determinado. No IPv6, o roteador anuncia o prefixo e o host pode montar seu endereço.
- ARP e NDP encontram o MAC do **próximo salto** e não conferem quem responde.
- O NAT faz a casa toda usar um só IP público, à custa de não aceitar conexões vindas de fora.
- O ICMP informa falhas. Bloqueá-lo por inteiro provoca outras.

## Exercícios

1. O notebook da Ana está com `169.254.3.7`. O que aconteceu? Ela consegue acessar a impressora, configurada em `192.168.0.30`?
2. Ana acessa a loja em `192.0.2.80`. O notebook envia um ARP perguntando por esse IP? Justifique.
3. Bob configurou o redirecionamento de portas, mas ninguém de fora acessa o protótipo. O roteador mostra `100.72.14.9` como endereço externo. O que está acontecendo?
4. Depois da instalação de um firewall, páginas pequenas abrem, mas o envio de fotos trava sempre no início. O firewall "bloqueia ICMP por segurança". Monte a explicação passo a passo.

<details><summary>Respostas</summary>

1. Não recebeu resposta do DHCP e escolheu um endereço sozinho. Não acessa a impressora: pelas máscaras, elas estão em redes diferentes, e ele não tem gateway.
2. Não. O destino é de outra rede. Ele pergunta pelo MAC do gateway, 192.168.0.1.
3. O endereço pertence ao bloco usado em CGNAT. Há um segundo NAT no provedor, que descarta as conexões de entrada antes de chegarem ao roteador do Bob. É preciso pedir um IP público, usar IPv6 ou publicar o protótipo em um servidor externo.
4. Fotos geram pacotes do tamanho máximo. Algum enlace adiante tem MTU menor; o roteador descarta o pacote e avisa por ICMP; o firewall bloqueia o aviso; a origem reenvia do mesmo tamanho, indefinidamente. Páginas pequenas cabem e passam.
</details>

## A seguir

O pacote saiu de casa. Daqui em diante, ele depende das tabelas de roteadores que Ana jamais verá, mantidas por empresas que não se conhecem. Quem preenche essas tabelas, e como elas mudam quando um cabo se rompe?

**Fontes:** Kurose & Ross, §4.3.2–4.3.3 (DHCP e NAT), §5.6 (ICMP e traceroute) e §6.4.1 (ARP); Tanenbaum, §5.7.4 (ICMP, ARP, ARP gratuito e DHCP); Forshaw, cap. 4 (SNAT e DNAT). NDP, SLAAC, RA Guard e CGNAT foram complementados (RFCs 4861, 4862, 6105 e 6598).

---

**Navegação:** ← [6. IP e endereçamento](06-ip-e-enderecamento.md) · [Índice](00-indice.md) · [8. Roteamento](08-roteamento.md) →
