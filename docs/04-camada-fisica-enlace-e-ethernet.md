# 4. Camada física, enlace e Ethernet

**Neste capítulo:** como os bits viram sinais e como um quadro chega ao aparelho **vizinho**.
**Pré-requisito:** [capítulo 3](03-camadas-e-encapsulamento.md). Vamos subir a pilha, começando pelas duas camadas de baixo.

---

## 4.1 Camada física: do bit ao sinal

### Meios de transmissão

- **Par trançado** (cabo de rede): fios de cobre torcidos aos pares para reduzir interferência. Em redes locais, o limite usual é de 100 m.
- **Coaxial**: cobre com blindagem. Comum em TV a cabo.
- **Fibra óptica**: pulsos de luz. Alta taxa, longas distâncias, imune a interferência elétrica.
- **Rádio**: sem fio. O sinal enfraquece com a distância e com as paredes.

### O limite de um canal

- **Banda do canal** (em Hz): a faixa de frequências usada.
- **Relação sinal-ruído**: quanto o sinal se destaca do ruído.
- O **limite de Shannon** combina os dois:

```
taxa máxima = B × log2(1 + S/N)
```

- Na prática, há dois caminhos para mais velocidade: usar uma **faixa mais larga** ou obter um **sinal mais limpo**. É por isso que aproximar-se do roteador acelera o Wi-Fi.

### Multiplexação: dividir o meio

- **FDM**: cada um em uma frequência, como estações de rádio.
- **TDM**: cada um em um momento.
- **WDM**: várias cores de luz na mesma fibra.
- **CDM**: todos juntos, separados por códigos matemáticos.

---

## 4.2 O que a camada de enlace faz

1. **Enquadramento**: marca onde começa e termina cada quadro.
2. **Endereçamento** local, com endereços MAC.
3. **Detecção de erros**.
4. **Controle de acesso** ao meio, quando ele é compartilhado.

Ela é implementada principalmente na **placa de rede** (NIC).

---

## 4.3 Detecção de erros

- **Paridade**: um bit extra torna par a quantidade de 1s.
  - `1011` tem três 1s, então se envia `10111`.
  - Se **um** bit mudar, o receptor percebe. Se mudarem dois, não.
- **Checksum**: soma dos dados. Usado em IP, TCP e UDP.
- **CRC**: resto de uma divisão polinomial. Detecta bem erros em sequência. Usado em Ethernet e Wi-Fi.

> **Atenção.** Esses códigos protegem contra **acidentes**, não contra **ataques**. Quem altera o quadro pode recalcular o CRC. Contra adulteração proposital usamos MACs criptográficos (capítulo 19).

---

## 4.4 Quem fala agora? Acesso múltiplo

Quando vários aparelhos dividem o meio e falam juntos, há **colisão**. Existem três estratégias:

- **Dividir o canal** (TDM, FDM): justo, mas desperdiça quando poucos usam.
- **Revezar** (passagem de ficha, varredura): organizado, mas depende de um coordenador ou da ficha.
- **Acesso aleatório**: transmitir quando quiser e tratar as colisões.

### Evolução do acesso aleatório

- **ALOHA**: fala a qualquer momento. Aproveita no máximo 18% do canal.
- **Slotted ALOHA**: fala só no início de intervalos. Chega a 37%.
- **CSMA**: escuta antes de falar.
- **CSMA/CD**: escuta e, se detectar colisão, para na hora. Era o método da Ethernet clássica.
- **Recuo exponencial**: após cada colisão, sorteia uma espera em um intervalo que dobra. Quanto mais disputa, mais se espera.

> Funciona como uma conversa educada: ouça antes; se dois falarem juntos, ambos param e esperam um tempo aleatório.

---

## 4.5 Ethernet

### O quadro

```
| Preâmbulo | MAC destino | MAC origem | Tipo | Dados (46–1500) | CRC |
|     8     |      6      |     6      |  2   |                 |  4  |   (bytes)
```

- **Tipo** indica o conteúdo: `0x0800` é IPv4, `0x86DD` é IPv6, `0x0806` é ARP.
- **MTU**: o máximo de dados por quadro. Na Ethernet comum, 1.500 bytes.

### Endereço MAC

- 48 bits em hexadecimal: `00:1A:2B:3C:4D:5E`.
- Vem da fábrica, mas **pode ser trocado por software**. Não serve como prova de identidade.
- `FF:FF:FF:FF:FF:FF` é o **broadcast**: entregue a todos da rede local.

A Ethernet não confirma o recebimento. Quadros com erro são descartados em silêncio.

---

## 4.6 Switch: a rede local moderna

- O antigo **hub** repetia tudo para todos.
- O **switch** envia só pela porta certa. Cada porta é um domínio de colisão próprio e, em *full-duplex*, não há colisões.

### Como o switch aprende

1. Chega um quadro de A pela porta 1. O switch anota: **A está na porta 1**.
2. Se conhece o destino, envia só pela porta dele.
3. Se **não** conhece, envia por todas as outras (*flooding*).
4. Anotações antigas expiram.

| MAC | Porta |
|---|---|
| notebook | 1 |
| TV | 3 |
| roteador | 8 |

Ninguém precisa configurar nada. O preço é que **o switch acredita no endereço de origem que recebe**. O capítulo 20 mostra como isso é explorado.

### Laços e Spanning Tree

- Cabos redundantes criam laços, e um broadcast pode circular para sempre.
- O protocolo **STP** desativa enlaces até sobrar uma árvore sem laços. Se um enlace cair, outro é reativado.

---

## 4.7 ARP: do IP ao MAC

O notebook sabe que quer falar com `192.168.0.1`, mas o quadro exige um **MAC**.

```
notebook → todos:    "Quem tem 192.168.0.1? Diga a 192.168.0.10"
roteador → notebook: "192.168.0.1 está em AA:BB:CC:00:00:01"
```

- A resposta fica guardada na **tabela ARP** por um tempo.
- No Linux: `ip neigh`.
- O ARP **não verifica** quem responde. Guarde essa fraqueza.
- O capítulo 7 volta ao ARP e mostra o equivalente no IPv6.

### Destino fora da rede local

- O notebook pede o MAC do **roteador**, não o do servidor distante.
- O quadro vai para o MAC do roteador; o pacote IP dentro dele vai para o IP do servidor.

---

## 4.8 VLAN: várias redes em um switch

- Uma **VLAN** divide um switch físico em redes lógicas separadas.
- O padrão **802.1Q** acrescenta ao quadro uma etiqueta com o número da VLAN.
- Exemplo em uma empresa:
  - VLAN 10: funcionários
  - VLAN 20: visitantes
  - VLAN 30: câmeras
- Para passar de uma à outra é preciso um roteador, e ali se aplicam regras. VLAN é uma das ferramentas básicas de **segmentação** (capítulo 22).

---

## Resumo

- A velocidade depende da faixa de frequências e da qualidade do sinal.
- O enlace entrega quadros ao **vizinho**, com detecção de erros.
- O switch aprende sozinho quem está em cada porta.
- O ARP traduz IP em MAC, sem autenticação.
- VLANs separam redes no mesmo equipamento.

## Exercícios

1. Por que o CRC não protege contra um adversário?
2. Um switch acabou de ligar e recebe um quadro para a TV. O que ele faz?
3. A Ana acessa um site. Qual é o MAC de destino no primeiro quadro?

<details><summary>Respostas</summary>

1. Porque quem altera os dados recalcula o CRC. Não há segredo envolvido.
2. Envia por todas as portas, exceto a de entrada.
3. O do roteador doméstico.
</details>

**Fontes:** Tanenbaum, cap. 2, §3.2, §4.1–4.3 e §4.7; Kurose & Ross, §1.2.2 e §6.1–6.4.

---

**Navegação:** ← [3. Camadas e encapsulamento](03-camadas-e-encapsulamento.md) · [Índice](00-indice.md) · [5. Wi-Fi e redes móveis](05-wifi-e-redes-moveis.md) →
