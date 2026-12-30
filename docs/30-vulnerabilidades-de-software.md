# 30. Vulnerabilidades de software

**O que você vai aprender:** por que confiar em um número recebido pode entregar uma máquina, o que as proteções modernas fazem e como encontrar essas falhas antes dos outros.
**Antes de começar:** campos com tamanho e números com e sem sinal ([capítulo 16](16-analise-de-protocolos.md)). Não é preciso saber C; os trechos são explicados.

---

## 30.1 Devolva-me 64 mil letras

Em 2014, descobriu-se uma falha na biblioteca OpenSSL, usada em boa parte dos sites HTTPS do mundo. O protocolo tem um recurso para manter a conexão viva: o cliente envia um texto e seu tamanho, e o servidor o devolve. A conversa normal:

```
cliente:  "devolva estas 5 letras: PEIXE"
servidor: "PEIXE"
```

Alguém tentou outra:

```
cliente:  "devolva estas 64.000 letras: PEIXE"
servidor: "PEIXE" + 63.995 bytes do que houvesse ao lado, na memória
```

Ao lado havia senhas, cookies e, em alguns casos, a chave privada do servidor. O **Heartbleed** não quebrou criptografia nenhuma. O programa **acreditou em um tamanho declarado pelo outro lado**, o mesmo erro que evitamos no `if` do capítulo 16.

Falhas assim estão por baixo da aplicação, em servidores e bibliotecas, e permitem coisas de gravidade diferente:

| Consequência | O que permite |
|---|---|
| **Execução remota de código** (RCE) | Rodar comandos na máquina. A mais grave |
| **Vazamento de informação** | Ler memória ou arquivos |
| **Contorno de autenticação ou autorização** | Entrar, ou fazer mais do que se pode |
| **Negação de serviço** | Travar ou esgotar |

---

## 30.2 Quando a memória transborda

Um programa guarda seus dados na memória, uns ao lado dos outros. Em Python, Java ou Go, a própria linguagem confere cada acesso: ler a posição 20 de uma lista de 16 dá erro. Em **C** e **C++**, essa conferência é responsabilidade do programador, em troca de velocidade e controle. Se ele esquecer, o programa lê ou escreve o que estiver ali.

```c
char nome[16];
strcpy(nome, entrada);      /* copia até o fim da entrada, sem ver se cabe */
```

É despejar um litro em um copo de 200 ml: o resto molha o que está em volta. O que há em volta? Quando uma função é chamada, o programa anota para onde deve **voltar** ao terminar, e essa anotação fica na mesma região:

```
[ nome: 16 bytes ][ outras variáveis ][ endereço de retorno ]
  AAAAAAAAAAAAAAAA AAAAAAAAAAAAAAAAAA   valor escolhido pelo atacante
```

Uma entrada longa o bastante cobre o endereço. A função termina e "volta" para onde o atacante mandou. É o **estouro de buffer** (*buffer overflow*), que transforma um campo de texto em controle do programa. A comparação com o copo para aqui: a água se espalha ao acaso, e aqui cada byte cai exatamente onde se quer.

### Variações do mesmo descuido

**Leitura fora dos limites.** O Heartbleed. Nada é sobrescrito, mas segredos saem.

**Estouro de inteiro.** Um número de 32 bits vai até cerca de 4,29 bilhões e depois **recomeça do zero**, como um odômetro. Um programa recebe a quantidade de itens e reserva `quantidade * 16` bytes. Com 268.435.457 itens, a conta dá 2³² + 16, e sobram **16**. Reserva-se espaço para um item e copiam-se milhões.

**Sinal trocado.** O teste `if (n < 100)` parece prudente. O número chega como −1, passa no teste e, na hora de copiar, é lido sem sinal: 4.294.967.295.

**Uso após liberação** (*use-after-free*). O programa devolve um pedaço de memória e continua a usá-lo. Nesse intervalo, o sistema o entregou a outro dado, talvez controlado pelo atacante.

**Formato.** Em `printf(entrada)`, a função trata a entrada como **instruções de formatação**, algumas das quais leem e até escrevem memória. O certo é `printf("%s", entrada)`. É uma injeção, igual às do capítulo 28.

---

## 30.3 Tornar o ataque caro

Reescrever décadas de C levará décadas. Enquanto isso, compiladores e sistemas dificultam a exploração. Cada proteção responde a um passo do ataque, e cada uma teve sua resposta:

- **NX** (ou DEP) impede executar memória de dados. O atacante não pode mais injetar código. Em resposta, passou a encadear pedaços de código **já existentes** no programa, técnica chamada ROP.
- **ASLR** embaralha os endereços a cada execução. Para encadear pedaços, é preciso saber onde estão. Em resposta, usa-se antes uma falha de **vazamento** que revele um endereço.
- O **canário** é um valor secreto posto antes do endereço de retorno. Um estouro contínuo o altera, e o programa aborta. Não cobre outros tipos de falha.
- **CFI** restringe para onde o programa pode desviar. Nem sempre está ativo.

Sozinha, cada uma foi contornada. Juntas, exigem duas ou três falhas combinadas em vez de uma. É a defesa em profundidade. Mas nenhuma **corrige** o erro: costumam converter uma invasão em uma queda do programa, o que é um grande avanço e ainda é uma falha.

```bash
gcc -O2 -Wall -fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie programa.c
```

A solução de raiz é escrever o que for novo, sobretudo o que lê dados externos, em linguagens **seguras em memória**, como Go e Rust. Lembre também que um programa em Python pode chamar bibliotecas em C por baixo, e herda as falhas delas.

---

## 30.4 Pedir demais

Nem toda falha invade. Algumas só esgotam, e bastam poucos bytes:

- **Memória.** Uma mensagem declara ter 4 GB, e o servidor os reserva **antes** de receber. Defina um máximo e reserve à medida que os dados chegam.
- **Processador.** Certas expressões regulares, como `(a+)+$`, testam um número de combinações que **dobra** a cada letra. Com trinta letras `a` seguidas de `!`, são cerca de um bilhão de tentativas. Chama-se **ReDoS**.
- **Disco.** Registros ou envios sem limite.
- **Parâmetros escolhidos pelo cliente.** Se ele define quantas repetições terá um hash lento, pedirá um bilhão.

A regra cobre todos os casos: **todo recurso que o cliente controla precisa de um teto.**

Outras causas frequentes completam a lista: senhas fixas no equipamento; mensagens de erro que revelam caminhos e versões; e **duas escritas para o mesmo recurso**. Um filtro bloqueia `/admin`, e o servidor também atende a `/Admin`, `/admin/` e `/%61dmin`. Quem filtra e quem executa precisam enxergar a mesma coisa, a canonicalização do capítulo 25.

---

## 30.5 Procurar surpresas

Testes comuns verificam que o programa faz o esperado com entradas normais. As falhas acima moram em entradas que ninguém imaginou. O ***fuzzing*** as gera aos milhares e observa.

| Tipo | Como gera | Força e limite |
|---|---|---|
| **Aleatório** | Bytes quaisquer | Trivial; para na primeira validação |
| **Por mutação** | Altera exemplos válidos | Passa da entrada e chega mais fundo |
| **Por geração** | Conhece o formato | Preciso; dá trabalho |
| **Guiado por cobertura** | Guarda as entradas que alcançam código novo | O mais eficaz: AFL++, libFuzzer |

Veja um leitor de mensagens com um defeito e um *fuzzer* por mutação:

```python
import random

def ler(dados: bytes) -> bytes:
    """Formato: [tamanho][conteúdo][fim=0xFF]"""
    n = dados[0]
    if dados[1 + n] != 0xFF:            # confia no tamanho recebido
        raise ValueError("marcador ausente")
    return dados[1:1 + n]

valido = bytes([3]) + b"abc" + b"\xff"
assert ler(valido) == b"abc"

random.seed(1)
falhas = set()
for _ in range(5000):
    caso = bytearray(valido)
    caso[random.randrange(len(caso))] = random.randrange(256)
    try:
        ler(bytes(caso))
    except ValueError:
        pass                            # recusa prevista
    except Exception as e:
        falhas.add(type(e).__name__)

print(falhas)                           # {'IndexError'}
```

O teste com `valido` passa, e o programa parece correto. O *fuzzer* troca um byte ao acaso, cinco mil vezes. Quando altera o primeiro, o tamanho passa a mentir. `ValueError` é uma recusa **planejada**; `IndexError` é o programa sendo **surpreendido**. Em Python, a surpresa vira uma exceção. A mesma lógica em C seria o Heartbleed.

### Encontrei uma falha. E agora?

Guarde a entrada que a provocou e confirme que se repete. **Reduza-a** ao menor caso que ainda falha, o que quase sempre revela a causa. Em C, use o **AddressSanitizer** (`-fsanitize=address`), que acusa o erro no instante em que ocorre; sem ele, a memória corrompida pode derrubar o programa só muito depois, em um lugar inocente. Avalie a gravidade: é leitura ou **escrita**? O atacante controla o valor? E, corrigida a falha, transforme a entrada em um teste permanente.

Outros métodos completam o quadro. A **análise estática** examina o código sem executá-lo (Semgrep, CodeQL). E a **revisão humana** segue o dado externo, da entrada até o uso perigoso, tema do próximo capítulo.

---

## 30.6 Um leitor em que se pode confiar

Antes de escrever código que interpreta dados de desconhecidos:

- [ ] Todo tamanho é comparado a um **máximo** e ao que **realmente** chegou
- [ ] Contas com tamanhos são protegidas contra estouro
- [ ] Tamanhos usam tipos sem sinal
- [ ] Há tempo limite de leitura
- [ ] Comando desconhecido é recusado
- [ ] Em caso de erro, encerra de forma limpa e registra
- [ ] O processo tem poucos privilégios e está isolado
- [ ] O *fuzzing* roda a cada mudança

---

## Resumo

- Muitas falhas graves nascem de acreditar em um tamanho ou número recebido.
- As proteções do sistema encarecem o ataque e não corrigem o erro.
- Sem tetos, poucos bytes esgotam memória, disco ou processador.
- *Fuzzing* encontra o que ninguém pensou em testar.

## Exercícios

1. Corrija a função `ler` para que nunca seja surpreendida. Rode o *fuzzer* de novo.
2. Com 32 bits, quanto dá 268.435.458 × 16? Por que isso é perigoso?
3. Por que uma falha que "só vaza um endereço de memória" pode ser parte de um ataque grave?
4. No chat do capítulo 16, o servidor reserva a memória do tamanho declarado, um campo de 4 bytes. Descreva o ataque e a correção.

<details><summary>Respostas</summary>

1. Antes de acessar: `if not dados or len(dados) != dados[0] + 2: raise ValueError("tamanho inválido")`. O conjunto `falhas` fica vazio.
2. 2³² + 32, que em 32 bits vira 32. O programa reserva 32 bytes e copia dados de centenas de milhões de itens.
3. O endereço revela onde o código foi carregado e anula o ASLR, abrindo caminho para explorar uma segunda falha.
4. Cada conexão declara 4 GB, e poucas delas esgotam a memória. Defina um máximo, por exemplo, 64 KB, e recuse acima disso antes de reservar.
</details>

## A seguir

Vimos falhas em excesso para que alguém se lembre de todas em uma sexta-feira às 18h, com a promoção começando no sábado. A solução não é memória melhor, e sim um **processo** que não dependa dela.

**Fontes:** Forshaw, caps. 9 e 10; Stuttard & Pinto, cap. 16. Heartbleed (CVE-2014-0160), ReDoS e as ferramentas atuais foram complementados.

---

**Navegação:** ← [29. Ataques no navegador e na interação com o usuário](29-ataques-no-navegador.md) · [Índice](00-indice.md) · [31. Engenharia de segurança](31-engenharia-de-seguranca.md) →
