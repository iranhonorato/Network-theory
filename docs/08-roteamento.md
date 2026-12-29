# 8. Roteamento

**Neste capítulo:** como os roteadores descobrem os caminhos sem que ninguém os configure um a um.
**Pré-requisito:** [capítulo 7](07-dhcp-arp-nat-e-icmp.md). No [capítulo 6](06-ip-e-enderecamento.md), a tabela de encaminhamento já estava pronta. Agora vemos **quem a preenche**.

---

## 8.1 A rede como um grafo

- Roteadores são **nós**, enlaces são **arestas** e cada enlace tem um **custo**.
- O custo pode representar atraso, preço ou o inverso da capacidade.
- Objetivo: achar o caminho de menor custo total.

```
      2
  A ----- B
  |       |
 5|       |1
  |       |
  C ----- D
      1
```

De A até C: direto custa 5; por B e D custa 2 + 1 + 1 = **4**. O caminho com mais saltos é melhor.

---

## 8.2 Estado de enlace: todos com o mapa

1. Cada roteador mede o custo até os vizinhos.
2. Anuncia essa informação a **todos** da rede (*flooding*).
3. Todos montam o **mesmo mapa** e rodam o **algoritmo de Dijkstra**.

### Dijkstra a partir de A

| Passo | Confirmados | B | D | C |
|---|---|---|---|---|
| 0 | A | **2** | ∞ | 5 |
| 1 | A, B | 2 | **3** (via B) | 5 |
| 2 | A, B, D | 2 | 3 | **4** (via D) |

A cada passo, confirma-se o nó mais próximo ainda não confirmado e atualizam-se os vizinhos dele.

---

## 8.3 Vetor de distância: perguntar aos vizinhos

- Cada roteador conhece só os vizinhos e a tabela que eles anunciam.
- Regra de **Bellman-Ford**: "minha distância até X é a menor soma entre o custo até um vizinho e a distância **dele** até X".

> É como pedir informação na estrada. Você não tem o mapa, mas sabe que "por ali faltam 30 km".

### O problema da contagem ao infinito

- Boa notícia se espalha depressa; má notícia, devagar.
- Se o enlace até X cai, A pode acreditar em uma rota de B que passava **pelo próprio A**. Os dois ficam aumentando a distância aos poucos.
- Medida parcial: *poisoned reverse*, em que B anuncia a A distância infinita para rotas que passam por A.

| | Estado de enlace | Vetor de distância |
|---|---|---|
| Conhecimento | Mapa completo | Só vizinhos |
| Mensagens | Para todos | Para vizinhos |
| Convergência | Rápida | Pode ser lenta |
| Roteador com erro | Afeta mais as próprias rotas | O erro se espalha |
| Exemplo | OSPF | RIP |

---

## 8.4 Sistemas autônomos

- A Internet é grande demais, e cada organização quer decidir as próprias regras.
- **Sistema autônomo (AS)**: conjunto de redes sob uma mesma administração, com um número (ASN).
- Dois níveis:
  - **dentro** do AS: OSPF, IS-IS. Busca o caminho mais **eficiente**;
  - **entre** ASs: BGP. Busca o caminho mais **conveniente**, seguindo a política.

### OSPF

- Usa estado de enlace e Dijkstra.
- Divide redes grandes em **áreas** para reduzir mensagens.
- Permite autenticar as mensagens entre roteadores.

---

## 8.5 BGP: a cola da Internet

Cada AS anuncia aos vizinhos: "eu alcanço este prefixo, por este caminho".

```
Prefixo: 203.0.113.0/24
AS-PATH: 64500 64496 64511
```

- O **AS-PATH** lista os ASs atravessados. Se um AS se vê na lista, descarta o anúncio e evita laços.

### Como se escolhe a rota (simplificado)

1. Preferência local, que é a **política**: por exemplo, "prefira o vizinho gratuito".
2. AS-PATH mais curto.
3. Saída mais próxima (*batata quente*): livrar-se do pacote o quanto antes.
4. Critérios de desempate.

- O dinheiro pesa: um cliente não aceita transportar tráfego entre dois provedores seus.

### Anycast

- O mesmo IP é anunciado de vários lugares. O BGP leva cada usuário a um local próximo **em termos de rotas**.
- Usado por DNS e CDNs, e ajuda a dividir o impacto de ataques de volume.

### A fragilidade do BGP

- Por projeto, um AS **acredita** no que o vizinho anuncia.
- **Sequestro de prefixo**: um AS anuncia um bloco alheio e atrai o tráfego. Pode ser ataque ou erro de digitação.
- Como vence o prefixo mais longo, anunciar um `/24` dentro do `/16` da vítima costuma bastar.
- Exemplo real: em 2008, um provedor do Paquistão tentou bloquear o YouTube no país e acabou desviando o tráfego do mundo todo.
- Defesas:
  - **filtros** nos anúncios de clientes;
  - **RPKI**, registros assinados que dizem qual AS pode originar cada prefixo.

---

## 8.6 SDN: separar o cérebro dos músculos

- **Tradicional**: cada roteador calcula as próprias rotas.
- **SDN** (*redes definidas por software*): um **controlador** central calcula e programa os equipamentos.

```
[aplicações: rotas, balanceamento, firewall]
                 |
           [controlador]
          /      |      \
      switch  switch  switch
```

- Os equipamentos seguem regras **combinação + ação**:

| Combinação | Ação |
|---|---|
| destino 10.1.0.0/16 | enviar pela porta 3 |
| porta TCP 23 | descartar |
| origem 10.2.0.0/16 | enviar ao balanceador |

- A mesma abstração descreve roteador, switch, firewall e NAT.
- **Risco:** o controlador vira um alvo valioso e precisa de forte proteção e redundância.

---

## 8.7 Gerência de rede

- **SNMP**: consulta contadores e recebe alertas dos equipamentos. Use a **versão 3**; as versões 1 e 2c não cifram nada.
- **NETCONF/YANG**: configuração estruturada e automatizável.

---

## Resumo

- Estado de enlace: mapa completo e Dijkstra. Vetor de distância: informação dos vizinhos.
- OSPF atua dentro de um AS; BGP, entre ASs, guiado por política.
- O BGP confia nos vizinhos, o que permite sequestros de rota.
- A SDN centraliza as decisões e programa os equipamentos.

## Exercícios

1. No grafo de 8.1, o enlace B–D passa a custar 10. Qual é o melhor caminho de A a D?
2. Por que o BGP não usa simplesmente o caminho mais rápido?
3. Um atacante anuncia `203.0.113.0/25` e a vítima anuncia `203.0.113.0/24`. Para onde vai o tráfego de `203.0.113.9`?

<details><summary>Respostas</summary>

1. A–C–D, custo 6. O caminho por B custaria 12.
2. Porque os ASs têm interesses comerciais e não revelam seus custos internos.
3. Para o atacante, pela regra do prefixo mais longo. Na prática, muitos provedores filtram prefixos menores que /24.
</details>

**Fontes:** Kurose & Ross, §4.4 e cap. 5; Tanenbaum, §5.2, §5.6 e §5.7.6–5.7.7. O caso do YouTube e a RPKI complementam os livros.

---

**Navegação:** ← [7. DHCP, ARP/NDP, NAT e ICMP](07-dhcp-arp-nat-e-icmp.md) · [Índice](00-indice.md) · [9. Fundamentos de sistemas](09-fundamentos-de-sistemas.md) →
