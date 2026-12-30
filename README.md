# Redes e Cibersegurança

Livro de estudo em português, com 35 capítulos em Markdown. Começa em "o que é uma rede" e termina em como operar, defender e projetar sistemas com risco conhecido. Cada capítulo usa o que o anterior ensinou.

A explicação segue uma história: Ana faz cerâmica, Bob programa, e os dois põem no ar a loja `loja.exemplo`. O livro acompanha a rede da casa, os primeiros clientes (Carla e Davi), as primeiras falhas, os ataques e a mudança para a nuvem. Cada capítulo parte de um problema da loja, explica o mecanismo passo a passo e termina com resumo, exercícios respondidos e o problema seguinte.

**[Comece pelo capítulo 1](docs/01-o-que-e-uma-rede.md)** · [Índice](docs/00-indice.md) · [Glossário](docs/99-glossario.md)

## Para quem é

- Quem está começando em redes ou segurança e quer uma sequência clara.
- Quem desenvolve software e quer entender o que acontece abaixo e ao redor do código.

Não é preciso saber redes nem Linux: o [capítulo 9](docs/09-fundamentos-de-sistemas.md) apresenta terminal, processos, permissões, interfaces, rotas e sockets antes de TCP e UDP. Programação básica ajuda a partir do capítulo 10.

## Conteúdo

### Parte I: Fundamentos

1. [O que é uma rede](docs/01-o-que-e-uma-rede.md)
2. [Desempenho: atraso, perda e vazão](docs/02-desempenho-da-rede.md)
3. [Camadas e encapsulamento](docs/03-camadas-e-encapsulamento.md)

### Parte II: A pilha, de baixo para cima

4. [Camada física, enlace e Ethernet](docs/04-camada-fisica-enlace-e-ethernet.md)
5. [Wi-Fi e redes móveis](docs/05-wifi-e-redes-moveis.md)
6. [IP e endereçamento](docs/06-ip-e-enderecamento.md)
7. [DHCP, ARP/NDP, NAT e ICMP](docs/07-dhcp-arp-nat-e-icmp.md)
8. [Roteamento](docs/08-roteamento.md)
9. [Fundamentos de sistemas](docs/09-fundamentos-de-sistemas.md)
10. [Transporte: UDP e TCP](docs/10-transporte-udp-e-tcp.md)
11. [Congestionamento, filas e QUIC](docs/11-congestionamento-filas-e-quic.md)
12. [DNS](docs/12-dns.md)
13. [HTTP e a Web](docs/13-http-e-a-web.md)
14. [A vida de uma requisição](docs/14-a-vida-de-uma-requisicao.md)

### Parte III: Observar, entender e operar

15. [Captura de tráfego](docs/15-captura-de-trafego.md)
16. [Análise de protocolos](docs/16-analise-de-protocolos.md)
17. [Operação e diagnóstico](docs/17-operacao-e-diagnostico.md)

### Parte IV: Segurança de redes e defesa

18. [Fundamentos de segurança](docs/18-fundamentos-de-seguranca.md)
19. [Criptografia](docs/19-criptografia.md)
20. [Ataques à rede](docs/20-ataques-a-rede.md)
21. [TLS, VPN e Wi-Fi seguro](docs/21-tls-vpn-e-wifi-seguro.md)
22. [Firewalls, detecção e arquitetura de defesa](docs/22-firewalls-e-deteccao.md)
23. [Identidade e endpoints](docs/23-identidade-e-endpoints.md)
24. [Defesa operacional](docs/24-defesa-operacional.md)

### Parte V: Segurança de aplicações

Autenticação (**quem é você**) e autorização (**o que você pode**) são assuntos diferentes e têm capítulos separados. Cada vulnerabilidade é estudada junto com sua mitigação.

25. [Segurança Web: fundamentos](docs/25-seguranca-web-fundamentos.md)
26. [Autenticação e sessões](docs/26-autenticacao-e-sessoes.md)
27. [Autorização e falhas de lógica](docs/27-autorizacao-e-logica.md)
28. [Injeção](docs/28-injecao.md)
29. [Ataques no navegador e na interação com o usuário](docs/29-ataques-no-navegador.md)
30. [Vulnerabilidades de software](docs/30-vulnerabilidades-de-software.md)
31. [Engenharia de segurança](docs/31-engenharia-de-seguranca.md)
32. [Operação segura de aplicações](docs/32-operacao-segura-de-aplicacoes.md)
33. [Gestão de vulnerabilidades e resposta a incidentes](docs/33-gestao-de-vulnerabilidades.md)

### Parte VI: Nuvem, arquitetura e risco

34. [Nuvem e redes híbridas](docs/34-nuvem-e-redes-hibridas.md)
35. [Arquitetura e risco](docs/35-arquitetura-e-risco.md)

## Como estudar

1. Leia em ordem. No fim de cada capítulo há links para o anterior e o próximo.
2. Refaça os exemplos no seu computador. Quando o texto propuser uma pergunta, tente prever a resposta antes de seguir.
3. Responda aos exercícios antes de abrir as respostas.
4. Feche com o projeto final, no capítulo 35.

Com pouco tempo, escolha uma trilha:

| Objetivo | Capítulos |
|---|---|
| Entender e diagnosticar redes | 1 a 17 |
| Segurança de redes | 3, 4, 6, 7, 9, 10, 12, 14 e 18 a 22 |
| Defesa e resposta a incidentes | 9, 15 a 18, 20 e 22 a 24 |
| Segurança para quem desenvolve Web | 9, 13, 18, 19, 21 e 25 a 33 |
| Nuvem e arquitetura | 6 a 10, 17, 18, 22 a 24 e 31 a 35 |

## O que instalar

- Linux, em máquina física ou virtual. Os comandos do livro são para ele.
- Python 3.9 ou mais recente. Os exemplos usam só a biblioteca padrão.
- Wireshark e tcpdump, a partir do capítulo 15.
- As ferramentas de rede usadas nos exemplos. Alguns nomes de pacote variam entre distribuições; no Debian e no Ubuntu:

```bash
sudo apt install iproute2 iputils-ping traceroute mtr-tiny curl dnsutils netcat-openbsd openssl iperf3 iw strace nmap wireshark tcpdump
```

Use o `nmap` somente no laboratório isolado descrito no capítulo 20.

## Uso responsável

As técnicas de ataque aparecem para que você entenda e construa defesas. Teste somente em sistemas seus ou com autorização por escrito. O [capítulo 18](docs/18-fundamentos-de-seguranca.md) indica laboratórios legais para praticar.

## Fontes

O texto é uma síntese com redação própria e complementos atuais, não uma tradução nem um substituto dos livros:

- Kurose e Ross, *Computer Networking: A Top-Down Approach*, 8ª ed.
- Tanenbaum, Feamster e Wetherall, *Redes de Computadores*, 6ª ed.
- James Forshaw, *Attacking Network Protocols*
- Malcolm McDonald, *Web Security for Developers*
- Dafydd Stuttard e Marcus Pinto, *The Web Application Hacker's Handbook*, 2ª ed.

Cada capítulo termina com as seções de origem, para quem quiser se aprofundar, e indica o que não vem dos livros e foi complementado.
