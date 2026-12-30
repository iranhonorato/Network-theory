# 27. Autorização e falhas de lógica

**O que você vai aprender:** a decidir o que cada pessoa pode fazer, em cada pedido, e a encontrar erros que nenhuma ferramenta automática entende.
**Antes de começar:** sessão ([capítulo 26](26-autenticacao-e-sessoes.md)) e a ideia de que o cliente controla o pedido ([capítulo 25](25-seguranca-web-fundamentos.md)).

---

## 27.1 O pedido ao lado

Davi compra uma tigela e é levado a `/pedidos/1002`. Por curiosidade, troca o final para `1001`. A loja lhe mostra o pedido da Carla, com nome, endereço e telefone.

Não houve ataque sofisticado: Davi está logado como Davi. O código era este:

```python
# ERRADO: só verifica se está logado
pedido = db.buscar("SELECT * FROM pedidos WHERE id = ?", [id])
```

A loja perguntou "você está logado?" e esqueceu de perguntar "**este** pedido é seu?". A falha se chama **IDOR** (*Insecure Direct Object Reference*, referência direta insegura a objeto) e está entre as mais comuns e mais danosas da Web, porque um laço simples percorre todos os números. A correção põe o dono na própria consulta:

```python
# CERTO: a consulta inclui o dono
pedido = db.buscar(
    "SELECT * FROM pedidos WHERE id = ? AND usuario_id = ?",
    [id, usuario_logado.id])
if pedido is None:
    return resposta(404)
```

O `usuario_logado` vem da **sessão**, no servidor, nunca do pedido. E a resposta é 404, a mesma de um número inexistente, para não confirmar que o pedido existe.

"E se eu usar identificadores aleatórios?" Um UUID como `8f14e45f-...` torna inviável adivinhar o próximo. É uma boa segunda barreira, mas não substitui a verificação: identificadores vazam em links compartilhados, logs e telas de outras pessoas.

### Três direções

O que Davi fez foi uma violação **horizontal**: acessou algo de alguém do mesmo nível. Na **vertical**, um cliente faz algo de administrador. Há uma terceira, menos lembrada, a de **contexto**: a ação é permitida àquela pessoa, mas não **naquele momento**, como mudar o endereço de um pedido já despachado.

---

## 27.2 As muitas formas de esquecer

Procurando o mesmo erro no resto da loja, Bob encontra variações. Todas têm em comum supor que o usuário seguirá o caminho previsto.

**Esconder em vez de proteger.** O painel fica em `/admin-x7`, sem link em lugar nenhum. Endereços vazam pelo histórico, por logs e pelo JavaScript da página. Se não há verificação, não há proteção.

**Confiar no que o cliente diz de si.** Um cookie `perfil=cliente` convida a escrever `perfil=admin`.

**Proteger só o começo.** A primeira tela do assistente de reembolso confere o papel; a segunda, que executa o reembolso, não.

**Proteger só um método.** `POST /produtos/7` está bloqueado, e `PUT /produtos/7` faz o mesmo sem bloqueio.

**Esquecer os arquivos.** `/relatorios/2026.pdf` é entregue direto pelo servidor Web, sem passar pelo código que confere permissões.

**Confiar no `Referer`**, o cabeçalho que diz de que página a pessoa veio. Quem escreve o cabeçalho é ela.

**Aceitar campos a mais.** É a **atribuição em massa**. O perfil permite mudar nome e telefone, e o código grava tudo o que chega:

```python
usuario.atualizar(**dados_recebidos)                 # ERRADO

PERMITIDOS = {"nome", "telefone"}                    # CERTO
usuario.atualizar(**{k: v for k, v in dados_recebidos.items() if k in PERMITIDOS})
```

Na versão errada, basta acrescentar `"admin": true` ao pedido. O formulário nunca mostrou esse campo, mas o banco o tem.

---

## 27.3 Sair da pasta

A loja oferece manuais em `/baixar?arquivo=manual.pdf`, e o código abre `/srv/manuais/` + o nome recebido. Em um sistema de arquivos, `..` significa "a pasta de cima". Então:

```
/baixar?arquivo=../../etc/passwd   →   /srv/manuais/../../etc/passwd   →   /etc/passwd
```

É a **travessia de diretório**. A melhor defesa é não receber nomes: `?id=7`, e o servidor sabe qual é o arquivo 7. É a **referência indireta**, que elimina a classe inteira de erros. Se o nome for inevitável, resolva o caminho e **depois** confira se continua dentro da pasta:

```python
from pathlib import Path

BASE = Path("/srv/manuais").resolve()

def caminho_seguro(nome: str) -> Path:
    alvo = (BASE / nome).resolve()          # canonicaliza primeiro
    if not alvo.is_relative_to(BASE):       # valida depois
        raise PermissionError("fora da pasta permitida")
    return alvo
```

O `resolve` elimina os `..` e segue atalhos do sistema de arquivos. Só então a comparação faz sentido. Apagar `../` do texto é frágil, como vimos no capítulo 25. E, por baixo de tudo, o processo da loja roda como um usuário que não consegue ler quase nada fora dali (capítulo 9).

---

## 27.4 Projetar a autorização

Corrigir uma falha por vez não termina nunca. Bob decide projetar.

Primeiro, **como expressar as regras**. Por **papel** (**RBAC**, *Role-Based Access Control*): "gerentes aprovam reembolsos". Por **atributos** (**ABAC**): "gerentes aprovam reembolsos até R$ 1.000, em horário comercial". Por **propriedade**: "o dono vê seu pedido". A loja precisa do primeiro e do terceiro; a maioria das falhas ocorre no terceiro, porque papéis não sabem de quem é cada pedido.

Depois, **onde verificar**:

- No **servidor**, em **todo** pedido.
- **Negando por padrão**: uma rota nova nasce fechada, e abrir é um ato consciente. Se alguém esquecer, algo deixa de funcionar e é percebido. No padrão inverso, o esquecimento é silencioso.
- Em um ponto **central**. Verificações copiadas em 200 lugares terão ao menos uma ausente.
- Com uma segunda camada no banco, como no capítulo 23, e **registro** de quem fez o quê.

Por fim, **como testar**. Uma matriz de pessoas e ações, executada automaticamente a cada mudança:

| Ação | Anônimo | Carla | Davi | Admin |
|---|---|---|---|---|
| Ver pedido da Carla | ✗ | ✓ | ✗ | ✓ |
| Excluir produto | ✗ | ✗ | ✗ | ✓ |

Os testes comuns só conferem os ✓, porque é o que o cliente pediu. A segurança está nos **✗**.

---

## 27.5 Quando o código está certo e a ideia, errada

Nas **falhas de lógica**, o programa faz exatamente o que foi escrito. O erro está em uma **suposição** que ninguém escreveu. Não há aspas estranhas nem assinatura a procurar, e por isso ferramentas não as veem. Leia cada caso e tente achar a suposição antes da explicação.

**A ausência que virou permissão.** Para trocar a senha, o formulário pede a atual. Administradores usam outro formulário, sem esse campo, para ajudar clientes. O código: "se não veio a senha atual, é um administrador". Um cliente comum remove o campo do pedido e troca a senha de qualquer pessoa. *Suposição:* o formato do pedido revela o papel. O papel vem da **sessão**.

**A etapa pulada.** Carrinho, revisão, pagamento, entrega. Quem chega à última tela tem o pedido confirmado. Alguém vai da segunda direto para a quarta. *Suposição:* as pessoas seguem a ordem dos botões. O servidor deve guardar o **estado** de cada pedido e conferi-lo a cada etapa.

**O limite que esqueceu os negativos.** Transferências acima de 10.000 exigem aprovação: `if valor <= 10000: aprovado`. Alguém transfere **−20.000** de A para B. Passa pelo teste e move 20.000 de B para A. *Suposição:* valores são positivos. Valide o intervalo inteiro: `0 < valor <= 10000`.

**O desconto que não volta.** Três peças dão 20% de desconto. Alguém põe três no carrinho, recebe o desconto e remove duas. *Suposição:* o carrinho não muda depois do cálculo. Recalcule tudo no fechamento.

### Dois ao mesmo tempo

O último caso só aparece com pressa. Carla tem um crédito de R$ 100 e clica duas vezes, quase juntas:

```
Pedido A: lê saldo 100 ✓            grava 0
Pedido B:      lê saldo 100 ✓            grava 0
→ gastou 200 tendo 100
```

Entre **verificar** e **alterar**, houve uma brecha, e o segundo pedido passou por ela. É uma **condição de corrida**. Nos testes de Bob, com um usuário só, nunca aconteceria. A solução é tornar as duas operações **uma só**, indivisível:

```sql
UPDATE contas SET saldo = saldo - 100
WHERE id = 7 AND saldo >= 100;
-- 0 linhas alteradas = saldo insuficiente
```

O banco garante que duas dessas não se misturem na mesma linha. Quem chega depois encontra o saldo já reduzido.

### Um método para o que não tem padrão

**Escreva as suposições** ao lado do código: "suponho que o valor é positivo". Escrita, ela pode ser contestada. Depois, para cada etapa, pergunte: e se vier fora de ordem? Duas vezes? Ao mesmo tempo? Sem um campo? Com zero, um negativo, um valor enorme? Peça a alguém que **não** escreveu o código. E desconfie de trechos reaproveitados: a suposição original ainda vale no novo lugar?

---

## Resumo

- Estar logado não dá direito a tudo. Confira o **dono** e o **papel** em cada pedido.
- Esconder um endereço ou um campo não protege nada.
- Resolva o caminho antes de validá-lo, ou use referências indiretas.
- Falhas de lógica nascem de suposições não escritas sobre ordem, valores e simultaneidade.

## Exercícios

1. `/api/usuarios/15/fatura` exige login. O que mais deve ser verificado?
2. Um cupom de uso único é aceito duas vezes, com dois cliques simultâneos. Qual é a falha? Escreva a operação que a corrige.
3. Que testes revelariam o caso do valor negativo?
4. A loja quer que um cliente possa **compartilhar** um pedido com outra pessoa. Que regra de autorização surge, e que linhas ela acrescenta à matriz de testes?

<details><summary>Respostas</summary>

1. Se o usuário da sessão é o 15, ou se tem um papel que permita ver faturas alheias.
2. Condição de corrida. `UPDATE cupons SET usado = 1 WHERE codigo = ? AND usado = 0`; se nenhuma linha mudar, o cupom já foi usado.
3. Valores nos limites: −1, 0, 1, 10.000 e 10.001.
4. "O dono **ou** quem recebeu o compartilhamento pode ver; só o dono pode alterar, compartilhar e revogar." A matriz ganha uma coluna para o convidado e linhas para ver (✓), alterar (✗) e ver **depois de revogado** (✗).
</details>

## A seguir

Agora cada consulta confere o dono: `... AND usuario_id = 15`. Bob dorme tranquilo. Mas o que acontece se alguém conseguir reescrever a própria consulta?

**Fontes:** Stuttard & Pinto, caps. 8, 10 e 11 (os casos de lógica adaptam exemplos reais do cap. 11); McDonald, cap. 11.

---

**Navegação:** ← [26. Autenticação e sessões](26-autenticacao-e-sessoes.md) · [Índice](00-indice.md) · [28. Injeção](28-injecao.md) →
