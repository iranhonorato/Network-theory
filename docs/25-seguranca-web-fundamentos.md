# 25. Segurança Web: fundamentos

**Neste capítulo:** por que aplicações Web são difíceis de proteger e como pensar sobre elas.
**Pré-requisito:** [capítulo 24](24-defesa-operacional.md). A rede está protegida e vigiada, mas o firewall libera a porta 443. A partir daqui, **a própria aplicação** é a fronteira. Tenha à mão o [capítulo 13](13-http-e-a-web.md).

---

## 25.1 O problema central

> **O usuário pode enviar qualquer coisa.**

O navegador está no computador do usuário, fora do seu controle. Quem ataca pode:

- alterar **qualquer** parte do pedido: campos ocultos, cookies, cabeçalhos;
- enviar pedidos em **qualquer ordem**, repetidos ou incompletos;
- nem usar um navegador.

### Exemplo: o preço escondido

```html
<form action="/comprar" method="post">
  <input type="hidden" name="produto" value="42">
  <input type="hidden" name="preco" value="899.00">
</form>
```

O campo está oculto na tela, não no pedido:

```bash
curl -d "produto=42&preco=1.00" https://loja.exemplo/comprar
```

**Correção:** o navegador envia só o identificador do produto. O **servidor** busca o preço.

### Validação no navegador

- Serve para **conforto** do usuário: erro imediato, sem espera.
- **Não** serve para segurança. Repita sempre no servidor.

### "Meu site é seguro, usa HTTPS"

- O TLS impede que **terceiros** leiam ou alterem o tráfego. O atacante, aqui, é uma das **pontas** da conversa.

---

## 25.2 Defesas centrais

1. **Controlar o acesso**: autenticação, sessão, autorização (capítulos 26 e 27).
2. **Tratar a entrada**: capítulos 28 e 29.
3. **Reagir ao ataque**: erros discretos, registros, alertas.
4. **Administrar a aplicação** com segurança (capítulos 31 a 33).

As três partes do controle de acesso são **uma corrente**. Uma falha em qualquer elo derruba o conjunto.

### Autenticação não é autorização

| | Autenticação | Autorização |
|---|---|---|
| Pergunta | **Quem** é você? | **O que** você pode fazer? |
| Quando | No login, e de novo em ações sensíveis | Em **cada** pedido |
| Exemplo de falha | Entrar na conta da Ana | Entrar como Bob e ler o pedido da Ana |
| Resposta HTTP típica | 401 | 403, ou 404 para não revelar que existe |
| Capítulo | 26 | 27 |

### Como estudar esta parte

Os próximos capítulos seguem uma ordem: identidade → permissão → entrada de dados → navegador → software por baixo → engenharia e operação. Em cada falha, estude sempre o par **vulnerabilidade e mitigação**:

1. Qual suposição está errada?
2. O que o atacante ganha?
3. Qual correção elimina a **causa**?
4. Qual segunda barreira limita o dano?
5. Que teste ou registro mostraria o problema?

---

## 25.3 Tratando a entrada

| Abordagem | Exemplo | Avaliação |
|---|---|---|
| Lista de **proibidos** | Bloquear `<script>` | Fraca: sempre há uma variação |
| Lista de **permitidos** | Aceitar só `[0-9]{8}` no CEP | Forte, quando possível |
| **Limpeza** | Remover ou codificar o perigoso | Útil; fácil de errar |
| **Tratamento seguro** | Consulta parametrizada | A melhor: o problema deixa de existir |

### Validação em cada fronteira

Não existe um filtro único na entrada que resolva tudo. O mesmo texto tem riscos diferentes em cada destino:

```
"O'Brien <b>" → banco:  a aspa é perigosa   → parâmetros
              → página: o < é perigoso      → codificação HTML
              → shell:  ; e $ são perigosos → não usar shell
```

Regra: **valide na entrada; codifique na saída, conforme o destino.**

### Ordem importa

- Remover `<script>` uma vez de `<scr<script>ipt>` **produz** `<script>`.
- Decodificar **depois** de validar deixa passar o que estava codificado (`%2e%2e%2f` é `../`).
- **Canonicalize** (reduza à forma final) primeiro; valide depois.

---

## 25.4 A política de mesma origem

O navegador roda código de muitos sites ao mesmo tempo. O que impede uma página qualquer de ler seu e-mail aberto em outra aba?

- **Origem** = esquema + host + porta.

| Comparada com `https://loja.exemplo/a` | Mesma origem? |
|---|---|
| `https://loja.exemplo/b` | Sim |
| `http://loja.exemplo/a` | Não: esquema |
| `https://api.loja.exemplo/a` | Não: host |
| `https://loja.exemplo:8443/a` | Não: porta |

### O que a política faz

- Um script de uma origem **não lê** respostas nem páginas de outra.
- Mas **pode enviar** alguns pedidos e **incluir** imagens, estilos e scripts de outras.

Essa diferença, **enviar é possível, ler não**, explica o CSRF (capítulo 29).

### CORS: abrir uma exceção

```http
Access-Control-Allow-Origin: https://app.loja.exemplo
Access-Control-Allow-Credentials: true
```

- É uma **permissão** dada pelo servidor, não uma proteção extra.
- **Erro comum:** devolver qualquer origem recebida junto com `Allow-Credentials: true`. Isso libera a leitura dos dados do usuário para qualquer site.
- O CORS só vale em navegadores. Não impede `curl`.

---

## 25.5 Conhecendo a superfície de ataque

Quem defende precisa conhecer a própria aplicação tão bem quanto quem ataca.

### Mapear

1. **Navegar** por tudo com um proxy ligado (capítulo 15), em cada perfil de usuário.
2. Procurar o que **não tem link**: páginas antigas, `/admin`, cópias `.bak`, documentação de API.
3. Consultar fontes públicas: buscadores, `robots.txt`, registros de certificados.
4. Listar os **pontos de entrada**: URL, parâmetros, cookies, cabeçalhos, arquivos, webhooks.

> `robots.txt` **não protege** nada. Ele informa a todos quais caminhos você preferia esconder.

### Relacionar função e risco

| Funcionalidade | Pense em |
|---|---|
| Login | Força bruta, enumeração |
| Busca | Injeção, XSS |
| Envio de arquivo | Execução de código, travessia de diretório |
| Número na URL | Acesso ao dado de outro usuário |
| Processo em etapas | Pular etapas |
| Buscar uma URL informada | SSRF |

---

## 25.6 Ferramentas

- **Proxy de interceptação**: Burp Suite, OWASP ZAP, mitmproxy.
- **Repetidor**: reenviar um pedido alterando um detalhe.
- **Automação** (*fuzzing*): testar muitas entradas.
- **Ferramentas do navegador** (F12).

Scanners acham falhas com sinais claros. São fracos em **lógica** e **autorização**, porque não sabem o que a aplicação *deveria* fazer.

---

## 25.7 OWASP Top 10

Lista de referência dos riscos mais críticos em aplicações Web, revista de tempos em tempos. Os temas centrais e onde aparecem aqui:

| Tema | Capítulo |
|---|---|
| Controle de acesso falho | 27 |
| Falhas criptográficas | 19, 21 |
| Injeção (inclui XSS) | 28, 29 |
| Projeto inseguro | 18, 27, 35 |
| Configuração incorreta | 32 |
| Componentes e cadeia de fornecimento | 31 |
| Falhas de autenticação | 26 |
| Registro e alerta insuficientes | 24, 32 |

Use a lista como ponto de partida, não como garantia de segurança.

---

## Resumo

- Toda entrada pode ser maliciosa. Controles no cliente são contornáveis.
- Valide na entrada, codifique na saída, prefira interfaces seguras.
- A política de mesma origem impede ler, mas não impede enviar.
- Conhecer a superfície de ataque é o primeiro passo da defesa.

## Exercícios

1. Um campo `maxlength="10"` protege o servidor?
2. Por que o CORS não impede um script em Python de chamar sua API?
3. Um filtro remove `../` uma vez. Como burlá-lo?

<details><summary>Respostas</summary>

1. Não. O limite existe só no navegador.
2. Porque quem aplica o CORS é o navegador, para proteger o usuário dele.
3. Com `....//`: removendo o `../` do meio, sobra `../`.
</details>

**Fontes:** Stuttard & Pinto, caps. 1, 2, 4, 5 e 20; McDonald, caps. 3–4. CORS e OWASP foram complementados.

---

**Navegação:** ← [24. Defesa operacional](24-defesa-operacional.md) · [Índice](00-indice.md) · [26. Autenticação e sessões](26-autenticacao-e-sessoes.md) →
