# 10. Transporte: UDP e TCP

**O que você vai aprender:** como os dados chegam ao **programa** certo e como construir uma entrega confiável sobre uma rede que não garante nada.
**Antes de começar:** o IP faz o melhor esforço, sem garantias ([capítulo 6](06-ip-e-enderecamento.md)); processos e sockets ([capítulo 9](09-fundamentos-de-sistemas.md)).

---

## 10.1 Portas: a qual programa?

O notebook da Ana tem uma chamada de vídeo aberta, o e-mail sincronizando e a loja no navegador. Chega um pacote ao IP dele. A quem pertence?

O IP identifica a máquina. Para identificar o programa, a camada de transporte acrescenta um número de 0 a 65535, a **porta**. Se o IP é o endereço do prédio, a porta é o número do apartamento. (A comparação falha em um ponto: apartamentos são fixos, enquanto uma porta pertence a quem a pedir primeiro ao sistema e fica livre quando o programa termina.)

Quem espera ser procurado precisa de um número conhecido. Por isso serviços comuns têm portas convencionadas:

| Porta | Serviço |
|---|---|
| 22 | SSH, acesso remoto por terminal |
| 25 | SMTP, e-mail |
| 53 | DNS, nomes |
| 80 e 443 | HTTP e HTTPS, Web |
| 3306 e 5432 | MySQL e PostgreSQL, bancos de dados |

O cliente não precisa ser encontrado, então o sistema lhe empresta uma porta qualquer, alta e temporária, dita **efêmera**.

É convenção, não garantia: nada impede um programa malicioso de usar a porta 443. A porta sugere o serviço, mas só o conteúdo o comprova.

### Milhares de clientes na mesma porta

Se todos os clientes da loja se conectam à porta 443, como as conversas não se misturam? Porque uma conexão TCP é identificada por **quatro** valores:

```
(IP de origem, porta de origem, IP de destino, porta de destino)
```

Duas conexões do mesmo notebook têm portas de origem diferentes. Dois notebooks têm IPs diferentes. E dois notebooks atrás do mesmo NAT recebem portas externas diferentes, como vimos no capítulo 7. Sempre há algo que distingue.

---

## 10.2 UDP: só o necessário

O **UDP** (*User Datagram Protocol*) acrescenta ao IP quase nada: portas de origem e destino, tamanho e um **checksum**, soma que detecta dados corrompidos. São 8 bytes. Não há conexão, confirmação nem ordem. O programa entrega uma mensagem, ela vai, e pronto.

Por que alguém abriria mão de garantias? Pense na chamada de vídeo. Se um pedacinho de som se perde, reenviá-lo é inútil: quando chegar, o momento dele já passou. É melhor uma falha imperceptível que uma pausa. Pense também em uma consulta de nome, que cabe em uma pergunta e uma resposta: combinar uma conexão custaria mais que a conversa. E há quem queira construir as **próprias** garantias, sob medida, como faz o QUIC no próximo capítulo.

> **Consequência para a segurança.** Como não existe combinação inicial, quem recebe um pacote UDP não tem indício de que o IP de origem é verdadeiro. Alguém pode fazer uma pergunta em nome da vítima, e a resposta irá para ela. Multiplique por milhares de servidores e terá um ataque de reflexão (capítulo 20).

---

## 10.3 Construindo confiabilidade

A foto do vaso, ao contrário da voz, precisa chegar completa. O IP pode corromper, perder, duplicar e reordenar. Em vez de decorar as peças do TCP, vamos **inventá-las**, resolvendo um problema por vez.

**Problema 1: o pacote chega corrompido.** Acrescentamos um checksum. Se a conta não bate, o receptor descarta.

**Problema 2: o emissor não sabe se chegou.** O receptor devolve uma confirmação, o **ACK**. O emissor manda um pacote, espera o ACK e só então manda o próximo.

**Problema 3: o pacote se perde, ou o ACK se perde.** Nos dois casos o emissor esperaria para sempre. Pomos um **temporizador**: sem resposta no prazo, reenvia.

**Problema 4: a solução anterior criou outro.** Se só o ACK se perdeu, o receptor recebe o mesmo pacote duas vezes, sem saber se é repetição ou dado novo. Em um arquivo, isso duplicaria um trecho. Acrescentamos um **número de sequência**: repetido, descarta-se a cópia e confirma-se de novo.

Funciona. Está correto. E é terrivelmente lento.

### O problema da espera

Suponha um enlace de 1 Gbps, pacotes de 1.000 bytes (8.000 bits) e RTT de 30 ms. Transmitir leva 8.000 ÷ 10⁹ = 0,008 ms. Depois, o emissor passa 30 ms parado. O enlace trabalha 0,008 ÷ 30,008 = **0,027%** do tempo. De um cano de 1 Gbps, saem 267 kbps.

**Problema 5: esperar cada ACK desperdiça a rede.** A saída é enviar vários pacotes antes da primeira confirmação. O conjunto permitido em trânsito é a **janela**. Para manter o enlace ocupado, ela precisa cobrir tudo o que cabe "no cano" durante um RTT:

```
janela ideal = taxa × RTT        (produto banda-atraso)
1 Gbps × 30 ms = 30.000.000 bits = 3,75 MB
```

Com vários em trânsito, resta decidir o que fazer quando se perde o de número 3 e chegam o 4 e o 5. No ***Go-Back-N***, o receptor joga fora o que veio fora de ordem, e o emissor reenvia do 3 em diante: simples, mas desperdiça. Na **repetição seletiva**, o receptor guarda o 4 e o 5, e só o 3 é reenviado: eficiente, ao custo de memória e controle. O TCP combina as duas ideias.

---

## 10.4 O TCP

O **TCP** (*Transmission Control Protocol*) reúne essas peças. Ele oferece ao programa uma **conexão**, nos dois sentidos, em que os bytes chegam íntegros e na ordem, ou o programa é avisado de que a conexão falhou. Cada pedaço enviado se chama **segmento**. No cabeçalho, de 20 bytes no mínimo, você reconhecerá o que acabamos de inventar:

| Campo | Função |
|---|---|
| Portas | Identificam os programas |
| **Sequência** | Posição, no fluxo, do primeiro **byte** deste segmento |
| **Confirmação** | Próximo byte que espero receber |
| **Flags** | Sinais de um bit: SYN abre, FIN encerra, RST aborta, ACK diz que a confirmação vale |
| **Janela de recepção** | Quantos bytes ainda cabem no receptor |

O TCP numera **bytes**, não pacotes. A confirmação é **cumulativa**: `ack=3000` quer dizer "tenho tudo até o 2999, mande o 3000".

Isso reflete uma propriedade que confunde muitos programadores: o TCP entrega um **fluxo de bytes**, não mensagens. Se a loja enviar "pedido 7" e depois "pago", o outro lado pode receber "pedido 7pago" de uma vez, ou "pedi" e "do 7pago". Os bytes estão certos e em ordem; as fronteiras sumiram. Cabe à aplicação marcar onde cada mensagem termina, e o capítulo 16 mostra como.

---

## 10.5 Abrindo a conexão

Antes dos dados, os dois lados precisam combinar os números de sequência iniciais. São três mensagens, o ***three-way handshake***:

```
Notebook                               Loja
  | --- SYN, seq=1000 ------------------> |   "meus bytes começam em 1000"
  | <-- SYN+ACK, seq=5000, ack=1001 ----- |   "recebi; os meus começam em 5000"
  | --- ACK, ack=5001 ------------------> |   "recebi"
```

Por que três, e não duas? Cada lado precisa **anunciar** seu número e **saber que foi ouvido**. São quatro informações, e a segunda mensagem leva duas delas. Com apenas duas mensagens, a loja nunca saberia se seu número chegou. Pior: um SYN velho, atrasado na rede, abriria uma conexão que ninguém pediu.

Por que não começar sempre de zero? Também por causa de intrusos. Se o número inicial da loja fosse previsível, um atacante poderia enviar um SYN com IP de origem falso e adivinhar o ACK final, sem ver a resposta, que foi para outra máquina. A loja acreditaria estar falando com aquele IP. Números iniciais **imprevisíveis** fecham essa porta.

O custo é um RTT antes do primeiro byte útil. E a primeira resposta já diz muito a quem diagnostica:

| Resposta ao SYN | O que indica |
|---|---|
| SYN+ACK | Há um programa escutando |
| RST | A máquina está viva, mas nada escuta ali: "conexão recusada" |
| Silêncio | Provável firewall descartando, ou máquina fora do ar: "tempo esgotado" |

---

## 10.6 Dados, perdas e tempo

Acompanhe uma perda. A loja envia três segmentos de 500 bytes, e o do meio some:

```
Loja → Ana: seq=5001, 500 bytes
Ana → Loja: ack=5501               "tenho até 5500"
Loja → Ana: seq=5501, 500 bytes    ✗ perdido
Loja → Ana: seq=6001, 500 bytes    chegou, mas há um buraco antes
Ana → Loja: ack=5501               "ainda espero o 5501"  ← duplicado
```

O notebook guarda o último segmento, mas não o entrega ao navegador, pois quebraria a ordem. A loja pode descobrir a falta de duas maneiras.

**Três ACKs duplicados.** Se mais segmentos chegarem depois do buraco, cada um provoca outro `ack=5501`. Um ou dois podem ser só troca de ordem no caminho; no terceiro, a loja supõe perda e reenvia na hora. É a **retransmissão rápida**.

**Tempo esgotado.** Se o perdido foi o último, não há segmentos seguintes para gerar duplicatas. Resta o temporizador. Mas de quanto? Curto demais, reenvia o que só estava atrasado; longo demais, deixa Ana esperando. O TCP mede o RTT continuamente, mantendo uma média suavizada e uma estimativa da **variação**:

```
variação = 0,75 × variação + 0,25 × |amostra − média|
média    = 0,875 × média + 0,125 × amostra
prazo    = média + 4 × variação
```

Exemplo: média de 100 ms, variação de 5 ms, e chega uma amostra de 140 ms. A nova variação é 3,75 + 10 = 13,75; a nova média, 87,5 + 17,5 = 105. O prazo passa de 120 para **160 ms**. Repare que a média quase não mudou; foi a **instabilidade** que tornou o TCP mais paciente. (Na prática, os sistemas também impõem um prazo mínimo, de algumas centenas de milissegundos.) Se o reenvio também falhar, o prazo dobra a cada tentativa, o mesmo recuo exponencial do capítulo 4.

### Controle de fluxo

O celular antigo da Carla, cliente da loja, processa dados devagar. Se a loja enviar à velocidade máxima, a memória dele transborda. Por isso cada ACK informa a **janela de recepção**, o espaço ainda livre, e o emissor nunca a ultrapassa. Quando ela chega a zero, ele para e, de tempos em tempos, envia uma pequena sonda para saber se abriu.

O campo original tem 16 bits, o que limita a janela a 65.535 bytes. Com RTT de 40 ms, isso daria no máximo 65.535 × 8 ÷ 0,04 ≈ **13 Mbps**, por melhor que fosse a fibra. Uma opção negociada no SYN, o *window scaling*, multiplica o valor. Se um equipamento defeituoso no caminho a remove, o sintoma é este: uma conexão isolada nunca passa de certa velocidade, embora várias juntas encham o enlace.

O controle de fluxo protege o **receptor**. Proteger a **rede entre os dois** é outro problema, o do próximo capítulo.

---

## 10.7 Fechando a conexão

Cada sentido se encerra em separado, pois um lado pode ter terminado e o outro ainda não:

```
Ana → Loja: FIN      Loja → Ana: ACK
Loja → Ana: FIN      Ana → Loja: ACK
```

Quem fecha primeiro ainda guarda a conexão por um tempo, no estado **TIME_WAIT**. O motivo é o último ACK: se ele se perder, o outro lado reenviará o FIN, e alguém precisa estar lá para responder. A espera também impede que segmentos atrasados caiam em uma conexão nova com os mesmos quatro valores. Ver muitas em TIME_WAIT em um servidor movimentado costuma ser normal.

O **RST** encerra sem cerimônia: "não reconheço esta conversa". Aparece quando a porta está fechada, quando um programa aborta ou quando um firewall corta.

---

## 10.8 Na prática: um servidor em Python

Os passos do capítulo 9 e deste cabem em poucas linhas:

```python
# servidor.py: devolve o texto em maiúsculas
import socket

with socket.create_server(("127.0.0.1", 9000)) as srv:
    conexao, cliente = srv.accept()        # espera uma conexão pronta
    with conexao:
        dados = conexao.recv(1024)         # até 1024 bytes; podem vir em partes
        conexao.sendall(dados.decode().upper().encode())
```

```python
# cliente.py
import socket

with socket.create_connection(("127.0.0.1", 9000)) as s:   # aqui ocorre o handshake
    s.sendall("olá, rede".encode())
    print(s.recv(1024).decode())           # OLÁ, REDE
```

Rode o servidor em um terminal e o cliente em outro. Note o que **não** aparece: sequência, ACK, temporizador. O kernel cuida deles. Em outro terminal, `ss -tan` mostra as conexões e seus estados.

O exemplo tem um defeito proposital: chama `recv` uma única vez e supõe ter recebido tudo. Com uma mensagem curta, na própria máquina, funciona sempre. Pela Internet, com uma mensagem maior, falhará às vezes, o pior tipo de defeito.

---

## 10.9 Como escolher

| | TCP | UDP |
|---|---|---|
| Antes do primeiro dado | 1 RTT | Nada |
| Entrega e ordem | Garantidas enquanto a conexão durar | Não |
| Fronteiras das mensagens | Não preserva | Preserva |
| Regula a própria velocidade | Sim | Não; cabe à aplicação |
| Usos | Web, e-mail, SSH | DNS, voz, jogos, QUIC |

A pergunta que decide: **um dado atrasado ainda serve?** Se sim, como em um arquivo, TCP. Se não, como na voz, UDP. E cuidado com o que "garantia" significa. O ACK do TCP diz que os bytes chegaram ao **sistema** do outro lado, não que o programa os processou. Se a loja precisa ter certeza de que um pagamento foi registrado, o programa de pagamento deve responder isso explicitamente.

---

## Resumo

- Portas levam os dados ao programa certo; quatro valores identificam cada conexão TCP.
- Checksum, ACK, temporizador, sequência e janela resolvem, cada um, um problema específico.
- O TCP entrega um fluxo de bytes em ordem, sem fronteiras entre mensagens.
- A abertura em três vias combina números iniciais imprevisíveis e custa um RTT.
- O UDP não garante nada e, por isso, não atrasa nada.

## Exercícios

1. Retire o número de sequência do nosso protocolo inventado. Descreva uma situação em que o receptor grava um dado duas vezes.
2. Uma conexão tem RTT de 80 ms em um enlace de 100 Mbps. Qual janela mantém o enlace ocupado? O que acontece se ela for de 100 KB?
3. O receptor enviou `ack=3000` quatro vezes seguidas. O que ele já recebeu, o que falta e o que o emissor fará?
4. Uma conexão à porta 5432 dá "recusada", e outra, à 5433 da mesma máquina, dá "tempo esgotado". O que se pode concluir sobre cada uma?

<details><summary>Respostas</summary>

1. O dado chega, o ACK se perde, o prazo se esgota e o emissor reenvia. O receptor, sem o número, não distingue a cópia de um dado novo idêntico.
2. 100.000.000 × 0,08 = 8.000.000 bits = 1 MB. Com 100 KB, o emissor envia em rajadas e para: usa cerca de 10% do enlace, 10 Mbps.
3. Recebeu tudo até o byte 2999 e também segmentos posteriores ao buraco. Falta o que começa no 3000. O primeiro ACK é normal e os três seguintes são duplicados, então o emissor faz a retransmissão rápida.
4. Na 5432, a máquina foi alcançada e respondeu RST: nada escuta ali (ou um firewall rejeita explicitamente). Na 5433, o pacote ou a resposta sumiu, provavelmente em um firewall que descarta.
</details>

## A seguir

O TCP agora sabe não afogar o receptor. Mas entre a loja e a Ana há roteadores com filas finitas, divididos com milhares de outras conexões que não se conhecem. Como evitar que todas juntas travem a rede?

**Fontes:** Kurose & Ross, §2.7 e §3.1–3.5; Tanenbaum, §6.1–6.5. O cálculo do prazo segue a ordem da RFC 6298.

---

**Navegação:** ← [9. Fundamentos de sistemas](09-fundamentos-de-sistemas.md) · [Índice](00-indice.md) · [11. Congestionamento, filas e QUIC](11-congestionamento-filas-e-quic.md) →
