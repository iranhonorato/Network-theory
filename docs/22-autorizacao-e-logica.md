# 22. Autorização e falhas de lógica

**Neste capítulo:** decidir o que cada um pode fazer, e os erros que nenhum scanner entende.
**Pré-requisito:** [capítulo 21](21-autenticacao-e-sessoes.md). Já sabemos **quem** é o usuário. Falta decidir **o que ele pode**.

---

## 22.1 Três tipos de violação

- **Vertical**: usuário comum faz algo de administrador.
- **Horizontal**: a Ana vê os dados do Bob, que tem o mesmo nível.
- **De contexto**: a ação é permitida, mas não **naquele momento**. Exemplo: alterar um pedido já enviado.

---

## 22.2 A falha mais comum: IDOR

*Insecure Direct Object Reference*: usar o identificador recebido sem conferir o dono.

```
GET /pedidos/1001   → pedido da Ana
GET /pedidos/1002   → pedido do Bob, e o servidor entrega!
```

```python
# ERRADO: só verifica se está logado
pedido = db.buscar("SELECT * FROM pedidos WHERE id = ?", [id])

# CERTO: a consulta inclui o dono
pedido = db.buscar(
    "SELECT * FROM pedidos WHERE id = ? AND usuario_id = ?",
    [id, usuario_logado.id])
if pedido is None:
    return resposta(404)
```

- Usar IDs aleatórios (UUID) **dificulta adivinhar**, mas não substitui a verificação: IDs vazam em links e registros.

---

## 22.3 Outros erros de controle de acesso

| Erro | Exemplo |
|---|---|
| **Esconder em vez de proteger** | `/admin-x7` sem link, mas sem verificação |
| **Confiar no cliente** | `?admin=false` ou `perfil=cliente` no cookie |
| **Proteger só a primeira etapa** | A etapa 1 confere; a 2, não |
| **Proteger só um método** | POST bloqueado, PUT liberado |
| **Arquivo estático** | `/relatorios/2026.pdf` aberto a quem souber o endereço |
| **Atribuição em massa** | O cliente envia `"admin": true` no JSON e o código grava tudo |
| **Confiar no `Referer`** | O cabeçalho é escrito pelo cliente |

### Atribuição em massa

```python
usuario.atualizar(**dados_recebidos)                 # ERRADO

PERMITIDOS = {"nome", "telefone"}                    # CERTO
usuario.atualizar(**{k: v for k, v in dados_recebidos.items() if k in PERMITIDOS})
```

---

## 22.4 Travessia de diretório

O usuário escolhe um arquivo e escapa da pasta prevista.

```
/baixar?arquivo=manual.pdf
/baixar?arquivo=../../../etc/passwd
```

### Defesas, da melhor para a mais frágil

1. **Referência indireta**: `?id=7`, e o servidor sabe qual é o arquivo 7.
2. Armazenamento de objetos fora do servidor.
3. Resolver o caminho e **conferir** se continua na pasta:

```python
from pathlib import Path

BASE = Path("/srv/manuais").resolve()

def caminho_seguro(nome: str) -> Path:
    alvo = (BASE / nome).resolve()          # canonicaliza primeiro
    if not alvo.is_relative_to(BASE):       # valida depois
        raise PermissionError("fora da pasta permitida")
    return alvo
```

4. Apagar `../` do texto: frágil, como vimos no capítulo 20.

E sempre: o processo da aplicação roda com **poucos privilégios** no sistema.

---

## 22.5 Projetando a autorização

### Modelos

- **RBAC**: por **papel**. "Gerentes aprovam."
- **ABAC**: por **atributos**. "Gerentes aprovam até R$ 10 mil, da própria filial, em horário comercial."
- **Por propriedade**: "o dono edita".

### Princípios

- **Negar por padrão**. Rota nova nasce fechada.
- Verificar no **servidor**, em **todo** pedido.
- **Centralizar** a regra. Verificações copiadas em 200 lugares terão ao menos uma esquecida.
- **Camadas**: aplicação, conta do banco, sistema operacional.
- **Registrar** quem fez o quê.

### Testes que valem a pena

Uma matriz usuário × ação, automatizada:

| Ação | Anônimo | Ana | Bob | Admin |
|---|---|---|---|---|
| Ver pedido da Ana | ✗ | ✓ | ✗ | ✓ |
| Excluir produto | ✗ | ✗ | ✗ | ✓ |

Teste principalmente os **✗**. É neles que está a segurança.

---

## 22.6 Falhas de lógica

O código faz o que foi programado, mas a **suposição** por trás dele está errada. Não há padrão técnico a procurar, e por isso scanners não as veem.

### Caso 1: a ausência que virou permissão

- **Função:** trocar senha. O formulário do administrador não tem o campo "senha atual".
- **Suposição:** "se o campo não veio, é um administrador".
- **Ataque:** um usuário comum remove o campo do pedido e troca a senha de qualquer um.
- **Lição:** o papel vem da **sessão**, nunca do formato do pedido.

### Caso 2: pular o pagamento

- **Função:** 1. carrinho → 2. revisão → 3. pagamento → 4. entrega.
- **Suposição:** "quem chegou à etapa 4 passou pela 3".
- **Ataque:** ir direto da 2 para a 4. O pedido sai sem pagamento.
- **Lição:** guarde o **estado** no servidor e confira-o em cada etapa.

### Caso 3: o limite que esqueceu os negativos

- **Função:** transferências acima de 10.000 exigem aprovação.
- **Código:** `if valor <= 10000: aprovado`
- **Ataque:** transferir **−20.000** de A para B. Passa pelo limite e move 20.000 de B para A.
- **Lição:** valide o intervalo inteiro: `0 < valor <= 10000`.

### Caso 4: desconto que não volta

- **Função:** comprar três itens dá desconto.
- **Ataque:** colocar os três no carrinho, receber o desconto e **remover** dois.
- **Lição:** recalcule tudo no fechamento.

### Caso 5: condição de corrida

- **Função:** saque se houver saldo.

```
Pedido A: lê saldo 100 ✓            grava 0
Pedido B:      lê saldo 100 ✓            grava 0
→ sacou 200 tendo 100
```

- **Lição:** verificar e alterar em **uma só operação**:

```sql
UPDATE contas SET saldo = saldo - 100
WHERE id = 7 AND saldo >= 100;
-- 0 linhas alteradas = saldo insuficiente
```

---

## 22.7 Como evitar falhas de lógica

- **Escreva as suposições.** "Suponho que o valor é positivo." Depois tente quebrá-las.
- Pergunte, para cada etapa: e se vier **fora de ordem**? Duas vezes? Ao mesmo tempo? Sem um campo? Com valor negativo, zero ou enorme?
- Revise com alguém que **não** escreveu o código.
- Desconfie de componentes reaproveitados: a suposição original ainda vale no novo lugar?

---

## Resumo

- Autenticar não é autorizar. Verifique o **dono** e o **papel** em cada pedido.
- Esconder não protege.
- Canonicalize o caminho antes de validar.
- Falhas de lógica nascem de suposições não escritas.

## Exercícios

1. `/api/usuarios/15/fatura` exige login. O que mais deve ser verificado?
2. Um cupom de uso único é aceito duas vezes com dois cliques simultâneos. Qual falha?
3. Que teste revelaria o caso 3?

<details><summary>Respostas</summary>

1. Se o usuário da sessão é o 15 ou tem papel que permita ver faturas alheias.
2. Condição de corrida. Marque o cupom como usado em uma operação atômica.
3. Testar valores-limite: −1, 0, 10.000 e 10.001.
</details>

**Fontes:** Stuttard & Pinto, caps. 8, 10 e 11 (os casos 1 a 4 adaptam exemplos reais do cap. 11); McDonald, cap. 11.

---

**Navegação:** ← [21. Autenticação e sessões](21-autenticacao-e-sessoes.md) · [Índice](00-indice.md) · [23. Injeção](23-injecao.md) →
