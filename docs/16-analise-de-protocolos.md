# 16. Análise de protocolos

**O que você vai aprender:** a olhar para bytes desconhecidos, formular hipóteses sobre o que significam e prová-las com código.
**Antes de começar:** encapsulamento ([capítulo 3](03-camadas-e-encapsulamento.md)), o TCP como fluxo sem fronteiras ([capítulo 10](10-transporte-udp-e-tcp.md)) e captura ([capítulo 15](15-captura-de-trafego.md)). Ajuda saber ler um pouco de Python.

---

## 16.1 Um aplicativo que ninguém documentou

A loja usa um pequeno programa de chat para atendimento, herdado de um antigo prestador de serviço. Não há manual. Antes de confiar nele, Bob quer saber: o que ele envia pela rede? Uma captura mostra apenas bytes.

Para esse tipo de trabalho, James Forshaw propõe um modelo mais simples que o TCP/IP, com três perguntas:

| Camada | Pergunta | Exemplo |
|---|---|---|
| **Conteúdo** | O que se quer dizer? | "Quero o arquivo image.jpg" |
| **Codificação** | Como isso está escrito? | `GET /image.jpg HTTP/1.1` |
| **Transporte** | Como chega ao outro lado? | TCP/IP, porta 80 |

A vantagem aparece quando alguém usa as camadas de forma inesperada. Veja este pedido:

```
GET /image.jpg?e=SEND%20secret.doc%11%22 HTTP/1.1
```

Para quem pensa em HTTP, é o pedido de uma imagem com um parâmetro esquisito. Aplicando o modelo ao que interessa, a leitura muda: o **conteúdo** é "envie o arquivo secret.doc"; a **codificação** é um comando de texto, `SEND`; e o **transporte** é o HTTP inteiro. O HTTP virou caminhão de uma mensagem que não tem nada de Web. É assim que alguns programas maliciosos recebem ordens sem chamar a atenção. A pergunta útil é sempre: **qual camada carrega o significado que me interessa?**

---

## 16.2 O alfabeto dos protocolos binários

Um protocolo **binário** usa os bytes de forma compacta, sem intenção de ser lido por pessoas. Antes de decifrar o chat, precisamos conhecer as formas que costumam aparecer.

### Números de vários bytes

Um byte guarda valores de 0 a 255. Números maiores ocupam vários, e surge uma dúvida: qual vem primeiro? O número 1000, em hexadecimal `0x03E8`, em 4 bytes:

| Ordem | Bytes |
|---|---|
| ***Big-endian***: o mais significativo primeiro | `00 00 03 E8` |
| ***Little-endian***: o menos significativo primeiro | `E8 03 00 00` |

A primeira é a convenção dos protocolos da Internet, chamada **ordem de rede**. A segunda é a usada internamente pela maioria dos PCs. Trocar as duas não dá erro, dá um número absurdo: lido na ordem errada, 1000 vira 3.892.510.720. Encontrar um valor desses é uma pista de que você leu ao contrário.

O mesmo byte pode ainda ter **sinal** ou não. `FF` vale 255 sem sinal e −1 com sinal. Se uma parte do programa pensa de um jeito e outra, do outro, nasce uma falha clássica (capítulo 30).

### Bits como interruptores

Quando só é preciso dizer sim ou não, um bit basta. As flags do TCP funcionam assim: SYN é `0x02`, ACK é `0x10`, e um SYN+ACK é a soma, `0x12`. Se um byte assume valores como 1, 2, 4, 8 e suas somas, suspeite de flags.

### Onde este dado termina?

O TCP não marca fronteiras, então o protocolo precisa marcá-las. Há três soluções, cada uma com sua fragilidade:

| Técnica | Exemplo | O que pode dar errado |
|---|---|---|
| Tamanho fixo | Sempre 16 bytes | Desperdiça ou não cabe |
| Terminador | Texto até o byte `00` | E se o terminador não vier? |
| **Prefixo de tamanho** | `05` + `alice` | E se o tamanho for mentira? |

Uma variação muito comum é o **TLV** (*tag, length, value*): um código diz o tipo do campo, depois vêm o tamanho e o valor. Sua virtude é permitir evolução, já que um programa antigo pode pular um tipo que não conhece, pois sabe quantos bytes ele ocupa.

### Datas

Muitos protocolos contam os segundos desde 1º de janeiro de 1970, o **tempo Unix**. Um número de 4 bytes perto de 1,7 bilhão é quase certamente uma data recente. Em 32 bits com sinal, essa contagem estoura em 2038.

---

## 16.3 Protocolos de texto

HTTP e SMTP são legíveis, o que facilita a depuração. Os dados costumam vir em **JSON**, **XML** ou pares `chave: valor`. Para levar dados binários, convertem-nos em texto: em **hexadecimal**, que dobra o tamanho, ou em **Base64**, que o aumenta em cerca de um terço.

O preço da legibilidade é a **ambiguidade**. Se a vírgula separa campos, o que fazer com um nome que contém vírgula? Quando o programa se esquece dessa pergunta, um dado passa a ser lido como comando. É a origem das falhas de **injeção** (capítulo 28).

---

## 16.4 Estudo de caso: decifrando o chat

Estes são os primeiros bytes que o cliente envia, em hexadecimal. (O exemplo vem do livro de Forshaw, com um aplicativo de estudo chamado *SuperFunkyChat*. Adaptamos apenas a história.) Antes de seguir, olhe por um minuto e anote o que lhe chama a atenção.

```
42 49 4e 58                          BINX
00 00 00 0d
00 00 03 55
00
05 61 6c 69 63 65 04 4f 4e 59 58 00  .alice.ONYX.
00 00 00 14
00 00 06 3f
03
05 61 6c 69 63 65 0c 48 65 6c 6c 6f 20 54 68 65 72 65 21   .alice.Hello There!
```

**O que é fixo?** Capturando várias sessões, `BINX` aparece sempre no início, e uma única vez. É um **valor mágico**, uma senha de apresentação: "falo o protocolo certo".

**Há um tamanho?** Depois de `BINX` vêm quatro bytes com muitos zeros à esquerda, a cara de um número pequeno em *big-endian*: `0d` = 13. Treze o quê? Contando a partir do byte `00` isolado até o fim do bloco: 1 + 12 = **13 bytes**. Uma coincidência é possível, então testamos no segundo bloco: `14` = 20, e 1 + 19 = **20 bytes**. Duas em duas. O tamanho não conta a si mesmo nem os quatro bytes seguintes.

**O que são esses quatro bytes seguintes?** `0355` e `063f`. Não são tamanhos, pois são grandes demais. O segundo bloco é maior e tem o valor maior. Hipótese: um **checksum**, a soma dos bytes do bloco. Dá para testar.

**E o byte isolado?** Vale `00` quando Alice entra e `03` quando envia uma mensagem. Deve ser o **tipo do comando**.

**E os textos?** `05` seguido de `alice`, `04` de `ONYX`, `0c` (12) de `Hello There!`. São textos com **prefixo de tamanho**. O último `00` do primeiro bloco pode ser um texto vazio.

### Provando

Hipóteses ainda não são fatos. O programa abaixo lê os bytes segundo o que imaginamos. Se estivermos errados, a soma não vai bater:

```python
import struct

bruto = bytes.fromhex(
    "42494e58"
    "0000000d 00000355 00 05616c696365 044f4e5958 00"
    "00000014 0000063f 03 05616c696365 0c48656c6c6f20546865726521"
)

def ler_textos(dados):
    """Lê textos com prefixo de um byte; tamanho zero é ignorado."""
    textos, i = [], 0
    while i < len(dados):
        n = dados[i]
        if i + 1 + n > len(dados):
            break                      # tamanho maior que os dados: não confie
        if n:
            textos.append(dados[i + 1:i + 1 + n].decode())
        i += 1 + n
    return textos

assert bruto[:4] == b"BINX"
pos = 4
while pos < len(bruto):
    tamanho, soma = struct.unpack(">II", bruto[pos:pos + 8])   # ">" = big-endian
    carga = bruto[pos + 8:pos + 8 + tamanho]
    print(f"comando={carga[0]} soma_ok={sum(carga) == soma} {ler_textos(carga[1:])}")
    pos += 8 + tamanho
```

```
comando=0 soma_ok=True ['alice', 'ONYX']
comando=3 soma_ok=True ['alice', 'Hello There!']
```

O formato é:

```
"BINX", e depois, repetidas vezes: [tamanho: 4][checksum: 4][comando: 1][dados...]
```

Repare no `if` com o comentário "não confie". O tamanho veio do outro lado. Sem o teste, um valor mentiroso faria o programa ler além dos dados. Em Python, isso daria um texto cortado; em C, poderia revelar a memória vizinha.

---

## 16.5 O método

O que fizemos serve para qualquer protocolo:

1. **Gere tráfego variado e controlado.** Entre, saia, envie "a", depois "aa".
2. **Mude uma coisa por vez** e compare. O byte que muda junto com a sua ação é o que a representa.
3. **Separe os sentidos.** O que o cliente envia tem estrutura diferente do que recebe.
4. **Procure padrões:** valores fixos, tamanhos, contadores, textos, datas.
5. **Formule uma hipótese e tente derrubá-la** com outro exemplo.
6. **Documente**, inclusive o que ainda não entendeu.

O passo 2 é o mais negligenciado. Uma captura longa com vinte ações misturadas ensina menos que duas capturas curtas que diferem em uma única letra.

---

## 16.6 Do formato às perguntas de segurança

Agora que Bob lê o protocolo, pode avaliá-lo. Cada observação vira uma pergunta:

| Observação | Pergunta |
|---|---|
| O nome `alice` vai em cada mensagem | O servidor confere, ou basta escrever outro nome? |
| Há um tamanho declarado | O que acontece se ele mentir? |
| O checksum é uma soma | Quem altera a mensagem recalcula. Protege contra acidentes, não contra pessoas |
| Tudo é legível | Quem está no caminho lê as conversas dos clientes |
| Existem os comandos 0 e 3 | O que fazem 1, 2 e 4? Algum é administrativo? |

Ele testa no próprio laboratório, com uma cópia do servidor, e decide trocar o chat por um que use TLS. A análise não precisou de nenhuma invasão: a leitura do formato já revelava o risco.

---

## 16.7 Quando o tráfego não basta

Se os dados estiverem cifrados ou comprimidos, os bytes parecerão aleatórios. A resposta estará no **programa**. Lê-lo para descobrir como funciona se chama **engenharia reversa**, e há duas formas. A **estática** examina o programa sem executá-lo, com ferramentas como Ghidra e IDA; programas em .NET e Java preservam nomes de classes e métodos e são bem mais fáceis de ler, a menos que tenham sido embaralhados de propósito. A **dinâmica** o executa sob um depurador, parando para olhar a memória.

Um atalho serve às duas: localize as chamadas `send` e `recv`. O código que monta as mensagens, e que as cifra, está por perto. Antes de analisar programas de terceiros, verifique o contrato de uso e a legislação.

---

## Resumo

- Separe conteúdo, codificação e transporte: o significado pode estar onde não se espera.
- Protocolos binários combinam números, flags e campos com tamanho; protocolos de texto trocam compactação por legibilidade e ambiguidade.
- Analisar é formular hipóteses e tentar derrubá-las, mudando uma coisa por vez.
- Todo campo controlado pelo cliente é uma pergunta de segurança.

## Exercícios

1. Leia `00 00 01 00` em *big-endian* e em *little-endian*.
2. Uma captura mostra um campo de 4 bytes com valor 1.735.689.600. O que ele provavelmente representa?
3. Monte os bytes de uma mensagem de `bob` com o texto `Oi`, comando 3, incluindo tamanho e checksum.
4. Bob altera `Hello There!` para `Hello Where!` no meio do caminho e corrige um único campo. Qual? O que isso diz sobre a proteção oferecida?

<details><summary>Respostas</summary>

1. 256 e 65.536.
2. Uma data em tempo Unix: 1º de janeiro de 2025, 00:00 UTC.
3. Carga: `03 03 62 6f 62 02 4f 69` (8 bytes). Soma: 499 = `0x1F3`. Mensagem: `00 00 00 08 00 00 01 f3`, seguida da carga.
4. O checksum (o tamanho não muda). Como qualquer pessoa sabe calculá-lo, ele não impede alterações intencionais.
</details>

## A seguir

Você já sabe capturar e interpretar. Mas, com o telefone tocando e clientes reclamando, por onde começar? O capítulo 17 transforma as ferramentas em um método.

**Fontes:** Forshaw, caps. 1, 3, 5 e 6. Os bytes do exemplo são da Listagem 5-7; o código foi escrito para este livro.

---

**Navegação:** ← [15. Captura de tráfego](15-captura-de-trafego.md) · [Índice](00-indice.md) · [17. Operação e diagnóstico](17-operacao-e-diagnostico.md) →
