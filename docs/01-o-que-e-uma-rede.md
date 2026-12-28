# 1. O que é uma rede

**Neste capítulo:** as peças que formam a Internet, a ideia de protocolo e por que os dados viajam em pacotes.
**Pré-requisito:** nenhum. O livro começa aqui.

---

## 1.1 Duas formas de enxergar a Internet

### Pelas peças

- **Hosts** (ou *sistemas finais*): os aparelhos nas pontas. Notebook, celular, TV, servidor, câmera.
- **Enlaces**: o que liga um aparelho a outro. Cabo de cobre, fibra óptica, ondas de rádio.
- **Comutadores de pacotes**: aparelhos no meio do caminho que recebem dados por um enlace e os encaminham por outro. Os dois tipos principais são:
  - **switch**, que encaminha dentro de uma rede local;
  - **roteador**, que encaminha entre redes diferentes.
- **ISP** (provedor de acesso): a empresa cuja rede liga você ao resto da Internet.

### Pelo serviço

- A Internet também é uma **plataforma para aplicações distribuídas**: programas em máquinas diferentes que trocam mensagens.
- O programa não precisa saber quantos roteadores existem no caminho. Ele entrega os dados ao sistema operacional e indica o destino.

> **Analogia dos correios.** Você escreve a carta, põe o endereço e deixa na caixa. Caminhões, centros de triagem e rotas existem, mas você não precisa conhecê-los para usar o serviço.

---

## 1.2 O que é um protocolo

Um **protocolo** é um acordo que define:

1. o **formato** das mensagens;
2. a **ordem** em que são trocadas;
3. as **ações** tomadas ao enviar, ao receber ou quando algo esperado não acontece.

### Exemplo: pedir as horas

```
Pessoa A                    Pessoa B
   | ------ "Oi" ----------->  |
   | <----- "Oi" ------------  |
   | -- "Que horas são?" --->  |
   | <----- "14h" -----------  |
```

- Se B responder "não me incomode", A desiste. Se B não responder, A talvez repita.
- Protocolos de rede fazem o mesmo, mas cada caso precisa estar **escrito**, porque computadores não improvisam.

> **Guarde esta ideia.** Boa parte da segurança nasce aqui: um ataque muitas vezes consiste em enviar algo que o protocolo não previu, ou que o programa supôs que ninguém enviaria.

### Quem define os protocolos

- **IETF**: protocolos da Internet, publicados em documentos chamados **RFC**.
- **IEEE**: Ethernet (802.3) e Wi-Fi (802.11).
- **W3C** e **WHATWG**: tecnologias da Web, como HTML.

---

## 1.3 A borda da rede

### Cliente e servidor

- **Cliente**: inicia a conversa e pede algo.
- **Servidor**: fica à espera e responde.
- São **papéis**, não tipos de máquina. Um notebook pode ser servidor.
- No modelo **P2P** (*peer-to-peer*), cada participante faz os dois papéis. Exemplo: BitTorrent.

### Redes de acesso

É o trecho que liga você ao primeiro roteador do provedor.

| Tecnologia | Meio | Característica |
|---|---|---|
| Fibra (FTTH) | Fibra óptica | Alta taxa, pouca interferência |
| Cabo (HFC/DOCSIS) | Fibra + coaxial | Capacidade dividida entre vizinhos |
| DSL | Par telefônico | A taxa cai com a distância até a central |
| 4G/5G | Rádio | Mobilidade; capacidade dividida na célula |
| Satélite | Rádio | Cobertura ampla; atraso alto se geoestacionário |

### A rede da Ana

Usaremos a mesma casa ao longo de todo o livro:

```
[notebook da Ana] ~~Wi-Fi~~ [roteador doméstico] ==fibra== [provedor] ==== Internet ==== [loja.exemplo]
[TV] -----------cabo------------^
```

O "roteador doméstico" reúne várias funções numa caixa só: roteador, switch, ponto de acesso Wi-Fi e firewall. Vamos separá-las capítulo a capítulo.

---

## 1.4 O núcleo da rede: dois jeitos de transportar

### Comutação de circuitos

- Reserva um caminho **antes** da conversa, como na telefonia antiga.
- **Vantagem:** capacidade garantida.
- **Desvantagem:** a reserva fica parada quando ninguém fala.

### Comutação de pacotes

- A mensagem é dividida em **pacotes**. Cada um leva o endereço de destino.
- Nada é reservado: os pacotes de todos dividem os mesmos enlaces.
- Cada roteador recebe o pacote **inteiro** antes de repassá-lo (*armazena e encaminha*).
- **Vantagem:** aproveita bem os enlaces.
- **Desvantagem:** se chegarem pacotes demais, formam-se filas e pode haver descarte.

### Exemplo numérico

Um enlace de 1 Mbps. Cada usuário precisa de 100 kbps quando ativo, mas só está ativo 10% do tempo.

- **Circuitos:** 1.000 ÷ 100 = **10 usuários**, no máximo.
- **Pacotes:** com **35 usuários**, a chance de mais de 10 estarem ativos juntos é de cerca de 0,0004. Quase sempre todos são bem atendidos.

O nome disso é **multiplexação estatística**: contar com o fato de que nem todos usam ao mesmo tempo. A Internet escolheu os pacotes.

---

## 1.5 Uma rede de redes

- Nenhuma empresa é dona da Internet. Ela é a ligação de milhares de redes independentes.
- **Provedores de acesso** pagam a **provedores maiores** (trânsito) para alcançar o resto do mundo.
- Os maiores, chamados **Tier 1**, trocam tráfego entre si sem pagar.
- **Peering**: duas redes se ligam diretamente para não pagar a um intermediário.
- **IXP** (*ponto de troca de tráfego*): lugar onde muitas redes se encontram. No Brasil, o principal é o **IX.br**.
- **Redes de conteúdo** (Google, Netflix) constroem redes próprias e se aproximam dos provedores.

---

## Resumo

- A Internet liga hosts por enlaces, switches e roteadores.
- Protocolo = formato + ordem + ações.
- Pacotes compartilham a capacidade. O preço é a possibilidade de fila e perda.
- A Internet é uma rede de redes, unidas por acordos técnicos e comerciais.

## Exercícios

1. O notebook da Ana hospeda um jogo e um amigo se conecta a ele. Quem é o cliente?
2. Por que a comutação de pacotes atende mais gente com o mesmo enlace?
3. Cite uma situação em que reservar um circuito seria melhor.

<details><summary>Respostas</summary>

1. O amigo, que iniciou a conexão. O notebook é o servidor.
2. Porque os momentos de silêncio de uns são usados por outros.
3. Quando a taxa precisa ser constante e garantida, como em uma cirurgia remota.
</details>

**Fontes:** Kurose & Ross, §1.1–1.3; Tanenbaum, §1.1–1.4 e §1.7.

---

**Navegação:** [Índice](00-indice.md) · [2. Desempenho: atraso, perda e vazão](02-desempenho-da-rede.md) →
