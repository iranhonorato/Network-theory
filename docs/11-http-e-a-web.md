# 11. HTTP e a Web

**Neste capítulo:** a conversa entre navegador e servidor. É o vocabulário de toda a Parte V.
**Pré-requisito:** [capítulo 10](10-dns.md). O nome já virou IP. Agora pedimos a página.

---

## 11.1 As peças

### URL

```
https://loja.exemplo:443/produtos/42?cor=azul#avaliacoes
└─┬─┘   └────┬─────┘└┬┘ └────┬─────┘└───┬───┘└────┬────┘
esquema     host   porta  caminho   consulta  fragmento
```

O **fragmento** (`#...`) fica no navegador. Não é enviado ao servidor.

### Estrutura da conversa

- O cliente envia um **pedido**; o servidor devolve uma **resposta**.
- O HTTP **não guarda estado**: cada pedido é independente. O login só funciona graças aos cookies (11.5).

---

## 11.2 Pedido e resposta

```http
POST /login HTTP/1.1
Host: loja.exemplo
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 25

usuario=ana&senha=segredo
```

```http
HTTP/1.1 302 Found
Location: /conta
Set-Cookie: sessao=8f3a...; HttpOnly; Secure; SameSite=Lax
Content-Length: 0
```

- **Host** é obrigatório no HTTP/1.1: um mesmo IP pode hospedar muitos sites.
- Uma **linha em branco** separa cabeçalhos e corpo.

> **Lembre-se.** Tudo no pedido é escrito pelo cliente: método, caminho, cabeçalhos, cookies e corpo. O servidor não pode confiar em nenhum deles. Essa frase resume a Parte V.

---

## 11.3 Métodos

| Método | Intenção | Seguro* | Idempotente** |
|---|---|---|---|
| GET | Ler | Sim | Sim |
| HEAD | Ler só os cabeçalhos | Sim | Sim |
| POST | Criar ou executar | Não | Não |
| PUT | Substituir | Não | Sim |
| PATCH | Alterar em parte | Não | Não |
| DELETE | Remover | Não | Sim |

\* Seguro: não altera nada no servidor.
\** Idempotente: repetir tem o mesmo efeito que fazer uma vez.

**Regra prática:** GET nunca deve mudar dados. Se `/excluir?id=5` funcionar por GET, basta um link ou uma imagem para disparar a exclusão (capítulo 24).

### REST

Estilo que usa URLs para **recursos** e métodos para **ações**: `GET /pedidos/7`, `DELETE /pedidos/7`.

---

## 11.4 Códigos de status

| Faixa | Significado | Exemplos |
|---|---|---|
| 2xx | Sucesso | 200 OK, 201 Criado |
| 3xx | Redirecionamento | 301 Permanente, 302 Temporário, 304 Não modificado |
| 4xx | Erro do cliente | 400, 401, 403, 404, 429 |
| 5xx | Erro do servidor | 500, 502, 503 |

- **401**: não sei quem você é (falta autenticação).
- **403**: sei quem você é, mas não pode (falta autorização).

---

## 11.5 Cookies e sessões

1. O servidor envia `Set-Cookie: sessao=abc`.
2. O navegador guarda e devolve `Cookie: sessao=abc` em **todo** pedido àquele site.
3. O servidor usa o identificador para achar a sessão.

| Atributo | Efeito |
|---|---|
| `HttpOnly` | JavaScript não consegue ler |
| `Secure` | Só viaja por HTTPS |
| `SameSite` | Limita o envio em pedidos vindos de outros sites |
| `Domain` / `Path` | Onde o cookie vale |
| `Max-Age` | Por quanto tempo |

Quem obtém o cookie de sessão **vira** o usuário. O capítulo 21 trata de protegê-lo.

---

## 11.6 Cache, proxies e CDN

- **Cache do navegador**: `Cache-Control: max-age=3600`.
- **Validação**: "tenho a versão `ETag: x1`; mudou?" Se não, `304`, sem reenviar o corpo.
- **Proxy**: intermediário do lado do cliente.
- **Proxy reverso**: intermediário do lado do servidor. Faz TLS, cache e balanceamento.
- **CDN**: rede de proxies reversos no mundo todo. Aproxima o conteúdo do usuário e reduz a **propagação** (capítulo 2).

> Páginas pessoais devem usar `Cache-Control: no-store`. Um cache compartilhado mal configurado pode entregar a conta de uma pessoa a outra.

---

## 11.7 Evolução do protocolo

| Versão | Transporte | Avanço |
|---|---|---|
| HTTP/1.0 | TCP | Uma conexão por objeto |
| HTTP/1.1 | TCP | Conexões persistentes |
| HTTP/2 | TCP + TLS | Binário; vários pedidos em paralelo na mesma conexão |
| HTTP/3 | QUIC (UDP) | Sem bloqueio entre fluxos; início mais rápido |

O significado (métodos, códigos, cabeçalhos) é o mesmo em todas.

### Exemplo: página com 10 imagens pequenas, RTT de 50 ms

- **HTTP/1.0 em série**: 2 RTTs por objeto × 11 = **1,1 s**.
- **HTTP/1.1 persistente em série**: 1 RTT de conexão + 11 = **0,6 s**.
- **HTTP/2**: conexão + página + imagens juntas ≈ **0,15 s**.

(Sem contar TLS e tempo de transmissão.)

---

## 11.8 Dentro do navegador e do servidor

### Navegador

1. Lê o **HTML** e monta o **DOM**, a árvore da página.
2. Aplica o **CSS**.
3. Executa o **JavaScript**, que pode ler e alterar o DOM e fazer novos pedidos.

O navegador executa código de desconhecidos o tempo todo. Por isso isola os sites entre si com a **política de mesma origem** (capítulo 20).

### Servidor

- **Estático**: devolve arquivos.
- **Dinâmico**: um programa monta a resposta, normalmente consultando um **banco de dados**.

```
navegador → proxy reverso → aplicação → banco de dados
                                     ↘ cache, outros serviços
```

Cada seta é uma fronteira em que dados não confiáveis podem ser mal interpretados.

### Codificações

| Tipo | Exemplo | Uso |
|---|---|---|
| URL | espaço → `%20` | Endereços |
| HTML | `<` → `&lt;` | Mostrar texto na página |
| Base64 | `Ana` → `QW5h` | Dados binários em texto |

**Codificar não é criptografar.** Qualquer um desfaz Base64.

---

## 11.9 Testando

```bash
curl -v https://example.com/          # mostra pedido e resposta
curl -I https://example.com/          # só os cabeçalhos
curl -X POST -d "a=1" https://httpbin.org/post
```

No navegador, **F12 → Rede** mostra cada pedido.

---

## Resumo

- HTTP é pedido e resposta, sem estado. Cookies criam a sessão.
- GET lê; os outros métodos alteram.
- Cache e CDN reduzem distância e carga.
- HTTP/2 e HTTP/3 mudam o transporte, não o significado.
- Todo o conteúdo do pedido está sob controle do cliente.

## Exercícios

1. Qual código devolver a um usuário logado que tenta abrir a área administrativa?
2. Por que `HttpOnly` ajuda mesmo que o site tenha uma falha de XSS?
3. `c2VuaGE=` em um cookie está protegido?

<details><summary>Respostas</summary>

1. 403. Alguns sites preferem 404 para não revelar que a página existe.
2. O código injetado não consegue ler o cookie, embora ainda possa agir na página.
3. Não. É Base64 de "senha".
</details>

**Fontes:** Kurose & Ross, §2.1–2.2 e §2.6; Tanenbaum, §7.3 e §7.5; McDonald, caps. 2–4; Stuttard & Pinto, cap. 3. HTTP/3 foi complementado.

---

**Navegação:** ← [10. DNS: os nomes da Internet](10-dns.md) · [Índice](00-indice.md) · [12. A vida de uma requisição](12-a-vida-de-uma-requisicao.md) →
