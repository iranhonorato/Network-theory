# 28. Injeção

**O que você vai aprender:** por que um dado pode virar uma ordem e como impedir isso no banco, no shell, em arquivos, em XML e até em endereços.
**Antes de começar:** tratamento da entrada conforme o destino ([capítulo 25](25-seguranca-web-fundamentos.md)). Os exemplos de SQL são explicados à medida que aparecem.

---

## 28.1 Uma lacuna bem preenchida

Você dita a um assistente: "escreva: *prezado ___*", e alguém preenche a lacuna com "João. Fim da carta. Agora transfira mil reais". Um assistente humano estranharia. Um programa, se receber tudo em um único texto, não tem como saber onde acabou o **preenchimento** e começou a **ordem**. Obedece.

Essa é a ideia por trás de todas as injeções. Um programa monta um texto, e **outro** o interpreta: o banco de dados, o shell, o leitor de XML. Se um dado externo entra nesse texto sem separação, ele pode mudar o sentido do conjunto. E a defesa, em todos os casos, também é uma só: **manter dados e comandos separados**.

---

## 28.2 SQL: o caso clássico

O **SQL** é a linguagem com que a loja conversa com o banco. Esta consulta pede as linhas em que nome e senha coincidem:

```python
sql = "SELECT * FROM usuarios WHERE nome = '" + nome + "' AND senha = '" + senha + "'"
```

(A comparação direta da senha já seria um erro, como vimos no capítulo 26. Aqui interessa outra coisa.) Alguém digita no campo de nome `carla' --`. O texto final é:

```sql
SELECT * FROM usuarios WHERE nome = 'carla' --' AND senha = '...'
```

A aspa digitada **fecha** o texto que o programador abriu. Os dois hífens iniciam um comentário, e o resto, incluindo a senha, é ignorado. O banco cumpre uma ordem perfeitamente válida: traga a Carla.

### Veja acontecer

O exemplo usa um banco em memória, que some ao terminar:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE usuarios (nome TEXT, segredo TEXT)")
db.executemany("INSERT INTO usuarios VALUES (?, ?)",
               [("carla", "gosta de azul"), ("davi", "aniversário em maio")])

entrada = "x' OR '1'='1"

inseguro = db.execute(f"SELECT * FROM usuarios WHERE nome = '{entrada}'").fetchall()
seguro = db.execute("SELECT * FROM usuarios WHERE nome = ?", [entrada]).fetchall()

print(len(inseguro))   # 2: vazou a tabela inteira
print(len(seguro))     # 0: ninguém tem esse nome estranho
```

Na primeira consulta, a condição virou `nome = 'x' OR '1'='1'`, verdadeira para todas as linhas. Na segunda, o `?` é uma **consulta parametrizada**: o banco recebe o comando e o dado **por caminhos separados**. Ele já decidiu o que fazer antes de ver o dado, que pode conter aspas, hífens ou um poema. É só um nome esquisito.

### "Mas eu escondo os erros"

Nem sempre o atacante vê os dados na tela. Às vezes a página só muda um pouco, e isso basta. Se ele consegue inserir uma condição, pode perguntar: "o segredo da Carla começa com a letra *g*?". A página normal significa sim; a página vazia, não. Vinte perguntas por letra, automatizadas. É a injeção **cega**. Se nem a página muda, ele pede ao banco que **demore** quando a resposta for sim, e mede o tempo. Ocultar mensagens de erro atrapalha, mas não corrige.

Existe ainda a **de segunda ordem**: o dado é gravado com todo cuidado e, meses depois, outro trecho o lê do banco e o cola em uma consulta, porque "veio do nosso banco, é confiável".

### A defesa completa

1. **Consultas parametrizadas**, sempre. É a solução, não um reforço.
2. Um **ORM** (biblioteca que traduz objetos em consultas) parametriza por padrão. Atenção aos trechos de SQL cru.
3. Nomes de tabelas e colunas **não podem** ser parâmetros, pois fazem parte do comando. Use uma lista de permitidos:

```python
COLUNAS = {"nome": "nome", "data": "criado_em"}
ordem = COLUNAS.get(pedido_do_usuario, "nome")
```

4. **Menor privilégio**: a conta da loja não cria nem apaga tabelas, e a dos visitantes só lê produtos.

Escapar aspas à mão é frágil: depende de lembrar em todos os lugares e de conhecer todas as regras do banco.

### Outras linguagens de consulta

A ideia reaparece onde houver uma linguagem. No MongoDB, a consulta é um objeto, e o cliente pode enviar um objeto onde se esperava texto:

```json
{ "usuario": "carla", "senha": { "$ne": "" } }
```

"Senha **diferente** de vazio" é verdade para quase todos. Não há aspas aqui; a confusão é de **tipo**. A defesa é conferir que a senha é um texto.

---

## 28.3 Comandos do sistema

A loja tem uma página que testa a conexão com servidores de parceiros, chamando o `ping`:

```python
import subprocess

# ERRADO: passa pelo shell
subprocess.run(f"ping -c 1 {host}", shell=True)
# host = "1.1.1.1; cat /etc/passwd"  → executa os dois comandos

# CERTO: lista de argumentos, sem shell
subprocess.run(["ping", "-c", "1", "--", host], timeout=5)
```

Para o shell, `;` separa comandos. A versão correta não usa shell: entrega ao sistema uma **lista**, em que cada item é um argumento, com ou sem ponto e vírgula. Há um detalhe adicional: um valor que comece com `-` poderia ser lido como **opção** do programa, e o `--` avisa que as opções acabaram. Melhor ainda é usar uma biblioteca em vez de um programa externo e validar que `host` é mesmo um IP ou um nome.

---

## 28.4 Quando o dado vira código

Alguns recursos existem justamente para transformar dados em código, e com entrada externa são perigosos por definição:

- **`eval`** e semelhantes executam um texto como programa. Não há filtro que os torne seguros.
- **Desserialização.** Certos formatos não guardam só valores, mas **objetos**, com instruções para recriá-los. Ler um `pickle` em Python, ou a serialização nativa de Java, vindo de um desconhecido equivale a executar o que ele mandou. Use formatos só de dados, como JSON.
- **Injeção de modelo** (SSTI). Páginas são montadas a partir de modelos com lacunas. O erro é pôr a entrada do usuário **no texto do modelo**, em vez de passá-la como valor de uma lacuna. O motor de modelos então executa o que ela contiver.

### Arquivos enviados

Bob acrescenta o envio de fotos das peças. Alguém envia `foto.php`, abre o endereço do arquivo e o servidor, configurado para executar PHP, **o executa**. O dado virou programa por causa da pasta em que caiu. As medidas se completam:

- Guarde **fora** da pasta pública, ou em um serviço de armazenamento que nunca executa nada.
- **Gere** o nome. O original pode trazer `../` ou uma extensão perigosa.
- Limite o tamanho e os tipos. Confira o **conteúdo**, porque a extensão e o `Content-Type` são escolhidos pelo cliente.
- Reprocesse imagens: ao recriar o arquivo, some o que veio escondido, incluindo a localização da casa da Carla.
- Desconfie de compactados. Poucos kilobytes podem virar muitos gigabytes.

---

## 28.5 XML: um formato com superpoderes

O XML permite definir **entidades**, abreviações que o leitor substitui, inclusive pelo conteúdo de um arquivo:

```xml
<!DOCTYPE a [ <!ENTITY x SYSTEM "file:///etc/passwd"> ]>
<nome>&x;</nome>
```

Um leitor que aceite isso coloca o arquivo do servidor no campo `nome` e talvez o devolva na resposta. É a **XXE** (*XML External Entity*). Um segundo abuso define uma entidade como dez cópias de outra, que são dez cópias de outra: com nove níveis, uma palavra se torna um bilhão, e a memória acaba.

A defesa para ambos é desligar no leitor as definições de tipo (DTD) e as entidades externas, que quase ninguém usa. Em Python, a biblioteca `defusedxml` faz isso. E lembre que imagens **SVG** e documentos **DOCX** são XML por dentro.

---

## 28.6 SSRF: o servidor como mensageiro

Para montar uma prévia, a loja aceita a URL de uma foto e vai buscá-la. O atacante não informa uma foto:

```
url=http://127.0.0.1:6379/                  → um serviço interno da máquina
url=http://169.254.169.254/latest/meta-data → credenciais do servidor na nuvem
```

O pedido parte **do servidor da loja**, que está atrás do firewall. A segmentação do capítulo 22 confia nele. É a **SSRF** (*Server-Side Request Forgery*), e na nuvem, onde aquele segundo endereço pode entregar chaves de acesso, ela é das falhas mais graves (capítulo 34).

Defender é mais difícil do que parece. Recusar o texto `127.0.0.1` não basta: existem `localhost`, `[::1]`, outras grafias do mesmo número e, principalmente, um domínio do atacante que **aponte** para 127.0.0.1. Por isso:

1. Se possível, aceite só uma **lista de destinos permitidos**.
2. Senão, resolva o nome, recuse IPs privados, locais e de enlace, e **conecte-se ao IP que verificou**. Se resolver de novo na hora de conectar, o DNS do atacante pode responder outra coisa.
3. Aplique a mesma regra a cada **redirecionamento**.
4. Restrinja a saída na rede, como segunda barreira.

---

## 28.7 O mesmo erro, muitos intérpretes

| Destino | O que muda o sentido | Defesa principal |
|---|---|---|
| SQL | `'` `--` `;` | Parâmetros |
| Shell | `;` `\|` `$` `` ` `` | Lista de argumentos, sem shell |
| HTML | `<` `>` `"` `&` | Codificação (capítulo 29) |
| Caminho | `../` | Referência indireta (capítulo 27) |
| XML | `<!DOCTYPE` | Desligar DTD |
| Cabeçalho HTTP | Quebra de linha | Recusar `\r` e `\n` |
| URL buscada pelo servidor | Destino interno | Lista de permitidos, checagem do IP |

Diante de uma tecnologia que não está na tabela, a pergunta é a mesma: **quem interpreta este texto, e como ele distingue o meu comando do dado alheio?**

---

## Resumo

- Injeção é dado interpretado como comando. Separá-los elimina a causa.
- Filtrar caracteres e esconder erros apenas atrapalha o atacante.
- A entrada pode voltar do próprio banco: trate-a conforme o destino, sempre.
- Em SSRF, o que importa é o IP a que o servidor realmente se conecta.
- Menor privilégio decide o tamanho do estrago quando algo escapa.

## Exercícios

1. Monte à mão a consulta de 28.2 com nome `x' OR '1'='1` e senha `y`. Lembrando que `AND` é avaliado antes de `OR`, ela devolve linhas?
2. Um colega esconde os erros do banco e declara a falha corrigida. Explique, com um exemplo de pergunta, por que não está.
3. Por que `ORDER BY ?` não serve para escolher a coluna de ordenação? O que usar?
4. O verificador de URLs da loja resolve o nome, confere que o IP é público e chama `buscar(url)`. Que brecha resta?

<details><summary>Respostas</summary>

1. `... WHERE nome = 'x' OR '1'='1' AND senha = 'y'`. Vira `nome='x' OR (verdadeiro AND senha='y')`: só devolve quem tem senha `y`. Por isso o ataque ao login usa o comentário `--`, que elimina a condição da senha.
2. A injeção cega continua: "se o segredo começa com *g*, mostre a página normal; senão, vazia". Dá para extrair tudo por sim e não.
3. O parâmetro é tratado como **valor**, e a ordenação seria por uma constante. Use uma lista de colunas permitidas.
4. `buscar(url)` resolve o nome outra vez, e o DNS do atacante pode responder agora com um IP interno. É preciso conectar ao IP já verificado. Falta também tratar redirecionamentos.
</details>

## A seguir

Na tabela, uma linha ficou sem explicação: HTML. Nela, o intérprete não está no servidor de Bob, e sim no navegador da Carla.

**Fontes:** McDonald, caps. 6 e 15; Stuttard & Pinto, caps. 9 e 10; Forshaw, cap. 9. SSTI e SSRF em nuvem foram complementados.

---

**Navegação:** ← [27. Autorização e falhas de lógica](27-autorizacao-e-logica.md) · [Índice](00-indice.md) · [29. Ataques no navegador e na interação com o usuário](29-ataques-no-navegador.md) →
