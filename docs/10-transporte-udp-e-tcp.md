# 10. Transporte: UDP e TCP

**Neste capítulo:** como entregar dados ao **programa** certo e criar confiabilidade sobre uma rede que não garante nada.
**Pré-requisito:** [capítulo 8](08-roteamento.md), em que o pacote aprendeu a chegar à **máquina** certa, e [capítulo 9](09-fundamentos-de-sistemas.md), que apresentou processos e sockets.

---

## 10.1 Portas: qual programa?

- O IP identifica a máquina; a **porta** (0 a 65535) identifica o programa.

> O IP é o endereço do prédio; a porta é o número do apartamento.

| Porta | Serviço |
|---|---|
| 22 | SSH |
| 25 | SMTP (e-mail) |
| 53 | DNS |
| 80 / 443 | HTTP / HTTPS |
| 3306 / 5432 | MySQL / PostgreSQL |

- **0–1023**: bem conhecidas. Costumam exigir privilégio para uso.
- O cliente usa uma porta **efêmera**, escolhida pelo sistema.

### O que identifica uma conexão TCP

```
(IP origem, porta origem, IP destino, porta destino)
```

Assim, um servidor atende milhares de clientes na mesma porta 443.

```bash
ss -tulpn    # portas em que esta máquina está escutando
```

---

## 10.2 UDP: o mínimo

- Cabeçalho de **8 bytes**: portas, tamanho e checksum.
- Sem conexão, sem confirmação, sem ordem.
- **Por que usar?** Não há espera inicial, o cabeçalho é pequeno e a aplicação controla tudo.
- Usos: DNS, voz, jogos e, como base, o QUIC (capítulo 11).

> **Consequência para a segurança.** Sem conexão, é fácil **falsificar o IP de origem**. Isso abre caminho para ataques de reflexão (capítulo 20).

---

## 10.3 Construindo confiabilidade

Vamos montar a solução um problema por vez:

| Problema | Solução |
|---|---|
| O pacote chega corrompido | Checksum |
| O emissor não sabe se chegou | Confirmação (**ACK**) |
| O pacote ou o ACK se perde | **Temporizador** e retransmissão |
| A retransmissão gera duplicata | **Número de sequência** |
| Esperar cada ACK é lento | **Janela**: vários pacotes em trânsito |

### Por que a janela importa

RTT de 30 ms, enlace de 1 Gbps, pacotes de 1.000 bytes:

- Enviando um por vez: transmite por 0,008 ms e espera 30 ms. Uso do enlace: **0,027%**.
- Com muitos pacotes em trânsito, o enlace se mantém ocupado.

### Duas formas de recuperar perdas

- **Go-Back-N**: perdeu o 3? Reenvia do 3 em diante.
- **Repetição seletiva**: reenvia só o 3. O receptor guarda os demais.
- O TCP mistura as duas ideias.

---

## 10.4 TCP: características

- **Orientado a conexão**: há uma combinação inicial.
- **Confiável e em ordem**.
- **Full-duplex**: dados nos dois sentidos.
- **Fluxo de bytes**: não preserva os limites das mensagens. Dois envios podem chegar juntos, ou um chegar em partes. A aplicação precisa marcar onde cada mensagem termina (capítulo 16).

### Campos principais

| Campo | Função |
|---|---|
| Portas | Identificam os programas |
| **Sequência** | Posição do primeiro byte deste segmento |
| **Confirmação** | Próximo byte esperado |
| **Flags** | SYN, ACK, FIN, RST, PSH, URG |
| **Janela de recepção** | Quanto ainda cabe no receptor |

---

## 10.5 Abrindo a conexão: três vias

```
Cliente                                Servidor
  | --- SYN, seq=1000 ------------------> |
  | <-- SYN+ACK, seq=5000, ack=1001 ----- |
  | --- ACK, ack=5001 ------------------> |
  |            conexão aberta              |
```

- Cada lado escolhe um **número inicial imprevisível**. Se fosse previsível, um atacante poderia forjar uma conexão sem ver as respostas.
- Custo: um RTT antes do primeiro dado.

### O que o servidor responde

| Situação | Resposta ao SYN |
|---|---|
| Porta aberta | SYN+ACK |
| Porta fechada | RST |
| Firewall descartando | Silêncio |

Essa tabela é a base da varredura de portas (capítulo 20).

---

## 10.6 Fechando a conexão

```
A → B: FIN      B → A: ACK
B → A: FIN      A → B: ACK
```

- Cada sentido é encerrado separadamente.
- **TIME_WAIT**: quem fechou primeiro espera um tempo, para o caso de o último ACK se perder.
- **RST** encerra na hora, sem despedida.

---

## 10.7 Dados, perdas e tempo

### Exemplo de troca

```
A → B: seq=1001, 500 bytes
B → A: ack=1501
A → B: seq=1501, 500 bytes   ✗ perdido
A → B: seq=2001, 500 bytes
B → A: ack=1501              (duplicado: ainda falta o 1501)
```

### Duas formas de perceber a perda

- **Tempo esgotado**: o ACK não chegou no prazo. O prazo se ajusta ao RTT medido e à sua variação.
- **Três ACKs duplicados**: retransmissão rápida, sem esperar o prazo.

### Controle de fluxo

- O receptor informa quanto espaço livre tem. O emissor nunca ultrapassa.
- Protege o **receptor**. Proteger a **rede** é outra tarefa, o controle de congestionamento, no próximo capítulo.

---

## 10.8 Sockets: usando o transporte

O **socket** é a porta de entrada entre o programa e a rede.

```python
# servidor.py: devolve o texto em maiúsculas
import socket

with socket.create_server(("127.0.0.1", 9000)) as srv:
    conexao, cliente = srv.accept()        # espera o handshake
    with conexao:
        dados = conexao.recv(1024)         # até 1024 bytes; podem vir em partes
        conexao.sendall(dados.decode().upper().encode())
```

```python
# cliente.py
import socket

with socket.create_connection(("127.0.0.1", 9000)) as s:
    s.sendall("olá, rede".encode())
    print(s.recv(1024).decode())           # OLÁ, REDE
```

Rode o servidor em um terminal e o cliente em outro.

> `127.0.0.1` aceita só conexões da própria máquina. Usar `0.0.0.0` expõe o serviço a toda a rede. Muitos vazamentos de banco de dados começam nesse detalhe.

---

## 10.9 TCP ou UDP?

| | TCP | UDP |
|---|---|---|
| Conexão | Sim | Não |
| Entrega e ordem | Garantidas enquanto a conexão durar | Não |
| Início | 1 RTT | Imediato |
| Limites das mensagens | Não preserva | Preserva |
| Usos | Web, e-mail, SSH | DNS, voz, jogos, QUIC |

---

## Resumo

- Portas levam os dados ao programa certo.
- UDP é simples e rápido, sem garantias.
- TCP combina checksum, ACK, sequência, temporizador e janela.
- A conexão abre em três vias, com números iniciais imprevisíveis.

## Exercícios

1. Duas abas do navegador acessam o mesmo site. Como o sistema separa as respostas?
2. O receptor enviou `ack=3000`. O que ele já recebeu?
3. Um programa chama `recv` uma vez e supõe ter a mensagem completa. Onde está o erro?

<details><summary>Respostas</summary>

1. Conexões diferentes têm portas de origem diferentes. (Com HTTP/2, as abas podem até dividir uma conexão.)
2. Todos os bytes até o 2999.
3. TCP é um fluxo de bytes. É preciso ler até completar o tamanho ou encontrar o delimitador.
</details>

**Fontes:** Kurose & Ross, §2.7 e §3.1–3.5; Tanenbaum, §6.1–6.5.

---

**Navegação:** ← [9. Fundamentos de sistemas](09-fundamentos-de-sistemas.md) · [Índice](00-indice.md) · [11. Congestionamento, filas e QUIC](11-congestionamento-filas-e-quic.md) →
