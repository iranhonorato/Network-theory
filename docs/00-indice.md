# Redes e Cibersegurança: do bit à defesa

Um livro de estudo em 35 capítulos. Cada capítulo usa o que foi ensinado no anterior, então **leia em ordem**.

---

## Como estudar

1. Leia o capítulo e tente prever o que vem quando o texto fizer uma pergunta.
2. Refaça os exemplos no seu computador.
3. Responda aos exercícios antes de abrir as respostas.
4. Se um termo escapar, consulte o [glossário](99-glossario.md).

**A história que acompanha o livro:** Ana faz cerâmica e abre uma loja on-line, `loja.exemplo`, com Bob, que programa. Carla e Davi são clientes.

| Parte | O que acontece | O que se aprende |
|---|---|---|
| I | Ana abre o site em casa, e ele fica lento | Peças, desempenho e camadas |
| II | Seguimos os dados, do cabo à página | Como cada protocolo funciona |
| III | Chegam as primeiras reclamações | Observar e diagnosticar |
| IV | Alguém tenta entrar | Entender ataques e montar defesas |
| V | Um vaso é vendido por um real | Construir aplicações seguras |
| VI | A loja vai para a nuvem | Decidir com recursos limitados |

Endereços que se repetem: notebook `192.168.0.10`, roteador `192.168.0.1`, IP público da casa `203.0.113.5`, loja `192.0.2.80`.

**Requisitos:** um computador com Linux (ou máquina virtual), Python 3.9 ou mais recente e, a partir do capítulo 15, o Wireshark. O [README](../README.md) lista as demais ferramentas. Não é preciso saber redes nem Linux: o capítulo 9 traz os fundamentos de sistemas necessários. Programação básica ajuda a partir do capítulo 10.

---

## Sumário

### Parte I: Fundamentos

1. [O que é uma rede](01-o-que-e-uma-rede.md)
2. [Desempenho: atraso, perda e vazão](02-desempenho-da-rede.md)
3. [Camadas e encapsulamento](03-camadas-e-encapsulamento.md)

### Parte II: A pilha, de baixo para cima

4. [Camada física, enlace e Ethernet](04-camada-fisica-enlace-e-ethernet.md)
5. [Wi-Fi e redes móveis](05-wifi-e-redes-moveis.md)
6. [IP e endereçamento](06-ip-e-enderecamento.md)
7. [DHCP, ARP/NDP, NAT e ICMP](07-dhcp-arp-nat-e-icmp.md)
8. [Roteamento](08-roteamento.md)
9. [Fundamentos de sistemas](09-fundamentos-de-sistemas.md)
10. [Transporte: UDP e TCP](10-transporte-udp-e-tcp.md)
11. [Congestionamento, filas e QUIC](11-congestionamento-filas-e-quic.md)
12. [DNS](12-dns.md)
13. [HTTP e a Web](13-http-e-a-web.md)
14. [A vida de uma requisição](14-a-vida-de-uma-requisicao.md) (revisão geral)

### Parte III: Observar, entender e operar

15. [Captura de tráfego](15-captura-de-trafego.md)
16. [Análise de protocolos](16-analise-de-protocolos.md)
17. [Operação e diagnóstico](17-operacao-e-diagnostico.md)

### Parte IV: Segurança de redes e defesa

18. [Fundamentos de segurança](18-fundamentos-de-seguranca.md)
19. [Criptografia](19-criptografia.md)
20. [Ataques à rede](20-ataques-a-rede.md)
21. [TLS, VPN e Wi-Fi seguro](21-tls-vpn-e-wifi-seguro.md)
22. [Firewalls, detecção e arquitetura de defesa](22-firewalls-e-deteccao.md)
23. [Identidade e endpoints](23-identidade-e-endpoints.md)
24. [Defesa operacional](24-defesa-operacional.md)

### Parte V: Segurança de aplicações

Autenticação (**quem é você**) e autorização (**o que você pode**) são assuntos diferentes e têm capítulos separados. Cada vulnerabilidade é estudada junto com sua mitigação.

25. [Segurança Web: fundamentos](25-seguranca-web-fundamentos.md)
26. [Autenticação e sessões](26-autenticacao-e-sessoes.md)
27. [Autorização e falhas de lógica](27-autorizacao-e-logica.md)
28. [Injeção](28-injecao.md)
29. [Ataques no navegador e na interação com o usuário](29-ataques-no-navegador.md)
30. [Vulnerabilidades de software](30-vulnerabilidades-de-software.md)
31. [Engenharia de segurança](31-engenharia-de-seguranca.md)
32. [Operação segura de aplicações](32-operacao-segura-de-aplicacoes.md)
33. [Gestão de vulnerabilidades e resposta a incidentes](33-gestao-de-vulnerabilidades.md)

### Parte VI: Nuvem, arquitetura e risco

34. [Nuvem e redes híbridas](34-nuvem-e-redes-hibridas.md)
35. [Arquitetura e risco](35-arquitetura-e-risco.md)

[Glossário](99-glossario.md)

---

## Uso responsável

As técnicas de ataque estão aqui para que você entenda e construa defesas. Teste **somente** em sistemas seus ou com autorização por escrito. O capítulo 18 indica laboratórios legais.

---

## Livros de base

| Citado como | Obra |
|---|---|
| **Kurose & Ross** | *Computer Networking: A Top-Down Approach*, 8ª ed. |
| **Tanenbaum** | Tanenbaum, Feamster e Wetherall, *Redes de Computadores*, 6ª ed. |
| **Forshaw** | *Attacking Network Protocols* |
| **McDonald** | *Web Security for Developers* |
| **Stuttard & Pinto** | *The Web Application Hacker's Handbook*, 2ª ed. |

- Este material é uma **síntese com redação própria**, não uma tradução. Ao fim de cada capítulo há as seções de origem, para aprofundamento.
- Alguns livros têm mais de dez anos. Onde a prática mudou (TLS 1.3, WPA3, passkeys, HTTP/3), o texto traz a recomendação atual e avisa, nas fontes, o que foi complementado.
