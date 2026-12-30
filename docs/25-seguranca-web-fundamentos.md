# 25. Segurança Web: fundamentos

**O que você vai aprender:** por que uma aplicação Web é difícil de proteger, como tratar o que vem de fora e que regra impede um site de ler o outro.
**Antes de começar:** HTTP, cookies e o papel do cliente ([capítulo 13](13-http-e-a-web.md)); fronteiras de confiança ([capítulo 18](18-fundamentos-de-seguranca.md)).

---

## 25.1 Um vaso por um real

Bob confere as vendas e encontra um vaso de R$ 899 vendido por R$ 1. O sistema não foi invadido. O pedido entrou pela porta da frente, por HTTPS, com um cliente logado. O que houve está nesta página, escrita por ele:

```html
<form action="/comprar" method="post">
  <input type="hidden" name="produto" value="42">
  <input type="hidden" name="preco" value="899.00">
</form>
```

O campo `preco` não aparece na tela, mas está no pedido. E o pedido é escrito pelo cliente:

```bash
curl -d "produto=42&preco=1.00" https://loja.exemplo/comprar
```

Este é o problema central da segurança Web:

> **O usuário pode enviar qualquer coisa.**

O navegador roda no computador dele, fora do controle da loja. Quem quiser pode alterar campos ocultos, cookies e cabeçalhos, enviar pedidos fora de ordem, repetidos ou pela metade, ou dispensar o navegador. A correção não é esconder melhor o preço, e sim **não perguntar**: o navegador envia o número do produto, e o **servidor** busca o preço no banco.

Duas objeções aparecem sempre. "Mas eu valido no navegador." Isso é ótimo para o conforto: Carla descobre na hora que esqueceu um número do CEP. Para a segurança, vale zero, e tudo deve ser verificado de novo no servidor. "Mas o site usa HTTPS." O TLS impede que **terceiros** leiam ou alterem a conversa. Aqui, o atacante é uma das **pontas**.

---

## 25.2 As linhas de defesa

Uma aplicação se protege em quatro frentes, que organizam o restante da Parte V:

1. **Controlar o acesso**: quem é, e o que pode (capítulos 26 e 27).
2. **Tratar a entrada**: o que fazer com dados hostis (capítulos 28 a 30).
3. **Construir e operar** com segurança (capítulos 31 a 33).
4. **Perceber e reagir** (capítulos 24, 32 e 33).

Na primeira, dois termos parecidos designam trabalhos distintos, e confundi-los gera algumas das piores falhas:

| | Autenticação | Autorização |
|---|---|---|
| Pergunta | **Quem** é você? | **O que** você pode fazer? |
| Quando | No login, e de novo em ações sensíveis | Em **cada** pedido |
| Exemplo de falha | Alguém entra na conta da Carla | Davi entra na própria conta e lê o pedido da Carla |
| Código HTTP típico | 401 | 403, ou 404 para não revelar que existe |

No segundo exemplo, o login funcionou perfeitamente. O sistema sabia que era Davi. Só esqueceu de perguntar se aquele pedido era dele.

Em cada falha dos próximos capítulos, faça sempre as mesmas perguntas: qual **suposição** está errada? O que o atacante ganha? Que correção elimina a **causa**? Que segunda barreira limita o dano? O que mostraria o problema em um teste ou em um log?

---

## 25.3 O que fazer com a entrada

Um cliente se chama O'Brien e escreve em um comentário: `peças <3`. São dados legítimos, com caracteres "perigosos". Como tratá-los? Da pior para a melhor abordagem:

- **Lista de proibidos.** Recusar o que parece ataque, como `<script>`. É uma corrida perdida: sempre há uma variação não prevista, e O'Brien fica sem conta.
- **Limpeza.** Remover o que é perigoso. Útil em casos específicos e fácil de errar.
- **Lista de permitidos.** Aceitar só o que se espera: um CEP são oito dígitos, e nada mais. Forte, quando existe um formato definido.
- **Tratamento seguro no destino.** Usar o dado de um jeito que **impeça** que ele vire comando. O problema deixa de existir, e O'Brien continua com seu nome.

A última merece explicação. Não há um filtro único que resolva tudo na entrada, porque o perigo depende de **para onde** o dado vai:

```
"O'Brien <3" → banco de dados: a aspa é perigosa    → consulta parametrizada
             → página HTML:    o < é perigoso       → codificação HTML
             → shell:          ; e $ são perigosos  → não usar o shell
```

Daí a regra que resume a Parte V: **valide na entrada, segundo o que faz sentido para o negócio; codifique na saída, segundo o destino.**

### A ordem das operações

Um filtro remove `<script>` do texto, uma vez. Alguém envia `<scr<script>ipt>`. O filtro retira o do meio, e as pontas se juntam: sobra `<script>`. O próprio filtro montou o ataque.

Outro valida que o caminho não contém `../` e **depois** decodifica a URL. Chega `%2e%2e%2f`. A validação não vê nada de errado, e a decodificação produz `../`. A regra é **canonicalizar** primeiro, isto é, reduzir o dado à sua forma final, e só depois validar.

---

## 25.4 A política de mesma origem

Carla tem o e-mail aberto em uma aba e, em outra, um site duvidoso. Ambos executam JavaScript no mesmo navegador, e o navegador guarda os cookies dos dois. O que impede o segundo de ler as mensagens do primeiro?

A **política de mesma origem** (*same-origin policy*). **Origem** é a combinação de esquema, host e porta, e um script só lê o que vem da sua:

| Comparada com `https://loja.exemplo/a` | Mesma origem? |
|---|---|
| `https://loja.exemplo/b` | Sim |
| `http://loja.exemplo/a` | Não: outro esquema |
| `https://api.loja.exemplo/a` | Não: outro host |
| `https://loja.exemplo:8443/a` | Não: outra porta |

Há, porém, uma assimetria que vem dos primórdios da Web, em que páginas sempre puderam apontar umas para as outras. Um script de uma origem **não lê** as respostas de outra. Mas a página dele **pode enviar** certos pedidos a ela, como um formulário ou uma imagem, e o navegador talvez anexe os cookies. **Enviar é possível; ler, não.** Guarde essa frase, porque nela se apoia o CSRF do capítulo 29.

### CORS: abrir uma exceção

A loja tem um aplicativo em `app.loja.exemplo` que precisa ler dados da API em outro host. Pela regra, não poderia. O **CORS** (*Cross-Origin Resource Sharing*) permite que o **servidor** autorize:

```http
Access-Control-Allow-Origin: https://app.loja.exemplo
Access-Control-Allow-Credentials: true
```

O CORS **afrouxa** uma proteção; não acrescenta nenhuma. O erro clássico é copiar no cabeçalho qualquer origem que chegue, para "parar de dar erro", junto com a permissão de credenciais. Todo site que Carla visitar passa a poder ler a conta dela. E quem aplica a regra é o navegador, para proteger o usuário **dele**: um programa em Python ignora tudo isso.

---

## 25.5 Conhecer a própria casa

Bob julga conhecer a aplicação, afinal ele a escreveu. Então faz o exercício de olhar para ela como um estranho. Navega por tudo com um proxy ligado (capítulo 15), primeiro como visitante, depois como cliente, depois como administrador. Procura o que **não tem link**: páginas antigas, cópias `.bak`, a documentação da API. Consulta fontes públicas, como buscadores e os registros de transparência de certificados, que listam seus subdomínios. Encontra três coisas que tinha esquecido.

Uma delas estava no `robots.txt`, arquivo em que os sites pedem aos buscadores que não indexem certos caminhos. Bob pusera ali `/painel-antigo`. O arquivo é público: em vez de esconder, **anunciava**.

O resultado é a lista de **pontos de entrada**: endereços, parâmetros, cookies, cabeçalhos, arquivos enviados. E cada função sugere onde procurar:

| Função | Pense em |
|---|---|
| Login | Adivinhação, descoberta de contas |
| Busca | Injeção, XSS |
| Envio de arquivo | Execução de código, escape da pasta |
| Número na URL | Acesso ao dado de outra pessoa |
| Processo em etapas | Pular ou repetir etapas |
| Buscar uma URL informada | O servidor usado como intermediário (SSRF) |

### Ferramentas e seus limites

Um **proxy de interceptação** (Burp Suite, OWASP ZAP, mitmproxy) permite ver, alterar e repetir pedidos. A automação envia muitas entradas e compara as respostas. Verificadores automáticos (*scanners*) acham o que tem sinal claro, como uma mensagem de erro do banco. São fracos em **lógica** e **autorização**, pela razão mais simples: não sabem o que a aplicação *deveria* fazer. Para eles, Davi ver o pedido da Carla é só uma página que abriu.

---

## 25.6 Um mapa conhecido

A fundação **OWASP** publica de tempos em tempos o **Top 10**, lista dos riscos mais críticos em aplicações Web. Os temas da edição de 2025 e onde aparecem neste livro:

| Tema | Capítulo |
|---|---|
| Controle de acesso falho (inclui SSRF) | 27 e 28 |
| Configuração incorreta | 32 |
| Cadeia de fornecimento de software | 31 |
| Falhas criptográficas | 19 e 21 |
| Injeção (inclui XSS) | 28 e 29 |
| Projeto inseguro | 18, 27 e 35 |
| Falhas de autenticação | 26 |
| Falhas de integridade de software e dados | 28 e 31 |
| Registro e alerta | 24 e 32 |
| Tratamento incorreto de condições excepcionais | 26 e 35 |

É um bom ponto de partida e um péssimo ponto de chegada. "Verificamos o Top 10" não significa que a loja esteja segura; o vaso de R$ 1 poderia escapar de uma verificação apressada.

---

## Resumo

- Tudo o que vem do cliente pode ser maliciosamente escrito, inclusive o que está oculto.
- Valide na entrada pelo negócio; codifique na saída pelo destino; canonicalize antes de validar.
- Autenticação diz quem é; autorização, o que pode, e vale para cada pedido.
- A política de mesma origem impede ler, mas não impede enviar. O CORS abre exceções.
- Mapeie a própria aplicação antes que outros o façam.

## Exercícios

1. Um campo tem `maxlength="10"`. Isso protege o servidor de um texto de 1 MB? O que fazer?
2. Um filtro remove `../` uma única vez. Que entrada o contorna?
3. Uma colega sugere ativar o CORS "para impedir que scripts externos chamem nossa API". O que há de errado?
4. O formulário de compra envia `produto`, `quantidade`, `cupom` e `total`. Quais campos o servidor deve aceitar, o que deve verificar em cada um e o que deve calcular?

<details><summary>Respostas</summary>

1. Não. O limite existe só no navegador. O servidor deve limitar o tamanho do corpo e do campo.
2. `....//`: retirado o `../` do meio, sobra `../`.
3. O CORS concede permissões de leitura, não bloqueia. E só navegadores o aplicam; qualquer programa chama a API. Para isso servem autenticação, autorização e limites de taxa.
4. `produto`: existe e está à venda. `quantidade`: inteiro positivo, com máximo, e há estoque. `cupom`: existe, está válido e serve a este cliente. O `total` não deve ser aceito; o servidor o calcula com os preços do banco.
</details>

## A seguir

A loja precisa distinguir Carla de alguém que diz ser Carla. Parece simples: pede-se uma senha. O capítulo 26 mostra quantas coisas podem dar errado nessa frase.

**Fontes:** Stuttard & Pinto, caps. 1, 2, 4, 5 e 20; McDonald, caps. 3–4. CORS e o OWASP Top 10:2025 foram complementados.

---

**Navegação:** ← [24. Defesa operacional](24-defesa-operacional.md) · [Índice](00-indice.md) · [26. Autenticação e sessões](26-autenticacao-e-sessoes.md) →
