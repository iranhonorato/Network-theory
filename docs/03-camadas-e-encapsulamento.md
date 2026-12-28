# 3. Camadas e encapsulamento

**Neste capítulo:** como a complexidade da rede é dividida em partes que se encaixam.
**Pré-requisito:** [capítulo 2](02-desempenho-da-rede.md). Já sabemos o que acontece com um pacote; falta saber **o que há dentro dele**.

---

## 3.1 Por que dividir em camadas

- Uma rede precisa resolver muitos problemas: sinais elétricos, endereços, perdas, formato de páginas.
- Cada **camada** resolve um grupo de problemas e **oferece um serviço** à camada de cima.
- Trocar o cabo pelo Wi-Fi não exige reescrever o navegador, porque só muda a camada de baixo.

> **Analogia da viagem de avião.** Passagem, bagagem, portão e voo são etapas separadas. Quem despacha a mala não precisa saber pilotar.

### Serviço, interface e protocolo

- **Serviço**: o que a camada faz pela de cima ("entrego dados em ordem").
- **Interface**: como se pede o serviço (por exemplo, um *socket*).
- **Protocolo**: como a camada conversa com a camada **igual** na outra máquina.

---

## 3.2 Os modelos

### TCP/IP, o que a Internet usa

| Camada | Pergunta que responde | Exemplos | Unidade |
|---|---|---|---|
| **5 Aplicação** | O que quero dizer? | HTTP, DNS, SMTP | mensagem |
| **4 Transporte** | Para qual programa? Com garantia? | TCP, UDP | segmento |
| **3 Rede** | Para qual máquina, por qual caminho? | IP, ICMP | datagrama (pacote) |
| **2 Enlace** | Como chego ao **próximo** aparelho? | Ethernet, Wi-Fi | quadro |
| **1 Física** | Como um bit vira sinal? | cobre, fibra, rádio | bit |

### OSI, a referência teórica

- Tem **7 camadas**: física, enlace, rede, transporte, **sessão**, **apresentação** e aplicação.
- Na Internet, sessão e apresentação ficam a cargo da própria aplicação.
- Os números do OSI continuam no vocabulário. "Firewall de camada 7" examina a aplicação; "switch de camada 2" trabalha com quadros.

---

## 3.3 Encapsulamento

Ao enviar, cada camada acrescenta seu **cabeçalho** ao que recebeu da camada de cima.

```
Aplicação                          [ GET /index.html ]
Transporte                  [ TCP | GET /index.html ]
Rede                   [ IP | TCP | GET /index.html ]
Enlace      [ Ethernet | IP | TCP | GET /index.html | CRC ]
```

- Para cada camada, o que vem de cima é só **carga útil** (*payload*). Ela não precisa entender.
- No destino, ocorre o inverso: cada camada lê e remove o seu cabeçalho.

> É uma carta em um envelope, dentro de um malote, dentro de um caminhão. Cada etapa lê apenas a própria etiqueta.

### Quem lê o quê no caminho

- **Switch**: lê até a camada 2.
- **Roteador**: lê até a camada 3. Remove o quadro que chegou e cria **outro** para o próximo enlace.
- **Host**: lê todas.

Consequência importante:

- Os endereços de **rede** (IP) valem de ponta a ponta. A exceção é o NAT, no capítulo 6.
- Os endereços de **enlace** (MAC) mudam **a cada salto**.

### Um protocolo dentro de outro

- As camadas podem se empilhar de modos incomuns. Uma **VPN** põe um pacote IP inteiro dentro de outro (capítulo 18).
- O mesmo truque serve a programas maliciosos: comandos podem viajar disfarçados em pedidos HTTP comuns (capítulo 14).

---

## 3.4 O custo dos cabeçalhos

Em um pacote típico de 1.500 bytes sobre Ethernet:

- 20 bytes de IP + 20 de TCP = 40. Sobram **1.460 bytes** de dados.
- Em mensagens de 1 byte, os mesmos 40 bytes são quase tudo. Muitas mensagens minúsculas desperdiçam a rede.

---

## 3.5 O princípio fim a fim

- O núcleo da Internet é simples: tenta entregar pacotes, sem garantir nada (**melhor esforço**).
- A inteligência (confiabilidade, criptografia) fica nas **pontas**.
- **Ganho:** criar uma aplicação nova não exige permissão nem mudanças nos roteadores.
- **Custo:** os protocolos originais supunham participantes confiáveis. Não havia verificação de identidade nem sigilo. Os capítulos 15 a 19 tratam dessa herança.

---

## Resumo

- Camadas separam problemas e permitem trocar partes sem refazer o todo.
- Encapsular é acrescentar um cabeçalho por camada.
- IP identifica as pontas; MAC identifica o próximo salto.
- O núcleo é simples e as pontas são inteligentes.

## Exercícios

1. Em qual camada está cada item: CRC, número de porta, endereço IP, `GET /`?
2. Um pacote passa por 3 roteadores. Quantos quadros diferentes o transportam?
3. Por que um switch de camada 2 não consegue bloquear um site específico?

<details><summary>Respostas</summary>

1. Enlace, transporte, rede e aplicação.
2. Quatro, um por enlace.
3. Porque só lê o cabeçalho do quadro. O nome do site está em camadas acima.
</details>

**Fontes:** Kurose & Ross, §1.5; Tanenbaum, §1.5–1.6; Forshaw, cap. 1.

---

**Navegação:** ← [2. Desempenho: atraso, perda e vazão](02-desempenho-da-rede.md) · [Índice](00-indice.md) · [4. Camada física, enlace e Ethernet](04-camada-fisica-enlace-e-ethernet.md) →
