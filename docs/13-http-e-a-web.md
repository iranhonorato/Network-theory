# 13. HTTP e a Web

**O que você vai aprender:** a conversa entre navegador e servidor, como um site se lembra de você e quem pode responder no lugar dele.
**Antes de começar:** TCP e QUIC ([capítulos 10](10-transporte-udp-e-tcp.md) e [11](11-congestionamento-filas-e-quic.md)) e DNS ([capítulo 12](12-dns.md)). Este capítulo é o vocabulário de toda a Parte V.

---

## 13.1 O que há em um endereço

Carla recebe de uma amiga o link de um vaso azul. Antes de clicar, vamos dissecá-lo:

```
https://loja.exemplo:443/produtos/42?cor=azul#avaliacoes
└─┬─┘   └────┬─────┘└┬┘ └────┬─────┘└───┬───┘└────┬────┘
esquema     host   porta  caminho   consulta  fragmento
```

Esse endereço é uma **URL** (*Uniform Resource Locator*). Cada parte tem um leitor. O **esquema** diz ao navegador qual protocolo usar. O **host** vai para o DNS. A **porta** vai para o TCP e quase sempre é omitida, por ser a padrão. O **caminho** e a **consulta** vão para o servidor. O **fragmento** não sai do navegador: serve para rolar a página até as avaliações.

Com o IP em mãos e a conexão aberta, entra em cena o **HTTP** (*Hypertext Transfer Protocol*). A regra é simples: o cliente envia um **pedido**, o servidor devolve uma **resposta**, e o servidor **esquece**. Cada pedido é independente. Isso simplifica muito: se houver dez servidores iguais, qualquer um atende. Mas cria um problema que resolveremos em 13.4: como manter Carla conectada à conta dela?

---

## 13.2 Lendo um pedido e uma resposta

No HTTP/1.1, tudo é texto legível. Carla entra na conta:

```http
POST /login HTTP/1.1
Host: loja.exemplo
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

usuario=carla&senha=segredo
```

A primeira linha traz o **método** (o que fazer), o caminho e a versão. Depois vêm os **cabeçalhos**, um por linha. Uma **linha em branco** os separa do **corpo**. Dois cabeçalhos resolvem problemas que você já conhece. O `Host` existe porque um mesmo IP pode abrigar centenas de sites, e o servidor precisa saber qual foi pedido. O `Content-Length` existe porque o TCP entrega um fluxo sem fronteiras: é ele que diz onde o corpo termina.

```http
HTTP/1.1 302 Found
Location: /conta
Set-Cookie: sessao=8f3a...; HttpOnly; Secure; SameSite=Lax
Content-Length: 0
```

A resposta começa com um **código de status**. O 302 quer dizer "vá para outro lugar", indicado em `Location`, e o navegador obedece sozinho.

> **A frase mais importante da Parte V.** Tudo em um pedido é escrito pelo cliente: método, caminho, cabeçalhos, cookies e corpo. O navegador é educado e segue as regras da página, mas ninguém é obrigado a usar um navegador. **O servidor não pode confiar em nada do que recebe.**

### Métodos: a intenção declarada

| Método | Intenção | Seguro | Idempotente |
|---|---|---|---|
| GET | Ler | Sim | Sim |
| HEAD | Ler só os cabeçalhos | Sim | Sim |
| POST | Criar ou executar | Não | Não |
| PUT | Substituir por inteiro | Não | Sim |
| PATCH | Alterar uma parte | Não | Não |
| DELETE | Remover | Não | Sim |

**Seguro** significa que não altera nada no servidor. **Idempotente** significa que repetir tem o mesmo efeito de fazer uma vez: apagar o pedido 7 duas vezes o deixa igualmente apagado.

Isso não é teoria. A conexão de Carla cai no instante em que ela clica, sem resposta. O navegador pode tentar de novo? Se era um GET, sem medo. Se era um POST de compra, talvez ela compre dois vasos, e por isso o navegador pergunta antes de reenviar um formulário.

Os métodos são promessas, e é o programador quem as cumpre. Se Bob fizer `/excluir?id=5` funcionar por GET, qualquer coisa que siga links passará a apagar produtos: o robô de um buscador, um pré-carregamento do navegador ou uma imagem maldosa em outra página (capítulo 29).

Muitos sistemas organizam suas interfaces assim, com URLs para **coisas** e métodos para **ações**: `GET /pedidos/7`, `DELETE /pedidos/7`. Esse estilo se chama **REST**. Uma interface feita para programas, e não para pessoas, é uma **API** (*Application Programming Interface*).

### Códigos de status

O primeiro dígito diz de quem é a vez de agir:

| Faixa | Significado | Exemplos |
|---|---|---|
| 2xx | Deu certo | 200 OK, 201 Criado |
| 3xx | Vá a outro lugar, ou use o que já tem | 301 Permanente, 302 Temporário, 304 Não modificado |
| 4xx | O pedido tem um problema | 400 Malformado, 404 Não encontrado, 429 Pedidos demais |
| 5xx | O servidor tem um problema | 500 Erro interno, 502 e 503 (falha atrás do proxy; indisponível) |

Dois costumam ser confundidos, e a diferença atravessa a Parte V. **401** é "não sei quem você é": falta **autenticação**. **403** é "sei quem você é, e você não pode": falta **autorização**.

---

## 13.3 Uma página são muitos pedidos

A resposta à página do vaso é um texto em **HTML**, a linguagem que descreve seu conteúdo. O que o navegador faz com ela:

1. Lê o HTML e monta o **DOM** (*Document Object Model*), a árvore de elementos da página.
2. Encontra referências a imagens, estilos e programas, e faz um **novo pedido** para cada um.
3. Aplica o **CSS**, que define a aparência.
4. Executa o **JavaScript**, programas que podem alterar o DOM e fazer mais pedidos.

O quarto item merece uma pausa. O navegador executa, o dia inteiro, código escrito por desconhecidos, ao lado da aba do banco. O que impede uma página de ler a outra é a **política de mesma origem**, tema do capítulo 25.

Do outro lado, um servidor pode ser **estático**, quando devolve arquivos prontos, ou **dinâmico**, quando um programa monta a resposta na hora. A loja é dinâmica, e o pedido de Carla atravessa várias peças:

```
navegador → proxy reverso → aplicação → banco de dados
                                     ↘ cache, outros serviços
```

O **banco de dados** guarda produtos, contas e pedidos. O **proxy reverso** fica na frente e recebe todas as conexões em nome da aplicação. Cada seta é um ponto em que um dado vindo de fora pode ser mal interpretado, e a cada uma corresponde uma família de falhas.

### Escrever em outra língua

Ao cruzar essas fronteiras, certos caracteres mudam de forma para não serem confundidos com comandos:

| Codificação | Exemplo | Uso |
|---|---|---|
| URL | espaço → `%20` | Endereços |
| HTML | `<` → `&lt;` | Mostrar o símbolo sem que ele vire marcação |
| Base64 | `Ana` → `QW5h` | Levar dados binários como texto |

**Codificar não é criptografar.** Não há segredo: qualquer pessoa desfaz Base64 em um segundo.

---

## 13.4 Cookies: a memória do esquecido

O servidor não se lembra de Carla. A saída é fazê-la **lembrar por ele**, como em uma chapelaria: você entrega o casaco, recebe uma ficha numerada e a apresenta na saída.

1. Carla envia usuário e senha. O servidor confere, cria uma **sessão** e sorteia um identificador longo.
2. Responde com `Set-Cookie: sessao=8f3a...`.
3. O navegador guarda e, em **todo** pedido seguinte à loja, acrescenta `Cookie: sessao=8f3a...`.
4. O servidor procura o identificador e descobre que é Carla.

A analogia ajuda até no perigo: a chapelaria entrega o casaco a **quem mostrar a ficha**. Quem copiar o cookie de Carla será Carla, sem precisar da senha. A diferença é que uma ficha roubada faz falta, e um cookie copiado não.

Por isso os atributos do cookie importam:

| Atributo | Efeito |
|---|---|
| `HttpOnly` | O JavaScript da página não consegue lê-lo |
| `Secure` | Só viaja por HTTPS |
| `SameSite` | Limita o envio em pedidos iniciados por outros sites |
| `Domain` e `Path` | Definem para onde é enviado |
| `Max-Age` | Define por quanto tempo é guardado |

O capítulo 26 mostra como proteger sessões, e o 29, o que acontece sem `SameSite`.

---

## 13.5 Responder sem ir até o fim

A foto do vaso não mudou desde ontem. Por que buscá-la de novo? Há três lugares em que uma cópia pode estar.

**No navegador.** O servidor diz por quanto tempo a cópia vale: `Cache-Control: max-age=3600`. Vencida a hora, o navegador não precisa baixar tudo outra vez. Ele pergunta: "tenho a versão `x1`; mudou?", usando a etiqueta que recebeu em `ETag`. Se não mudou, vem um **304**, sem corpo. Economiza a transmissão, mas ainda custa um RTT.

**Em um proxy**, um intermediário. O proxy comum age pelo lado do **cliente**, como o de uma empresa que filtra a navegação dos funcionários. O proxy **reverso** age pelo lado do **servidor**: faz a criptografia, guarda cópias e reparte pedidos entre várias máquinas.

**Em uma CDN** (*Content Delivery Network*), que é uma rede de proxies reversos espalhada pelo mundo. Se Carla está em Lisboa e a loja em São Paulo, a foto sai de um servidor em Lisboa. A propagação, aquele atraso que nenhuma banda reduz, cai de dezenas de milissegundos para poucos.

> **O risco.** Um cache compartilhado entrega a mesma cópia a todos. Se a página "minha conta" de Carla for guardada por engano, o próximo visitante verá os dados dela. Páginas pessoais devem levar `Cache-Control: no-store`.

---

## 13.6 Quatro versões, uma linguagem

O significado (métodos, códigos, cabeçalhos) quase não mudou em trinta anos. O que mudou foi o transporte. Cada versão atacou o maior incômodo da anterior. Acompanhe com um exemplo: uma página com 10 imagens pequenas e RTT de 50 ms, sem contar criptografia nem tempo de transmissão.

**HTTP/1.0** abre uma conexão TCP por objeto. São 2 RTTs (conectar e pedir) para cada um dos 11 objetos, em série: 22 × 50 ms = **1,1 s**.

**HTTP/1.1** mantém a conexão aberta. Um RTT para conectar e um por objeto: 12 × 50 ms = **0,6 s**. Os navegadores ainda abriam cerca de seis conexões em paralelo para contornar a fila.

**HTTP/2** troca o texto por um formato binário e intercala vários pedidos na **mesma** conexão. Conectar, pedir a página e pedir as dez imagens de uma vez: 3 × 50 ms = **0,15 s**. Mas todos dividem um só TCP, e um segmento perdido segura tudo.

**HTTP/3** usa o **QUIC**, com fluxos independentes e criptografia já na abertura. A perda de uma imagem não atrasa as outras.

A diferença entre 1,1 e 0,15 segundo não veio de mais banda. Veio de menos idas e voltas.

---

## 13.7 Observando por conta própria

```bash
curl -v https://example.com/          # mostra o pedido (>) e a resposta (<)
curl -I https://example.com/          # só os cabeçalhos
curl -X POST -d "a=1" https://httpbin.org/post    # devolve o que você enviou
```

No navegador, pressione **F12**, abra a aba **Rede** e recarregue uma página. Você verá cada pedido, o código, o tamanho e o tempo. Procure um 304. Procure um `Set-Cookie`. O `curl` também prova a frase da seção 13.2: com ele, você escreve o pedido que quiser. O `httpbin.org` é um serviço público de testes; não envie dados reais.

---

## Resumo

- HTTP é pedido e resposta, sem memória. Cookies criam a sessão, e quem tem o cookie é o usuário.
- O método declara a intenção. GET não deve alterar nada; operações idempotentes podem ser repetidas.
- Caches e CDNs evitam viagens, mas não devem guardar páginas pessoais.
- HTTP/2 e HTTP/3 mudam o transporte, não o significado.
- Todo o conteúdo do pedido está sob controle do cliente.

## Exercícios

1. Davi, cliente logado, tenta abrir `/admin`. Qual código devolver? E se ele não estivesse logado?
2. A resposta a um POST de compra se perdeu, e o aplicativo da loja a reenvia automaticamente. O que pode acontecer? Sugira uma solução.
3. Refaça as contas de 13.6 para 30 imagens e RTT de 100 ms, em HTTP/1.1 com uma conexão e em HTTP/2.
4. O cookie `c2VuaGE=` parece embaralhado. Ele está protegido?

<details><summary>Respostas</summary>

1. 403, pois já se sabe quem ele é. Alguns sites preferem 404, para não revelar que a página existe. Sem login, 401 ou um redirecionamento para a tela de entrada.
2. Duas compras, pois POST não é idempotente. O aplicativo pode enviar um identificador único por compra; o servidor, ao vê-lo repetido, devolve o resultado da primeira.
3. HTTP/1.1: 1 + 31 = 32 RTTs = 3,2 s. HTTP/2: 3 RTTs = 0,3 s.
4. Não. É Base64 de "senha".
</details>

## A seguir

Temos todas as peças. O próximo capítulo não traz nenhum conceito novo: monta o quebra-cabeça e acompanha, do início ao fim, aquele segundo em que a foto do vaso apareceu.

**Fontes:** Kurose & Ross, §2.1–2.2 e §2.6; Tanenbaum, §7.3 e §7.5; McDonald, caps. 2–4; Stuttard & Pinto, cap. 3. HTTP/3 foi complementado (RFC 9114).

---

**Navegação:** ← [12. DNS](12-dns.md) · [Índice](00-indice.md) · [14. A vida de uma requisição](14-a-vida-de-uma-requisicao.md) →
