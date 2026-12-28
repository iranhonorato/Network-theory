# Redes e Cibersegurança: do bit à defesa

Um livro de estudo em 26 capítulos curtos. Cada capítulo usa o que foi ensinado no anterior, então **leia em ordem**.

---

## Como estudar

1. Leia os tópicos do capítulo.
2. Refaça os exemplos no seu computador.
3. Responda aos exercícios antes de abrir as respostas.
4. Se um termo escapar, consulte o [glossário](99-glossario.md).

**Exemplo que acompanha o livro:** a rede doméstica da Ana e o site `loja.exemplo`.

**Requisitos:** um computador com Linux (ou máquina virtual), Python 3.9 ou mais recente e, a partir do capítulo 13, o Wireshark. Não é preciso saber redes; programação básica ajuda a partir do capítulo 8.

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
7. [Roteamento](07-roteamento.md)
8. [Transporte: UDP e TCP](08-transporte-udp-e-tcp.md)
9. [Congestionamento, filas e QUIC](09-congestionamento-filas-e-quic.md)
10. [DNS](10-dns.md)
11. [HTTP e a Web](11-http-e-a-web.md)
12. [A vida de uma requisição](12-a-vida-de-uma-requisicao.md) (revisão geral)

### Parte III: Observar e entender o tráfego

13. [Captura de tráfego](13-captura-de-trafego.md)
14. [Análise de protocolos](14-analise-de-protocolos.md)

### Parte IV: Segurança de redes

15. [Fundamentos de segurança](15-fundamentos-de-seguranca.md)
16. [Ataques à rede](16-ataques-a-rede.md)
17. [Criptografia](17-criptografia.md)
18. [TLS, VPN e Wi-Fi seguro](18-tls-vpn-e-wifi-seguro.md)
19. [Firewalls, detecção e arquitetura de defesa](19-firewalls-e-deteccao.md)

### Parte V: Segurança de aplicações

20. [Segurança Web: fundamentos](20-seguranca-web-fundamentos.md)
21. [Autenticação e sessões](21-autenticacao-e-sessoes.md)
22. [Autorização e falhas de lógica](22-autorizacao-e-logica.md)
23. [Injeção](23-injecao.md)
24. [Ataques ao usuário: XSS, CSRF e afins](24-ataques-ao-usuario.md)
25. [Vulnerabilidades de software](25-vulnerabilidades-de-software.md)
26. [Operação segura e metodologia](26-operacao-segura-e-metodologia.md)

[Glossário](99-glossario.md)

---

## Uso responsável

As técnicas de ataque estão aqui para que você entenda e construa defesas. Teste **somente** em sistemas seus ou com autorização por escrito. O capítulo 15 indica laboratórios legais.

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
