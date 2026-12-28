# Redes e Cibersegurança: do bit à defesa

Livro de estudo em português, com 26 capítulos curtos em Markdown. Começa em "o que é uma rede" e termina em como avaliar e proteger uma aplicação. Cada capítulo usa o que o anterior ensinou.

**[Comece pelo capítulo 1](docs/01-o-que-e-uma-rede.md)** · [Índice](docs/00-indice.md) · [Glossário](docs/99-glossario.md)

## Para quem é

- Quem está começando em redes ou segurança e quer uma sequência clara.
- Quem desenvolve software e quer entender o que acontece abaixo e ao redor do código.

Não é preciso saber redes. Programação básica ajuda a partir do capítulo 8.

## Conteúdo

### Parte I: Fundamentos

1. [O que é uma rede](docs/01-o-que-e-uma-rede.md)
2. [Desempenho: atraso, perda e vazão](docs/02-desempenho-da-rede.md)
3. [Camadas e encapsulamento](docs/03-camadas-e-encapsulamento.md)

### Parte II: A pilha, de baixo para cima

4. [Camada física, enlace e Ethernet](docs/04-camada-fisica-enlace-e-ethernet.md)
5. [Wi-Fi e redes móveis](docs/05-wifi-e-redes-moveis.md)
6. [IP e endereçamento](docs/06-ip-e-enderecamento.md)
7. [Roteamento](docs/07-roteamento.md)
8. [Transporte: UDP e TCP](docs/08-transporte-udp-e-tcp.md)
9. [Congestionamento, filas e QUIC](docs/09-congestionamento-filas-e-quic.md)
10. [DNS](docs/10-dns.md)
11. [HTTP e a Web](docs/11-http-e-a-web.md)
12. [A vida de uma requisição](docs/12-a-vida-de-uma-requisicao.md)

### Parte III: Observar e entender o tráfego

13. [Captura de tráfego](docs/13-captura-de-trafego.md)
14. [Análise de protocolos](docs/14-analise-de-protocolos.md)

### Parte IV: Segurança de redes

15. [Fundamentos de segurança](docs/15-fundamentos-de-seguranca.md)
16. [Ataques à rede](docs/16-ataques-a-rede.md)
17. [Criptografia](docs/17-criptografia.md)
18. [TLS, VPN e Wi-Fi seguro](docs/18-tls-vpn-e-wifi-seguro.md)
19. [Firewalls, detecção e arquitetura de defesa](docs/19-firewalls-e-deteccao.md)

### Parte V: Segurança de aplicações

20. [Segurança Web: fundamentos](docs/20-seguranca-web-fundamentos.md)
21. [Autenticação e sessões](docs/21-autenticacao-e-sessoes.md)
22. [Autorização e falhas de lógica](docs/22-autorizacao-e-logica.md)
23. [Injeção](docs/23-injecao.md)
24. [Ataques ao usuário: XSS, CSRF e afins](docs/24-ataques-ao-usuario.md)
25. [Vulnerabilidades de software](docs/25-vulnerabilidades-de-software.md)
26. [Operação segura e metodologia](docs/26-operacao-segura-e-metodologia.md)

## Como estudar

1. Leia em ordem. No fim de cada capítulo há links para o anterior e o próximo.
2. Refaça os exemplos no seu computador.
3. Responda aos exercícios antes de abrir as respostas.
4. Feche com o projeto final, no capítulo 26.

Com pouco tempo, escolha uma trilha:

| Objetivo | Capítulos |
|---|---|
| Entender e diagnosticar redes | 1 a 13 |
| Segurança de redes | 3, 4, 6, 8, 10, 12 e 15 a 19 |
| Segurança para quem desenvolve Web | 11, 15, 17, 18 e 20 a 26 |

## O que instalar

- Linux, em máquina física ou virtual. Os comandos do livro são para ele.
- Python 3.9 ou mais recente. Os exemplos usam só a biblioteca padrão.
- Wireshark, a partir do capítulo 13.

## Uso responsável

As técnicas de ataque aparecem para que você entenda e construa defesas. Teste somente em sistemas seus ou com autorização por escrito. O [capítulo 15](docs/15-fundamentos-de-seguranca.md) indica laboratórios legais para praticar.

## Fontes

O texto é uma síntese com redação própria e complementos atuais, não uma tradução nem um substituto dos livros:

- Kurose e Ross, *Computer Networking: A Top-Down Approach*, 8ª ed.
- Tanenbaum, Feamster e Wetherall, *Redes de Computadores*, 6ª ed.
- James Forshaw, *Attacking Network Protocols*
- Malcolm McDonald, *Web Security for Developers*
- Dafydd Stuttard e Marcus Pinto, *The Web Application Hacker's Handbook*, 2ª ed.

Cada capítulo termina com as seções de origem, para quem quiser se aprofundar.
