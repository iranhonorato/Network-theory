# 30. Vulnerabilidades de software

**Neste capítulo:** o que há por baixo da aplicação. Servidores, bibliotecas e protocolos escritos em C também recebem dados de desconhecidos.
**Pré-requisito:** [capítulo 29](29-ataques-no-navegador.md) e a análise de protocolos do [capítulo 16](16-analise-de-protocolos.md), em especial os campos de **tamanho**.

---

## 30.1 Classes de consequência

| Classe | O que permite |
|---|---|
| **Execução remota de código** (RCE) | Rodar comandos na máquina. A mais grave |
| **Vazamento de informação** | Ler memória ou arquivos |
| **Contorno de autenticação** | Entrar sem credencial |
| **Contorno de autorização** | Fazer mais do que o permitido |
| **Negação de serviço** | Travar ou esgotar |

---

## 30.2 Corrupção de memória

### Linguagens

- **Sem proteção automática**: C, C++. O programador controla a memória.
- **Com proteção**: Python, Java, Go, Rust (fora de `unsafe`). Verificam limites.
- Atenção: um programa em Python pode usar bibliotecas em C.

### Estouro de buffer

```c
char nome[16];
strcpy(nome, entrada);      /* não verifica o tamanho */
```

> Despejar um litro em um copo de 200 ml. O excesso molha o que está ao lado. Na memória, "ao lado" pode estar o endereço de retorno da função.

```
[ nome: 16 bytes ][ outras variáveis ][ endereço de retorno ]
  AAAAAAAAAAAAAAAA AAAAAAAAAAAAAAAAAA   valor do atacante
```

Ao terminar, a função "volta" para onde o atacante escolheu.

### Outros tipos

- **Leitura fora dos limites**: caso do **Heartbleed** (2014). O cliente dizia "devolva estes 64 mil bytes" e enviava um só. O OpenSSL acreditava no **tamanho declarado** e devolvia memória vizinha, com senhas e chaves.
- **Estouro de inteiro**: em 32 bits, `quantidade * 16` pode dar a volta e resultar em um número pequeno. Aloca-se pouco e copia-se muito.
- **Sinal trocado**: tamanho −1 passa no teste `n < 100` e vira 4 bilhões ao copiar.
- **Uso após liberação** (*use-after-free*): usar memória já devolvida ao sistema.
- **Formato** (*format string*): `printf(entrada)` permite ler e escrever memória. O certo é `printf("%s", entrada)`.

O padrão se repete: **confiar em um tamanho ou número vindo de fora**.

---

## 30.3 Mitigações

| Proteção | O que faz | Limite |
|---|---|---|
| **DEP/NX** | Memória de dados não executa | ROP reaproveita código já existente |
| **ASLR** | Embaralha endereços | Um vazamento de memória os revela |
| **Canário** | Valor antes do endereço de retorno; se mudar, o programa aborta | Não cobre todos os tipos |
| **CFI** | Restringe desvios de execução | Nem sempre ativo |

- Cada uma pode ser contornada **sozinha**. Juntas, encarecem muito o ataque: defesa em profundidade.
- Elas não corrigem a falha. Costumam transformar uma invasão em uma queda do programa.
- A solução de raiz é usar linguagens **seguras em memória** no código novo que lida com dados externos.

```bash
gcc -O2 -Wall -fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie programa.c
```

---

## 30.4 Esgotamento de recursos

- **Memória**: a mensagem declara 4 GB e o servidor aloca antes de receber.
  - Defesa: limite máximo; aloque conforme os dados chegam.
- **Disco**: registros ou envios sem limite.
- **CPU, por complexidade do algoritmo**:
  - **ReDoS**: uma expressão regular como `(a+)+$` pode levar tempo exponencial com `aaaaaaaaaaaaaaaaaaaaaaaaaaaa!`.
  - Colisões em tabelas de hash transformam buscas rápidas em lentas.
- **Criptografia configurável**: aceitar do cliente o número de repetições de um hash permite pedir bilhões.

Regra: **todo recurso controlado pelo cliente precisa de um teto.**

---

## 30.5 Outras causas frequentes

- **Credenciais fixas** no código ou no equipamento.
- **Erros detalhados** que revelam caminhos, versões e consultas.
- **Canonicalização**: duas escritas para o mesmo recurso (`/Admin`, `/admin/`, `%61dmin`). O filtro vê uma e o sistema abre a outra.
- **Conversão de texto**: um caractere Unicode "parecido" vira `'` depois do filtro.

---

## 30.6 Encontrando falhas

### Fuzzing

Enviar entradas inesperadas em grande quantidade e observar.

| Tipo | Como |
|---|---|
| **Aleatório** | Bytes quaisquer; simples, mas para logo na validação |
| **Por mutação** | Altera exemplos válidos |
| **Por geração** | Conhece o formato e cria variações |
| **Guiado por cobertura** | Mantém entradas que alcançam código novo: AFL++, libFuzzer |

### Exemplo: um leitor com defeito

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

- `ValueError` é uma recusa planejada. `IndexError` é o programa sendo **surpreendido**.
- Em Python, o resultado é uma exceção. Em C, seria uma leitura fora dos limites.

### Triagem

1. O problema é **reproduzível**? Guarde a entrada.
2. **Reduza** a entrada ao mínimo.
3. Use detectores: **AddressSanitizer** (`-fsanitize=address`) aponta o erro no momento exato, e não muito depois.
4. Avalie: leitura ou **escrita**? O atacante controla o valor?

### Outras técnicas

- **Análise estática**: examina o código sem executar (Semgrep, CodeQL).
- **Revisão humana**: siga o dado externo da entrada até o uso perigoso.
- **Testes**: transforme cada falha corrigida em um teste permanente.

---

## 30.7 Um leitor de protocolo seguro

- [ ] Todo tamanho comparado com um **máximo** e com o que **realmente** chegou
- [ ] Contas com tamanhos protegidas contra estouro
- [ ] Tipos sem sinal para tamanhos
- [ ] Tempo limite de leitura
- [ ] Comando desconhecido: recusar
- [ ] Erro: encerrar de forma limpa e registrar
- [ ] Processo com poucos privilégios, isolado
- [ ] Fuzzing na integração contínua

---

## Resumo

- Muitas falhas graves vêm de confiar em tamanhos recebidos.
- Mitigações encarecem o ataque, mas não corrigem a causa.
- Recursos sem limite são convites à negação de serviço.
- Fuzzing encontra surpresas que testes comuns não procuram.

## Exercícios

1. Corrija a função `ler`.
2. Por que ASLR perde força se houver um vazamento de memória?
3. No chat do capítulo 16, o servidor aloca o tamanho declarado, de 4 bytes. Qual o risco?

<details><summary>Respostas</summary>

1. Antes de acessar, verificar: `if not dados or len(dados) != dados[0] + 2: raise ValueError("tamanho inválido")`.
2. O endereço vazado revela onde o código foi carregado, e o embaralhamento deixa de esconder.
3. Até 4 GB por conexão, com esgotamento de memória. Defina um limite, por exemplo, 64 KB.
</details>

**Fontes:** Forshaw, caps. 9 e 10; Stuttard & Pinto, cap. 16. Heartbleed, ReDoS e ferramentas atuais foram complementados.

---

**Navegação:** ← [29. Ataques no navegador e na interação com o usuário](29-ataques-no-navegador.md) · [Índice](00-indice.md) · [31. Engenharia de segurança](31-engenharia-de-seguranca.md) →
