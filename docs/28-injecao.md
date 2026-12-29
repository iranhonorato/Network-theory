# 28. Injeção

**Neste capítulo:** o que acontece quando **dados** são interpretados como **comandos**.
**Pré-requisito:** [capítulo 27](27-autorizacao-e-logica.md). Uma injeção permite contornar toda a autorização que acabamos de construir.

---

## 28.1 A ideia única por trás de todas

Um programa monta um texto que **outro programa** vai interpretar: banco, shell, leitor de XML.

> **Analogia.** Você dita ao secretário: "Escreva: prezado ___". Alguém preenche a lacuna com "João. Fim da carta. Agora transfira mil reais". Se o secretário não distingue o **preenchimento** da **instrução**, ele obedece.

A defesa é sempre a mesma: **manter dados e comandos separados**.

---

## 28.2 Injeção de SQL

### O código vulnerável

```python
sql = "SELECT * FROM usuarios WHERE nome = '" + nome + "' AND senha = '" + senha + "'"
```

### O ataque

Com `nome` igual a `ana' --`:

```sql
SELECT * FROM usuarios WHERE nome = 'ana' --' AND senha = '...'
```

- A aspa fecha o texto. `--` transforma o resto em comentário. A senha nem é verificada.

### Experimente em um banco de brinquedo

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE usuarios (nome TEXT, segredo TEXT)")
db.executemany("INSERT INTO usuarios VALUES (?, ?)",
               [("ana", "gosta de redes"), ("bob", "esqueceu o backup")])

entrada = "x' OR '1'='1"

inseguro = db.execute(f"SELECT * FROM usuarios WHERE nome = '{entrada}'").fetchall()
seguro = db.execute("SELECT * FROM usuarios WHERE nome = ?", [entrada]).fetchall()

print(len(inseguro))   # 2: vazou a tabela inteira
print(len(seguro))     # 0: ninguém tem esse nome estranho
```

### Variações

| Tipo | Como o atacante obtém os dados |
|---|---|
| **Direta** (UNION) | Aparecem na própria página |
| **Por erro** | Aparecem na mensagem de erro |
| **Cega, por condição** | A página muda conforme verdadeiro ou falso |
| **Cega, por tempo** | A resposta demora se for verdadeiro |
| **Segunda ordem** | O dado é gravado com segurança e usado sem cuidado **depois** |

A "cega" mostra que esconder mensagens de erro **não corrige** a falha.

### Defesas

1. **Consultas parametrizadas**. O comando é enviado separado dos dados. É **a** solução.
2. **ORM**: parametriza por padrão. Cuidado com trechos de SQL cru.
3. Nomes de tabela e coluna **não** podem ser parâmetros. Use lista de permitidos:

```python
COLUNAS = {"nome": "nome", "data": "criado_em"}
ordem = COLUNAS.get(pedido_do_usuario, "nome")
```

4. **Menor privilégio**: a conta da aplicação não cria nem apaga tabelas.

Escapar aspas à mão é frágil. Não dependa disso.

---

## 28.3 NoSQL, LDAP e XPath

A ideia é a mesma em outras linguagens. No MongoDB, com um JSON inesperado:

```json
{ "usuario": "ana", "senha": { "$ne": "" } }
```

- "Senha **diferente** de vazio" é verdadeiro para quase todos.
- **Defesa:** verificar o **tipo**. Senha deve ser texto, não objeto.

---

## 28.4 Injeção de comandos do sistema

```python
import subprocess

# ERRADO: passa pelo shell
subprocess.run(f"ping -c 1 {host}", shell=True)
# host = "1.1.1.1; cat /etc/passwd"  → executa os dois comandos

# CERTO: lista de argumentos, sem shell
subprocess.run(["ping", "-c", "1", "--", host], timeout=5)
```

- O `--` impede que um valor começado por `-` seja lido como **opção**.
- Melhor ainda: use uma **biblioteca** em vez de chamar um programa externo.
- Valide: `host` deve ser um IP ou nome válido.

---

## 28.5 Execução de código

- **`eval`** e semelhantes com dados do usuário: nunca.
- **Desserialização insegura**: formatos que recriam **objetos** podem executar código ao serem lidos. Em Python, `pickle`; em Java, a serialização nativa.
  - Use formatos só de dados, como **JSON**.
- **Injeção de modelo** (SSTI): colocar entrada do usuário **dentro do modelo** da página, e não como valor dele.

---

## 28.6 Envio de arquivos

**Risco:** alguém envia `foto.php`, abre o endereço do arquivo e o servidor o **executa**.

- Guarde **fora** da pasta pública, ou em um serviço de armazenamento.
- **Gere** o nome do arquivo; não use o enviado.
- Limite **tamanho** e tipos permitidos.
- Confira o **conteúdo**, não só a extensão ou o `Content-Type`, que o cliente escolhe.
- Reprocesse imagens: elimina conteúdo embutido.
- Sirva de outro domínio, com `Content-Disposition: attachment` quando couber.
- Arquivos compactados podem ser "bombas": poucos KB viram muitos GB.

---

## 28.7 XML

### Entidade externa (XXE)

```xml
<!DOCTYPE a [ <!ENTITY x SYSTEM "file:///etc/passwd"> ]>
<nome>&x;</nome>
```

- Um leitor mal configurado abre o arquivo e o inclui na resposta.

### Bomba de XML

- Entidades que se referem umas às outras, dez vezes por nível. Poucas linhas viram gigabytes na memória.

**Defesa para ambos:** desativar DTD e entidades externas no leitor. Em Python, use `defusedxml`. Lembre que **SVG** e **DOCX** contêm XML.

---

## 28.8 SSRF: usar o servidor como intermediário

A aplicação busca uma URL escolhida pelo usuário, por exemplo, para gerar uma prévia.

```
url=http://127.0.0.1:6379/                  → serviço interno
url=http://169.254.169.254/latest/meta-data → credenciais da nuvem
```

- O firewall não ajuda: o pedido parte de **dentro**.

**Defesas:**

- lista de destinos **permitidos**, quando possível;
- resolver o nome e recusar IPs privados, locais e de enlace; **conectar ao IP já verificado**, para evitar que o DNS mude no meio do caminho;
- tratar redirecionamentos com a mesma regra;
- bloquear a saída na rede e exigir a versão protegida do serviço de metadados da nuvem.

---

## 28.9 Tabela geral

| Destino | Caracteres críticos | Defesa principal |
|---|---|---|
| SQL | `'` `--` `;` | Parâmetros |
| Shell | `;` `\|` `$` `` ` `` | Sem shell; lista de argumentos |
| HTML | `<` `>` `"` `&` | Codificação (capítulo 29) |
| Caminho | `../` | Referência indireta |
| XML | `<!DOCTYPE` | Desativar DTD |
| Cabeçalho HTTP | Quebra de linha | Recusar `\r` e `\n` |

---

## Resumo

- Injeção é dado interpretado como comando.
- Separar os dois resolve; filtrar caracteres apenas atrapalha o ataque.
- Vale para SQL, shell, XML, modelos e URLs.
- Menor privilégio limita o dano quando algo escapa.

## Exercícios

1. Um colega esconde os erros do banco e diz que a injeção foi corrigida. Está certo?
2. Por que o parâmetro não funciona em `ORDER BY ?` para escolher a coluna?
3. O filtro anti-SSRF recusa o texto `127.0.0.1`. Como contorná-lo?

<details><summary>Respostas</summary>

1. Não. A injeção cega continua possível.
2. O parâmetro é tratado como valor, e a ordenação seria por uma constante. Use lista de permitidos.
3. Com `localhost`, `[::1]`, outras grafias do IP ou um domínio próprio que aponte para 127.0.0.1. Por isso se verifica o IP **resolvido**.
</details>

**Fontes:** McDonald, caps. 6 e 15; Stuttard & Pinto, caps. 9 e 10; Forshaw, cap. 9. SSTI e SSRF em nuvem foram complementados.

---

**Navegação:** ← [27. Autorização e falhas de lógica](27-autorizacao-e-logica.md) · [Índice](00-indice.md) · [29. Ataques no navegador e na interação com o usuário](29-ataques-no-navegador.md) →
