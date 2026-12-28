# 14. Análise de protocolos

**Neste capítulo:** olhar para bytes desconhecidos e descobrir o que significam.
**Pré-requisito:** [capítulo 13](13-captura-de-trafego.md). Já sabemos capturar. Agora vamos interpretar.

---

## 14.1 Um modelo de três camadas para análise

Para estudar o protocolo de **um aplicativo**, James Forshaw propõe um modelo mais simples que o TCP/IP:

| Camada | Pergunta | Exemplo |
|---|---|---|
| **Conteúdo** | O que se quer dizer? | "Quero o arquivo image.jpg" |
| **Codificação** | Como isso é representado? | `GET /image.jpg HTTP/1.1` |
| **Transporte** | Como chega ao outro lado? | TCP/IP, porta 80 |

### Por que ajuda: um programa malicioso escondido no HTTP

```
GET /image.jpg?e=SEND%20secret.doc%11%22 HTTP/1.1
```

- Vista como HTTP comum, é o pedido de uma imagem.
- Vista pelo modelo:
  - **conteúdo**: enviar o arquivo `secret.doc`;
  - **codificação**: comando de texto `SEND`;
  - **transporte**: o HTTP inteiro.

O HTTP virou apenas o **caminhão**. Pergunte sempre: qual camada carrega o significado que me interessa?

---

## 14.2 Blocos de construção: protocolos binários

### Números e ordem dos bytes

O número 1000 (`0x03E8`) em 4 bytes:

| Ordem | Bytes |
|---|---|
| **Big-endian** (ordem de rede) | `00 00 03 E8` |
| **Little-endian** (comum em PCs) | `E8 03 00 00` |

Ler na ordem errada transforma 1000 em 3.892.510.720.

### Com e sem sinal

- O byte `FF` vale 255 sem sinal e −1 com sinal. Confundir os dois é uma fonte clássica de falhas (capítulo 25).

### Bits como flags

- As flags do TCP cabem em um byte: `0x02` = SYN, `0x10` = ACK, `0x12` = SYN+ACK.

### Onde o dado termina?

| Técnica | Exemplo | Risco |
|---|---|---|
| Tamanho fixo | Sempre 16 bytes | Desperdício |
| Terminador | Texto até `00` | Terminador ausente |
| **Prefixo de tamanho** | `05` + `alice` | Tamanho mentiroso |

**TLV** (*tag, length, value*): tipo, tamanho, valor. É o padrão mais comum em protocolos binários.

### Datas

- **Unix**: segundos desde 1/1/1970. Com 32 bits com sinal, estoura em 2038.

---

## 14.3 Blocos de construção: protocolos de texto

- Fáceis de ler e depurar: HTTP, SMTP.
- Estruturas comuns: **JSON**, **XML**, pares `chave: valor`.
- Binário dentro de texto: **hexadecimal** (dobra o tamanho) ou **Base64** (aumenta cerca de um terço).
- Risco típico: **injeção**, quando um dado contém caracteres que o protocolo interpreta como comando (capítulo 23).

---

## 14.4 Estudo de caso: um chat desconhecido

Exemplo do livro de Forshaw, com o aplicativo de estudo *SuperFunkyChat*. Estes são os primeiros bytes que o cliente envia:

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

### Passo 1: o que se repete?

- `BINX` aparece uma única vez, no início de toda sessão. É um **valor mágico**: "falo o protocolo certo".

### Passo 2: há um tamanho?

- `00 00 00 0d` = 13. Da posição do `00` até o fim do bloco há: 1 + 12 = **13 bytes**. ✓
- Segundo bloco: `0x14` = 20, e 1 + 19 = **20 bytes**. ✓
- Logo, o tamanho **não** conta a si mesmo nem os 4 bytes seguintes.

### Passo 3: o que são os outros 4 bytes?

- Hipótese: um **checksum**, a soma dos bytes da carga. Vamos testar com código.

### Passo 4: o byte isolado

- `00` na entrada e `03` ao enviar mensagem. É o **tipo do comando**.

### Passo 5: os textos

- `05` + `alice`, `04` + `ONYX`, `0c` + `Hello There!`. Textos com **prefixo de tamanho**.

### Confirmando com Python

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
    tamanho, soma = struct.unpack(">II", bruto[pos:pos + 8])   # big-endian
    carga = bruto[pos + 8:pos + 8 + tamanho]
    print(f"comando={carga[0]} soma_ok={sum(carga) == soma} {ler_textos(carga[1:])}")
    pos += 8 + tamanho
```

Saída:

```
comando=0 soma_ok=True ['alice', 'ONYX']
comando=3 soma_ok=True ['alice', 'Hello There!']
```

A hipótese se confirma. O formato é:

```
"BINX", depois repetidas vezes: [tamanho:4][checksum:4][comando:1][dados...]
```

---

## 14.5 O método, em geral

1. **Gere tráfego variado**: entre, saia, envie mensagens curtas e longas.
2. **Mude uma coisa por vez** e compare as capturas.
3. **Separe os sentidos**: cliente → servidor e servidor → cliente.
4. **Procure padrões**: valores fixos, tamanhos, contadores, textos.
5. **Formule e teste** com código.
6. **Documente** o formato.

---

## 14.6 Da análise à segurança

Conhecendo o formato, surgem as perguntas certas:

| Observação | Pergunta de segurança |
|---|---|
| O nome `alice` vai em cada mensagem | O servidor confere, ou posso me passar por outra pessoa? |
| Há um tamanho declarado | O que ocorre se ele mentir? |
| O checksum é uma soma | Qualquer um recalcula. Não protege contra alteração |
| Tudo legível | Quem estiver no caminho lê as conversas |
| Existem comandos 0 e 3 | O que fazem 1, 2 e 4? |

Testar essas perguntas só no **seu** servidor de laboratório é um ótimo exercício.

---

## 14.7 Quando o tráfego não basta

- **Engenharia reversa estática**: ler o programa sem executá-lo. Ferramentas: Ghidra, IDA; para .NET, ILSpy; para Java, descompiladores.
- **Engenharia reversa dinâmica**: executar com um depurador e observar.
- Atalho útil: procurar no programa as chamadas `send` e `recv`. O código que monta as mensagens fica por perto.
- Programas .NET e Java guardam nomes de classes e métodos e são bem mais fáceis de ler, exceto se ofuscados.
- Verifique contratos e leis antes de analisar programas de terceiros.

---

## Resumo

- Separe conteúdo, codificação e transporte.
- Protocolos binários combinam números, flags e campos com tamanho.
- Analisar é formular hipóteses e testá-las com código.
- Todo campo controlado pelo cliente é uma pergunta de segurança.

## Exercícios

1. Decodifique em big-endian: `00 00 01 00`.
2. No código, por que é necessário o teste `if i + 1 + n > len(dados)`?
3. Monte os bytes de uma mensagem de `bob` com o texto `Oi`, comando 3.

<details><summary>Respostas</summary>

1. 256.
2. Porque o tamanho vem do outro lado e pode ser falso. Em C, ignorar isso causa leitura fora dos limites.
3. Carga: `03 03 62 6f 62 02 4f 69` (8 bytes). Soma: 499 = `0x1F3`. Mensagem: `00 00 00 08 00 00 01 f3` seguida da carga.
</details>

**Fontes:** Forshaw, caps. 1, 3, 5 e 6. Os bytes do exemplo são da Listagem 5-7; o código foi escrito para este livro.

---

**Navegação:** ← [13. Captura de tráfego](13-captura-de-trafego.md) · [Índice](00-indice.md) · [15. Fundamentos de segurança](15-fundamentos-de-seguranca.md) →
