# 6. IP e endereçamento

**Neste capítulo:** como identificar qualquer máquina do mundo e dividir redes.
**Pré-requisito:** [capítulo 5](05-wifi-e-redes-moveis.md). O enlace, com ou sem fio, só alcança o **vizinho**. Para ir além, precisamos da camada de rede.

---

## 6.1 O que o IP promete

- Entregar datagramas de um host a outro por **melhor esforço**.
- **Não** garante entrega, ordem, prazo nem ausência de duplicatas.

### Duas funções da camada de rede

- **Encaminhar** (*plano de dados*): decidir a saída de **cada pacote**, em nanossegundos.
- **Rotear** (*plano de controle*): calcular **os caminhos**, em segundos. É o tema do capítulo 8.

> Encaminhar é escolher a saída em um trevo. Rotear é planejar a viagem no mapa.

---

## 6.2 O cabeçalho IPv4

| Campo | Para que serve |
|---|---|
| Versão | 4 |
| Tamanho total | Cabeçalho + dados, até 65.535 bytes |
| Identificação, flags, deslocamento | Fragmentação |
| **TTL** | Diminui 1 a cada roteador; em zero, o pacote é descartado |
| **Protocolo** | O que vem dentro: 1 = ICMP, 6 = TCP, 17 = UDP |
| Checksum | Detecta erro **no cabeçalho** |
| **IP de origem e de destino** | 32 bits cada |

- O **TTL** impede que pacotes circulem para sempre.
- O **IP de origem é preenchido por quem envia**. Nada no protocolo garante que seja verdadeiro.

### Fragmentação

- Se o pacote for maior que o MTU do próximo enlace, o IPv4 pode dividi-lo.
- Hoje se prefere descobrir o menor MTU do caminho e evitar a fragmentação.

---

## 6.3 Endereços e sub-redes

- Um IPv4 tem 32 bits, escritos como quatro números de 0 a 255: `192.168.0.10`.
- O endereço pertence à **interface**, não à máquina. Um roteador tem vários.

### CIDR: rede + host

`192.168.0.10/24` significa: os primeiros **24 bits** identificam a rede; os 8 restantes, o host.

```
192.168.0  . 10
[  rede  ]  [host]
máscara: 255.255.255.0
```

| Prefixo | Máscara | Endereços | Hosts utilizáveis |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /30 | 255.255.255.252 | 4 | 2 |

Dois endereços ficam reservados:

- o **primeiro**, que identifica a rede;
- o **último**, que é o broadcast.

### Exemplo: em qual sub-rede está `192.168.0.100/26`?

1. /26 forma blocos de 64: 0, 64, 128, 192.
2. 100 está entre 64 e 127.
3. Rede: `192.168.0.64`. Broadcast: `192.168.0.127`. Hosts: `.65` a `.126`.

### A decisão que todo host toma

```
O destino está na minha sub-rede?
 ├─ sim → ARP pelo MAC do destino e entrega direta
 └─ não → ARP pelo MAC do gateway padrão e entrega a ele
```

---

## 6.4 Encaminhamento: o prefixo mais longo vence

| Destino | Próximo salto |
|---|---|
| 10.0.0.0/8 | A |
| 10.1.0.0/16 | B |
| 0.0.0.0/0 (padrão) | C |

- `10.1.5.5` combina com as três linhas. Vence `/16`, a **mais específica**: vai para B.
- `8.8.8.8` só combina com a rota padrão: vai para C.

```bash
ip route                 # tabela completa
ip route get 1.1.1.1     # qual rota seria usada
```

---

## 6.5 Endereços especiais

| Bloco | Uso |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | Privados; não circulam na Internet |
| 127.0.0.0/8 | A própria máquina (*loopback*) |
| 169.254.0.0/16 | Autoatribuído quando o DHCP falha (capítulo 7) |
| 100.64.0.0/10 | NAT do provedor, ou CGNAT (capítulo 7) |
| 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | Documentação e exemplos |

---

## 6.6 IPv6

- **128 bits**: `2001:db8:0:0:0:0:0:1`, abreviado para `2001:db8::1`.
- Cabeçalho fixo e mais simples. Sem checksum e sem fragmentação nos roteadores.
- Não há broadcast; usa **multicast**. O ARP dá lugar à **descoberta de vizinhos** (NDP), detalhada no capítulo 7.
- Há endereços de sobra, então o NAT é dispensável.
- `fe80::/10` são endereços válidos só no enlace local.

### Convivência

- **Pilha dupla**: a máquina usa IPv4 e IPv6 ao mesmo tempo.
- **Túnel**: pacotes IPv6 viajam dentro de pacotes IPv4.

> **Erro comum de segurança.** Configurar o firewall só para IPv4 e esquecer que a máquina também responde por IPv6.

---

## Resumo

- IP entrega por melhor esforço, e o endereço de origem não é verificado.
- CIDR separa rede e host. No encaminhamento, vence o prefixo mais longo.
- IPv6 traz espaço de sobra e precisa da mesma atenção à segurança.

## Exercícios

1. Quantos hosts cabem em um /27?
2. `10.0.0.20/28` e `10.0.0.40/28` estão na mesma sub-rede?
3. A tabela tem `10.0.0.0/8` via A e `10.2.0.0/16` via B. Para onde vai um pacote destinado a `10.2.9.1`?

<details><summary>Respostas</summary>

1. 32 − 2 = 30.
2. Não. Os blocos são de 16: o primeiro está em 16–31 e o segundo em 32–47.
3. Para B. As duas rotas combinam, e vence o prefixo mais longo.
</details>

**Fontes:** Kurose & Ross, cap. 4 e §5.6; Tanenbaum, §5.5 e §5.7.

---

**Navegação:** ← [5. Wi-Fi e redes móveis](05-wifi-e-redes-moveis.md) · [Índice](00-indice.md) · [7. DHCP, ARP/NDP, NAT e ICMP](07-dhcp-arp-nat-e-icmp.md) →
