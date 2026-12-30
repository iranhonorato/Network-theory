# 29. Ataques no navegador e na interação com o usuário

**O que você vai aprender:** como falhas do **site** atingem quem o visita: scripts injetados, pedidos forjados e cliques roubados.
**Antes de começar:** a política de mesma origem ([capítulo 25](25-seguranca-web-fundamentos.md)), cookies de sessão ([capítulo 26](26-autenticacao-e-sessoes.md)) e a ideia de injeção ([capítulo 28](28-injecao.md)).

---

## 29.1 Um comentário que age sozinho

Alguém avalia um vaso: "Ótimo produto!", seguido de um trecho que ninguém vê na página:

```html
Ótimo produto! <script>/* código do atacante */</script>
```

A loja guarda o comentário e o exibe como veio. A partir daí, o navegador de cada visitante lê a página, encontra uma marca de script e o executa. Ele não tem motivo para duvidar: o código veio de `loja.exemplo`.

É o **XSS** (*Cross-Site Scripting*): fazer o site entregar um script alheio. É uma injeção cujo intérprete é o **navegador da vítima**. A gravidade vem da política de mesma origem. Ela impede que um site leia o outro, mas aqui o script roda **na origem da loja**, do lado de dentro. Ele pode ler a página, fazer pedidos em nome de Carla, registrar o que ela digita ou desenhar uma tela de login falsa no endereço verdadeiro. Se quem abrir a página for Ana, logada como administradora, ele administra a loja.

O código chega à página por três caminhos:

| Tipo | Onde está o código | Quem é atingido |
|---|---|---|
| **Armazenado** | No banco de dados | Todos que abrem a página |
| **Refletido** | No próprio pedido, devolvido na resposta | Quem clica no link preparado |
| **Baseado em DOM** | Tratado só pelo JavaScript da página | Quem clica no link |

No refletido, a busca `/busca?q=<script>...` responde "Resultados para ..." repetindo o texto. No último, o erro está no código do navegador, e o ataque pode nem chegar ao servidor, porque o fragmento da URL não é enviado:

```javascript
// ERRADO: o fragmento da URL vira HTML
saida.innerHTML = decodeURIComponent(location.hash.slice(1));

// CERTO: tratado como texto
saida.textContent = decodeURIComponent(location.hash.slice(1));
```

---

## 29.2 Impedir o XSS

A causa é a mesma do capítulo 28, e a correção também: separar dado de comando. Em HTML, isso se faz **codificando na saída**. O `<` do comentário vira `&lt;`, que o navegador **mostra** como `<` sem interpretar. O comentário aparece inteiro, script incluído, como texto inofensivo.

O detalhe que derruba muita gente é o **contexto**. O mesmo dado exige tratamentos diferentes conforme o lugar:

| Contexto | Exemplo | Tratamento |
|---|---|---|
| Texto | `<p>AQUI</p>` | Codificar `<`, `>` e `&` |
| Atributo | `value="AQUI"` | Sempre entre aspas; codificar também `"` |
| Endereço | `href="AQUI"` | Aceitar só `http:` e `https:` |
| Dentro de JavaScript | `var x = "AQUI"` | Evite; passe o dado por um atributo `data-` |

Um exemplo do perigo: em um link, `javascript:...` não contém nenhum `<`. A codificação de texto o deixa passar, e o clique executa código. E bloquear `<script>` é inútil, pois `<img src=x onerror=...>` também executa.

Na prática, use um **framework que codifica por padrão**, como React, Vue, Angular ou Django. Você passa a precisar vigiar só as saídas de emergência, que têm nomes propositalmente feios: `dangerouslySetInnerHTML`, `v-html`, `|safe`. Se a loja precisar mesmo aceitar HTML, para descrições formatadas, use uma biblioteca de limpeza consolidada, como **DOMPurify**. Não escreva a sua.

### A segunda barreira: CSP

Suponha que um campo escape à revisão. A **CSP** (*Content Security Policy*) é um cabeçalho que diz ao navegador de onde aceitar scripts:

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-R4nd0m'; object-src 'none'; base-uri 'none'
```

O servidor sorteia um *nonce* novo a cada resposta e o coloca nos **seus** scripts. O script do comentário foi escrito dias antes e não tem como conhecê-lo. O navegador o ignora. Se o valor fosse fixo, bastaria copiá-lo.

A CSP não substitui a codificação, pois o atacante ainda poderia injetar um formulário falso, por exemplo. Ativá-la em um site antigo quebra coisas; comece com `Content-Security-Policy-Report-Only`, que apenas relata.

E o `HttpOnly`? Impede o script de **ler** o cookie, o que é útil. Mas ele não precisa lê-lo: faz pedidos dali mesmo, e o navegador anexa o cookie.

---

## 29.3 CSRF: a carta assinada sem ler

Agora a loja não tem nenhum XSS. Carla está logada nela e, em outra aba, visita um site malicioso. Nele há isto:

```html
<form action="https://loja.exemplo/email" method="post" id="f">
  <input name="novo" value="atacante@mal.exemplo">
</form>
<script>document.getElementById("f").submit()</script>
```

Siga a sequência:

1. A página envia sozinha o formulário **para a loja**.
2. O navegador vê um pedido a `loja.exemplo` e, por hábito, anexa os cookies dela.
3. A loja recebe um pedido autenticado de Carla: trocar o e-mail da conta. Obedece.
4. O atacante pede "esqueci a senha" e recebe o link no e-mail dele.

É o **CSRF** (*Cross-Site Request Forgery*). Lembre a frase do capítulo 25: **enviar é possível, ler não**. O site malicioso não viu a resposta e não precisou. A ação já tinha ocorrido. É como alguém pôr uma folha na pilha de papéis que você assina sem ler.

O problema é que o cookie prova **de que navegador** o pedido veio, não que a pessoa o quis. As defesas acrescentam essa informação:

**Token anti-CSRF.** O formulário verdadeiro inclui um valor imprevisível, ligado à sessão, que o servidor confere. O outro site pode enviar o formulário, mas não consegue **ler** a página da loja para descobrir o valor. A política de mesma origem passa a trabalhar a nosso favor.

**`SameSite`** no cookie diz ao navegador quando não anexá-lo:

| Valor | Em pedidos vindos de outro site |
|---|---|
| `Strict` | Nunca vai |
| `Lax` | Vai só quando a pessoa navega por GET, como ao clicar em um link |
| `None` | Vai sempre; exige `Secure` |

O `Lax` é um bom equilíbrio: quem chega à loja por um link continua logado, e o formulário acima falha. Mas ele supõe que **GET não altera nada** (capítulo 13). Se existir `/excluir?id=5` por GET, a proteção não o cobre. Declare o valor sempre, pois o padrão varia entre navegadores.

Reforçam o conjunto a conferência do cabeçalho `Origin`, que o navegador preenche, e a nova autenticação para trocar e-mail ou senha.

### Não confunda os dois

| | XSS | CSRF |
|---|---|---|
| Explora | A confiança do **usuário** no site | A confiança do **site** no navegador |
| Executa código na origem da loja? | Sim | Não |
| Lê respostas? | Sim | Não |

Há uma hierarquia: um XSS **anula** a proteção contra CSRF, porque o script, rodando na origem da loja, lê o token direto da página.

---

## 29.4 Cliques e links emprestados

**Clickjacking.** O atacante carrega a loja em um quadro **invisível**, posicionado sobre a própria página, que diz "clique para ganhar um prêmio". Carla vê o prêmio e clica, na verdade, em "Confirmar compra". O pedido é legítimo em tudo: página verdadeira, clique verdadeiro, token verdadeiro. A defesa é proibir que a loja seja exibida dentro de outra página:

```http
Content-Security-Policy: frame-ancestors 'none'
```

`X-Frame-Options: DENY` faz o mesmo em navegadores antigos.

**Redirecionamento aberto.** Depois do login, a loja devolve a pessoa à página em que estava:

```
https://loja.exemplo/entrar?voltar=https://loja-falsa.exemplo
```

O link começa com o domínio verdadeiro, e Carla, cuidadosa, o confere. Faz login na loja real e é enviada à falsa, que diz "senha incorreta, tente de novo". Aceite só caminhos internos ou destinos de uma lista. Atenção a `//mal.exemplo`: começa com `/`, parece interno e leva a outro site.

**Injeção de cabeçalho.** Se um valor com quebra de linha for parar em um cabeçalho, o que vem depois vira **outro** cabeçalho, ou outra resposta. Recuse `\r` e `\n`; os frameworks atuais já o fazem.

---

## 29.5 O que fica no navegador

O computador da biblioteca que Carla usou guarda mais do que ela imagina. Páginas pessoais podem ficar no cache; use `Cache-Control: no-store`. URLs ficam no histórico, então não leve dados sensíveis nelas. E o `localStorage`, espaço em que páginas guardam dados, é legível por **qualquer** script da origem, incluindo um injetado: não guarde ali o token de sessão, que pertence a um cookie `HttpOnly`.

---

## 29.6 Os cabeçalhos, reunidos

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

| Cabeçalho | O que evita |
|---|---|
| CSP | Scripts injetados e enquadramento |
| HSTS | A volta ao HTTP (capítulo 21) |
| `nosniff` | O navegador "adivinhar" que um texto enviado é um script |
| `Referrer-Policy` | Que outros sites recebam a URL completa de onde a pessoa veio |
| `Permissions-Policy` | Uso indevido de câmera, microfone e localização |

São baratos e valem para o site todo. Nenhum corrige a falha; todos reduzem o que se pode fazer com ela.

---

## Resumo

- XSS executa código alheio na origem do site. Codifique conforme o contexto; a CSP é a segunda barreira.
- CSRF aproveita cookies enviados automaticamente. Use token e `SameSite`, e não altere dados por GET.
- Clickjacking se evita com `frame-ancestors`; redirecionamento aberto, com lista de destinos.
- Um XSS derruba as demais defesas do lado do navegador.

## Exercícios

1. A loja codifica `<` e `>`, mas permite que o cliente ponha um link no perfil: `<a href="ENTRADA">`. Que ataque resta e como corrigir?
2. Uma API é usada só com o cabeçalho `Authorization`, sem cookies. Ela sofre CSRF? Por quê?
3. Explique por que o site malicioso não consegue simplesmente buscar a página da loja, ler o token anti-CSRF e usá-lo.
4. Bob ativou uma CSP com `script-src 'nonce-abc123'`, o mesmo valor em todas as páginas. O que há de errado?

<details><summary>Respostas</summary>

1. `javascript:...` como endereço, ou uma aspa que feche o atributo. Aceite só `http:` e `https:` e codifique as aspas.
2. Em geral, não. O navegador não anexa esse cabeçalho sozinho, e outro site não conhece o valor.
3. Pode até enviar o pedido, mas a política de mesma origem o impede de ler a resposta, onde está o token.
4. Quem injeta um script pode ler o valor em qualquer página e incluí-lo. O nonce precisa ser aleatório e novo a cada resposta.
</details>

## A seguir

Corrigimos o código de Bob. Mas ele roda sobre um servidor Web, bibliotecas e um sistema operacional escritos por milhares de pessoas, muitos em uma linguagem que não confere os limites da memória.

**Fontes:** McDonald, caps. 7, 8 e 16; Stuttard & Pinto, caps. 12 e 13. CSP com nonce, `SameSite` e os cabeçalhos atuais foram complementados.

---

**Navegação:** ← [28. Injeção](28-injecao.md) · [Índice](00-indice.md) · [30. Vulnerabilidades de software](30-vulnerabilidades-de-software.md) →
