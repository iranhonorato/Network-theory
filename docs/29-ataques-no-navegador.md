# 29. Ataques no navegador e na interação com o usuário

**Neste capítulo:** falhas do **site** que se manifestam no navegador ou se aproveitam de uma ação do usuário: XSS, CSRF, clickjacking e outras.
**Pré-requisito:** [capítulo 28](28-injecao.md). O XSS é uma injeção cujo interpretador é o **navegador da vítima**. A vítima imediata pode ser o usuário, mas a causa e a correção estão na aplicação, e o dano atinge os dois: um XSS na sessão de um administrador compromete o sistema inteiro. Reveja a política de mesma origem no [capítulo 25](25-seguranca-web-fundamentos.md).

---

## 29.1 XSS: script no site alheio

*Cross-site scripting*: o atacante faz o **seu site** entregar JavaScript dele.

### Por que é grave

- O script roda **na origem do seu site**. A política de mesma origem o considera legítimo.
- Ele pode ler a página, agir em nome do usuário, registrar o que se digita e mostrar um login falso.

### Exemplo

Um comentário na loja:

```html
Ótimo produto! <script>/* código do atacante */</script>
```

Se a página o exibir como veio, o código roda para **cada visitante**.

### Três tipos

| Tipo | Onde está o código | Quem é atingido |
|---|---|---|
| **Armazenado** | No banco de dados | Todos que abrirem a página |
| **Refletido** | No próprio pedido, devolvido na resposta | Quem clicar no link |
| **Baseado em DOM** | Tratado só pelo JavaScript da página | Quem clicar; pode nem chegar ao servidor |

**Refletido:**

```
https://loja.exemplo/busca?q=<script>...</script>
→ "Resultados para <script>...</script>"
```

**DOM:**

```javascript
// ERRADO: o fragmento da URL vira HTML
saida.innerHTML = decodeURIComponent(location.hash.slice(1));

// CERTO: tratado como texto
saida.textContent = decodeURIComponent(location.hash.slice(1));
```

---

## 29.2 Defesas contra XSS

### 1. Codificar na saída, conforme o contexto

| Contexto | Exemplo | Tratamento |
|---|---|---|
| Texto HTML | `<p>AQUI</p>` | `<` vira `&lt;` |
| Atributo | `value="AQUI"` | Sempre entre aspas; codificar `"` |
| URL | `href="AQUI"` | Aceitar só `http:` e `https:` |
| Dentro de JavaScript | `var x = "AQUI"` | Evite; passe por atributo `data-` ou JSON seguro |

- Bloquear `<script>` não basta: `<img src=x onerror=...>` também executa código.

### 2. Usar um framework que codifica por padrão

- React, Angular, Vue, Django e outros já fazem isso.
- Fique atento às **saídas de emergência**: `dangerouslySetInnerHTML`, `v-html`, `|safe`.

### 3. Se precisar aceitar HTML

- Use uma biblioteca de limpeza consolidada, como **DOMPurify**. Não escreva a sua.

### 4. Política de segurança de conteúdo (CSP)

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-R4nd0m'; object-src 'none'; base-uri 'none'
```

- Só executa scripts com o *nonce* da resposta, um valor novo a cada página. Um script injetado não o conhece.
- É uma **segunda** barreira. Não substitui a codificação.
- Comece com `Content-Security-Policy-Report-Only` para descobrir o que quebraria.

### 5. Cookies `HttpOnly`

- Impede a leitura do token, mas **não** as ações feitas a partir da página.

---

## 29.3 CSRF: pedido forjado

A vítima está logada na loja e visita um site malicioso:

```html
<form action="https://loja.exemplo/email" method="post" id="f">
  <input name="novo" value="atacante@mal.exemplo">
</form>
<script>document.getElementById("f").submit()</script>
```

- O navegador envia o pedido **com os cookies da loja**. Para o servidor, parece a vítima.
- O atacante não **lê** a resposta (mesma origem), mas não precisa: a ação já ocorreu. É a diferença entre enviar e ler.

> É como alguém colocar um papel na pilha de documentos que você assina sem ler.

### Defesas

1. **Token anti-CSRF**: valor imprevisível no formulário, conferido no servidor. O outro site não consegue lê-lo.
2. **`SameSite`** no cookie:

| Valor | Comportamento |
|---|---|
| `Strict` | Nunca vai em pedidos vindos de outro site |
| `Lax` | Vai só em navegação de topo por GET (clicar em um link) |
| `None` | Vai sempre; exige `Secure` |

3. **GET não altera dados** (capítulo 13). Sem isso, `Lax` não protege.
4. Conferir os cabeçalhos `Origin` ou `Sec-Fetch-Site`.
5. Pedir a senha de novo em ações críticas.

- Declare `SameSite` explicitamente: o padrão varia entre navegadores.
- **Um XSS anula a proteção contra CSRF**, pois o script lê o token na própria página.

| | XSS | CSRF |
|---|---|---|
| Explora | A confiança do **usuário** no site | A confiança do **site** no navegador |
| Executa código no site? | Sim | Não |
| Lê respostas? | Sim | Não |

---

## 29.4 Clickjacking

- O atacante carrega seu site em um quadro **invisível** sobre um botão atraente. A vítima clica em "Ganhe um prêmio" e, na verdade, clica em "Confirmar transferência".
- **Defesa:**

```http
Content-Security-Policy: frame-ancestors 'none'
```

`X-Frame-Options: DENY` cobre navegadores antigos.

---

## 29.5 Redirecionamento aberto

```
https://loja.exemplo/entrar?voltar=https://loja-falsa.exemplo
```

- O link começa com o domínio verdadeiro e termina no falso. Ótimo para phishing.
- **Defesa:** aceitar só destinos de uma lista ou caminhos internos. Cuidado com `//mal.exemplo`, que começa com `/` e leva a outro site.

---

## 29.6 Injeção de cabeçalho

- Se um valor com quebra de linha for parar em um cabeçalho, o atacante pode criar **outros cabeçalhos** ou até outra resposta.
- **Defesa:** recusar `\r` e `\n`. Frameworks atuais já fazem isso.

---

## 29.7 Dados deixados no navegador

- `localStorage` é legível por **qualquer script** da origem. Não guarde tokens de sessão nele.
- Páginas com dados pessoais: `Cache-Control: no-store`.
- Não ponha dados sensíveis na URL: ela fica no histórico e nos registros.

---

## 29.8 Cabeçalhos recomendados

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

| Cabeçalho | Impede |
|---|---|
| CSP | Scripts injetados, enquadramento |
| HSTS | Volta ao HTTP |
| `nosniff` | O navegador "adivinhar" que um texto é script |
| `Referrer-Policy` | Vazamento de URLs a outros sites |
| `Permissions-Policy` | Uso indevido de câmera e microfone |

---

## Resumo

- XSS executa código na origem do seu site. Codifique conforme o contexto e use CSP.
- CSRF aproveita cookies enviados automaticamente. Use token e `SameSite`.
- Clickjacking se resolve com `frame-ancestors`.
- Um XSS derruba as demais defesas do lado do navegador.

## Exercícios

1. O site codifica `<` e `>`, mas aceita `<a href="ENTRADA">`. Qual ataque resta?
2. Uma API usa apenas o cabeçalho `Authorization`, sem cookies. Ela sofre CSRF?
3. Por que `HttpOnly` não torna um XSS inofensivo?

<details><summary>Respostas</summary>

1. `javascript:...` como endereço. Restrinja os esquemas aceitos.
2. Em geral, não. O navegador não anexa esse cabeçalho sozinho.
3. O script ainda faz pedidos com a sessão ativa e altera a página, mesmo sem ler o cookie.
</details>

**Fontes:** McDonald, caps. 7, 8 e 16; Stuttard & Pinto, caps. 12 e 13. CSP com nonce e cabeçalhos atuais foram complementados.

---

**Navegação:** ← [28. Injeção](28-injecao.md) · [Índice](00-indice.md) · [30. Vulnerabilidades de software](30-vulnerabilidades-de-software.md) →
