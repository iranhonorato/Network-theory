# 7. DHCP, ARP/NDP, NAT e ICMP

**Neste capítulo:** os quatro ajudantes que fazem o IP funcionar no dia a dia.
**Pré-requisito:** [capítulo 6](06-ip-e-enderecamento.md). Já sabemos ler um endereço e decidir se o destino é local. Falta saber de onde vem a configuração, como achar o vizinho e o que acontece na saída para a Internet.

---

## 7.1 Quem resolve o quê

| Pergunta do notebook da Ana | Ajudante |
|---|---|
| Qual é o meu IP, meu gateway e meu DNS? | **DHCP** (ou SLAAC, no IPv6) |
| Qual é o MAC deste vizinho? | **ARP** (ou NDP, no IPv6) |
| Como saio para a Internet com um IP privado? | **NAT** |
| O que deu errado no caminho? | **ICMP** |

---

## 7.2 DHCP: configuração automática

Quando o notebook da Ana entra na rede:

1. **Discover** (broadcast): "há um servidor DHCP aí?"
2. **Offer**: "ofereço 192.168.0.10".
3. **Request**: "quero esse".
4. **ACK**: "é seu por 24 horas".

### Por que tudo é broadcast

| Mensagem | Origem | Destino |
|---|---|---|
| Discover | `0.0.0.0`, porta 68 | `255.255.255.255`, porta 67 |
| Offer | IP do servidor, porta 67 | `255.255.255.255`, porta 68 |

- O notebook ainda **não tem IP** nem conhece o servidor. Só lhe resta falar com todos.
- Pode haver vários servidores e várias ofertas. O *Request*, também em broadcast, avisa a todos qual foi escolhida.

### Detalhes que importam

- Além do IP, o DHCP entrega **máscara**, **gateway** e **servidor DNS**.
- O empréstimo (*lease*) tem prazo. Sem isso, cada aparelho que saísse sem avisar levaria um endereço para sempre. Na metade dele, o cliente tenta renovar com o mesmo servidor.
- O broadcast não atravessa roteadores. Em redes com várias sub-redes, um **relay DHCP** encaminha os pedidos a um servidor central.
- Ele **não é autenticado**. Um servidor DHCP falso pode indicar um gateway ou um DNS malicioso (capítulo 20).

### Quando falha

- Sem resposta, o notebook pode escolher sozinho um endereço `169.254.x.x`. Ele fala com vizinhos na mesma situação, mas não sai para a Internet.
- Causas comuns: servidor desligado, faixa de endereços esgotada, VLAN errada.

---

## 7.3 ARP: achar o vizinho no IPv4

O capítulo 4 mostrou a pergunta "quem tem 192.168.0.1?". Agora ela se encaixa na decisão do capítulo 6:

```
Destino na minha sub-rede?
 ├─ sim → ARP pelo IP do destino
 └─ não → ARP pelo IP do gateway
```

- O ARP **nunca** pergunta por um IP de outra rede.
- Quem responde aproveita e guarda o par IP–MAC de quem perguntou: provavelmente vai precisar dele em seguida.
- **ARP gratuito**: ao ser configurada, a máquina pergunta pelo **próprio** IP. Ninguém deveria responder. Se alguém responder, há dois aparelhos com o mesmo endereço.
- O resultado fica em cache por alguns minutos:

```bash
ip neigh
# 192.168.0.1 dev wlan0 lladdr aa:bb:cc:00:00:01 REACHABLE
```

| Estado | Significa |
|---|---|
| `REACHABLE` | Confirmado há pouco |
| `STALE` | Conhecido, mas antigo; será conferido no próximo uso |
| `FAILED` | Perguntou e ninguém respondeu |

`FAILED` no gateway indica problema **local**: cabo, Wi-Fi, VLAN ou roteador desligado.

---

## 7.4 NDP: achar o vizinho no IPv6

O **NDP** (*Neighbor Discovery Protocol*) usa mensagens ICMPv6 e faz mais que o ARP:

| Mensagem | Função | Parecido com |
|---|---|---|
| *Neighbor Solicitation* | "Quem tem este IPv6?" | Pedido ARP |
| *Neighbor Advertisement* | "Sou eu, neste MAC" | Resposta ARP |
| *Router Solicitation* | "Há um roteador aí?" | — |
| *Router Advertisement* (RA) | "Sou o roteador; o prefixo é este" | Parte do DHCP |

- Usa **multicast**, não broadcast.
- **SLAAC**: com o prefixo recebido no RA, a máquina monta o próprio endereço, sem servidor.
- Antes de usar um endereço, ela pergunta se alguém já o tem (*detecção de duplicidade*).
- Também **não é autenticado** por padrão. Um RA falso cumpre o mesmo papel de um DHCP falso. A defesa no switch chama-se **RA Guard**.

```bash
ip -6 neigh
ip -6 route
```

---

## 7.5 NAT: muitos aparelhos, um IP público

```
Dentro                      Fora
192.168.0.10:51000  <->  203.0.113.5:40001
192.168.0.11:51000  <->  203.0.113.5:40002
```

- Na saída, o roteador troca IP e porta de origem e anota na tabela.
- Na volta, consulta a tabela e desfaz a troca.
- **Porta**, aqui, é o número que identifica o programa em cada máquina. O capítulo 10 a explica em detalhe.
- **Vantagem:** economiza endereços IPv4.
- **Desvantagem:** quem está fora não consegue iniciar conexões.

### Variações

| Nome | O que troca | Uso |
|---|---|---|
| **SNAT / masquerade** | Origem | Casa ou empresa saindo para a Internet |
| **DNAT** (redirecionamento de portas) | Destino | Publicar um servidor interno |
| **CGNAT** | Origem, no provedor | Vários clientes com o mesmo IP público |

- Com CGNAT, redirecionar portas no seu roteador **não basta**: há outro NAT antes da Internet.
- As anotações expiram. Uma conexão parada por muito tempo pode "morrer" sem aviso; por isso existem os *keepalives*.

> **NAT não é firewall.** Ele bloqueia entradas por efeito colateral. Não examina o tráfego nem impede que um programa malicioso saia.

---

## 7.6 ICMP: os avisos da rede

- As mensagens ICMP viajam **dentro** de pacotes IP, como TCP e UDP.
- Um aviso de erro traz o cabeçalho e o começo do pacote que falhou. Assim, o emissor sabe **qual** envio deu errado.

| Mensagem | Significa |
|---|---|
| **Echo request/reply** | Usado pelo `ping` |
| **Destination unreachable** | Rede, host ou porta inalcançável |
| **Fragmentation needed** / *Packet too big* | Pacote maior que o MTU do caminho |
| **Time exceeded** | O TTL chegou a zero |

### Como o traceroute funciona

1. Envia pacotes com TTL = 1. O primeiro roteador descarta e avisa por ICMP.
2. Repete com TTL = 2, 3, 4… e cada roteador se revela.
3. No método clássico, cada sonda é um pacote UDP para uma porta improvável. Ao chegar, o destino responde "porta inalcançável", e o programa sabe que terminou.

- São três sondas por salto; por isso aparecem três tempos.

- Um `* * *` no meio do caminho não prova defeito. Muitos roteadores apenas não respondem.

### Bloquear todo ICMP é um erro

- Quebra a descoberta de MTU: conexões abrem, mas **travam ao enviar dados grandes**.
- No IPv6 é pior: sem ICMPv6 não há NDP, e a rede local para.
- O certo é permitir os tipos necessários e limitar a taxa.

---

## 7.7 Tudo junto

A Ana conecta o notebook e executa `ping 1.1.1.1`:

1. **DHCP** entrega IP, gateway e DNS.
2. `1.1.1.1` não é local; o pacote irá ao gateway.
3. **ARP** descobre o MAC de `192.168.0.1`.
4. O roteador aplica **NAT** e encaminha.
5. O destino responde com um **ICMP** *echo reply*.
6. O NAT desfaz a troca, e a resposta chega.

Veja no seu computador:

```bash
ip addr                 # IP recebido
ip route                # gateway
ip neigh                # MAC do gateway
ping -c 3 1.1.1.1       # ICMP de ida e volta
traceroute -n 1.1.1.1   # cada salto
```

---

## Resumo

- DHCP configura o host; no IPv6, RA e SLAAC podem fazer isso.
- ARP e NDP descobrem o MAC do **próximo salto**, sem autenticação.
- NAT compartilha um IP público e não substitui um firewall.
- ICMP avisa sobre problemas; bloqueá-lo por completo cria outros.

## Exercícios

1. O notebook recebeu `169.254.3.7`. O que aconteceu?
2. A Ana acessa `192.0.2.80`. O notebook envia um ARP perguntando por esse IP?
3. Sites pequenos abrem, mas downloads travam logo no início, e um firewall novo bloqueia todo ICMP. Qual é a hipótese?

<details><summary>Respostas</summary>

1. Não obteve resposta do DHCP e escolheu um endereço local sozinho.
2. Não. O destino é de outra rede; ele pergunta pelo MAC do gateway.
3. A descoberta de MTU quebrou: os avisos de "pacote grande demais" não chegam ao emissor.
</details>

**Fontes:** Kurose & Ross, §4.3.2–4.3.3 (DHCP e NAT), §5.6 (ICMP e traceroute) e §6.4.1 (ARP); Tanenbaum, §5.7.4 (ICMP, ARP, ARP gratuito e DHCP); Forshaw, cap. 4 (SNAT e DNAT). Os detalhes de NDP e SLAAC, RA Guard e CGNAT foram complementados (RFCs 4861, 4862, 6105 e 6598).

---

**Navegação:** ← [6. IP e endereçamento](06-ip-e-enderecamento.md) · [Índice](00-indice.md) · [8. Roteamento](08-roteamento.md) →
