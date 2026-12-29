# 14. A vida de uma requisição

**Neste capítulo:** nenhum conceito novo. Juntamos os capítulos 1 a 13 em uma única história.
**Pré-requisito:** [capítulo 13](13-http-e-a-web.md) e todos os anteriores.

---

## 14.1 O cenário

A Ana abre o notebook, conecta-se ao Wi-Fi e digita `http://loja.exemplo`.

| Peça | IP | MAC |
|---|---|---|
| Notebook | (ainda nenhum) | `N` |
| Roteador, lado de dentro | 192.168.0.1 | `R` |
| Roteador, lado de fora | 203.0.113.5 | — |
| Resolvedor DNS do provedor | 198.51.100.53 | — |
| Servidor da loja | 192.0.2.80 | — |

Supomos caches vazios e HTTP sem criptografia, para ver cada passo. A versão com TLS está em 14.6.

---

## 14.2 Etapa 1: entrar na rede

**Wi-Fi** (cap. 5): o notebook ouve os *beacons*, autentica-se e se associa ao ponto de acesso.

**DHCP** (cap. 7): sem IP, ele grita para todos.

```
Quadro:  N → FF:FF:FF:FF:FF:FF
Pacote:  0.0.0.0 → 255.255.255.255
UDP:     68 → 67
Dados:   DHCP Discover
```

Ao fim da troca, o notebook tem:

- IP `192.168.0.10/24`
- gateway `192.168.0.1`
- DNS `198.51.100.53`

---

## 14.3 Etapa 2: descobrir o IP da loja

O navegador precisa do IP de `loja.exemplo`, então prepara uma consulta DNS para `198.51.100.53`.

1. **Decisão** (cap. 6): `198.51.100.53` está em `192.168.0.0/24`? Não. O pacote deve ir ao gateway.
2. **ARP** (cap. 4): "quem tem 192.168.0.1?" Resposta: `R`.
3. **Envio**:

```
Quadro:  N → R                              (próximo salto)
Pacote:  192.168.0.10 → 198.51.100.53       (destino final)
UDP:     50500 → 53
Dados:   "A de loja.exemplo?"
```

> Observe os endereços: o **MAC** é do roteador e o **IP** é do servidor DNS. Entender essa linha é entender metade das redes.

4. **NAT** (cap. 7): o roteador troca a origem para `203.0.113.5:40001`.
5. **Roteamento** (cap. 8): dentro do provedor, as tabelas vêm do OSPF.
6. **Resolução** (cap. 12): o resolvedor pergunta à raiz, ao TLD e ao autoritativo.
7. Volta a resposta: `192.0.2.80`. O NAT desfaz a troca.

---

## 14.4 Etapa 3: conectar

**TCP** (cap. 10):

```
192.168.0.10:51000 → 192.0.2.80:80   SYN
192.0.2.80:80 → 192.168.0.10:51000   SYN+ACK
192.168.0.10:51000 → 192.0.2.80:80   ACK
```

- Os pacotes atravessam vários sistemas autônomos, por rotas aprendidas com **BGP**.
- Em cada roteador, o quadro é trocado e o TTL diminui 1.

---

## 14.5 Etapa 4: pedir e receber

**HTTP** (cap. 13):

```http
GET / HTTP/1.1
Host: loja.exemplo
```

- A resposta vem em vários segmentos. A janela cresce por **partida lenta** (cap. 11).
- O navegador monta o DOM, encontra imagens e scripts e faz novos pedidos, reaproveitando a conexão.

---

## 14.6 E com HTTPS?

Entre as etapas 3 e 4 entra o **TLS** (cap. 21), na porta 443:

1. Cliente e servidor combinam chaves.
2. O servidor prova sua identidade com um **certificado**.
3. Todo o HTTP passa a viajar cifrado.

Quem observa ainda vê IPs, portas, volumes, horários e, em geral, o nome do site.

---

## 14.7 Quanto tempo leva?

RTT de 40 ms até a loja e 10 ms até o DNS, com a resposta já no cache do resolvedor:

| Etapa | Tempo |
|---|---|
| DNS | 10 ms |
| TCP | 40 ms |
| TLS 1.3 | 40 ms |
| Pedido e primeiro byte | 40 ms + tempo do servidor |
| **Total** | **130 ms** + servidor |

São três viagens até a loja antes do primeiro byte. Isso explica o valor das CDNs, da reutilização de conexões e do QUIC, que junta TCP e TLS em uma só viagem.

---

## 14.8 Diagnóstico na mesma ordem

Quando "a Internet não funciona", siga as etapas:

| Pergunta | Comando | Se falhar |
|---|---|---|
| Tenho enlace? | `ip link` | Cabo, Wi-Fi |
| Tenho IP? | `ip addr` | DHCP |
| Alcanço o gateway? | `ping 192.168.0.1` | Rede local |
| Alcanço a Internet? | `ping 1.1.1.1` | Provedor, rota |
| O nome resolve? | `dig loja.exemplo` | DNS |
| A porta responde? | `nc -vz loja.exemplo 443` | Firewall, serviço fora do ar |
| A aplicação responde? | `curl -v https://loja.exemplo` | TLS, servidor |

**A primeira resposta "não" aponta a camada do problema.** O capítulo 17 transforma esta tabela em um método completo.

---

## 14.9 A mesma viagem, vista por um atacante

Em cada etapa alguém confiou em algo sem verificar:

| Etapa | Confiança cega | Capítulo |
|---|---|---|
| Wi-Fi | O nome da rede é verdadeiro | 20, 21 |
| DHCP | Quem respondeu é o servidor legítimo | 7, 20 |
| ARP | Quem respondeu é o roteador | 7, 20 |
| DNS | A resposta é autêntica | 12, 20 |
| BGP | O vizinho anuncia a verdade | 8, 20 |
| HTTP | Ninguém lê nem altera no caminho | 21 |
| Aplicação | O usuário envia só o esperado | 25 a 31 |

Esta tabela é o mapa do restante do livro.

---

## Resumo

- Abrir uma página envolve DHCP, ARP, DNS, TCP, TLS e HTTP, apoiados em IP e roteamento.
- MAC indica o próximo salto; IP indica o destino.
- Diagnosticar é percorrer as etapas em ordem.
- Cada etapa tem uma suposição de confiança que pode ser explorada.

## Exercícios

1. `ping 1.1.1.1` funciona, mas nenhum site abre. O que verificar?
2. No segundo acesso à loja, quais etapas podem ser puladas?
3. Desenhe os endereços MAC e IP do pacote SYN em dois pontos: antes e depois do roteador doméstico.

<details><summary>Respostas</summary>

1. O DNS, com `dig`.
2. DHCP, ARP e DNS, por cache. Talvez também TCP e TLS, se a conexão seguir aberta.
3. Antes: MAC N→R, IP 192.168.0.10→192.0.2.80. Depois: MACs do enlace do provedor, IP 203.0.113.5→192.0.2.80, por causa do NAT.
</details>

**Fontes:** estrutura inspirada em Kurose & Ross, §6.7 (*A Day in the Life of a Web Page Request*); McDonald, cap. 2.

---

**Navegação:** ← [13. HTTP e a Web](13-http-e-a-web.md) · [Índice](00-indice.md) · [15. Captura de tráfego](15-captura-de-trafego.md) →
