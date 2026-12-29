# 26. Autenticação e sessões

**Neste capítulo:** provar quem é o usuário e lembrar disso com segurança.
**Pré-requisito:** [capítulo 25](25-seguranca-web-fundamentos.md). É o primeiro elo da corrente de controle de acesso. Aqui a pergunta é só **quem é você**. O que cada um **pode fazer** é autorização, no próximo capítulo.

Este capítulo olha o login de uma **aplicação**. As contas de funcionários, administradores e serviços estão no [capítulo 23](23-identidade-e-endpoints.md).

---

## 26.1 Fatores de autenticação

- Algo que você **sabe**: senha.
- Algo que você **tem**: celular, chave física.
- Algo que você **é**: digital, rosto.

**Múltiplos fatores (MFA)** combinam tipos **diferentes**. Duas senhas são um fator só.

| Segundo fator | Resiste a phishing? | Observação |
|---|---|---|
| SMS | Não | Sujeito a clonagem de chip; melhor que nada |
| Aplicativo com código (TOTP) | Não | O usuário pode digitar o código no site falso |
| Notificação no celular | Pouco | Risco de aprovar por cansaço |
| **Chave física ou passkey** (WebAuthn) | **Sim** | A credencial está ligada ao domínio verdadeiro |

- **Passkeys** usam assinatura digital (capítulo 19). O site guarda apenas a chave pública, inútil para quem a roubar.

---

## 26.2 Ataques ao login

### Adivinhação

- **Força bruta**: muitas senhas em uma conta.
- **Pulverização** (*password spraying*): uma senha comum em muitas contas. Escapa do bloqueio por conta.
- **Reuso de vazamentos** (*credential stuffing*): pares de e-mail e senha vazados de **outros** sites. É um dos mais eficazes, porque as pessoas repetem senhas.

### Enumeração de usuários

```
"Usuário não encontrado"   ← revela que a conta não existe
"Senha incorreta"          ← revela que a conta existe
```

- Use uma só mensagem: "Usuário ou senha inválidos".
- Atenção a sinais indiretos: **tempo de resposta**, cadastro e recuperação de senha.

### Falha aberta

```python
def entrar(usuario, senha):
    try:
        conta = buscar(usuario)
        if not senha_ok(conta, senha):
            return False
    except Exception:
        pass            # ERRADO: um erro interno libera o acesso
    return True
```

Em caso de erro, **negue**. É o princípio do padrão seguro.

---

## 26.3 Guardando senhas

### A evolução dos erros

| Forma | Se o banco vazar |
|---|---|
| Texto puro | Todas as senhas expostas |
| Cifrada | Expostas, se a chave também vazar |
| Hash rápido (SHA-256) | Bilhões de testes por segundo |
| Hash + **sal** | Impede tabelas prontas; ainda rápido |
| **Hash lento + sal** | Cada teste custa caro ✓ |

- **Sal**: valor aleatório por usuário. Senhas iguais geram resultados diferentes.
- Algoritmos: **Argon2id** (preferido), **scrypt**, **bcrypt**.

```python
import hashlib, hmac, secrets

PARAM = dict(n=2**15, r=8, p=3, maxmem=64 * 1024 * 1024)

def criar_hash(senha: str) -> tuple[bytes, bytes]:
    sal = secrets.token_bytes(16)
    return sal, hashlib.scrypt(senha.encode(), salt=sal, **PARAM)

def confere(senha: str, sal: bytes, guardado: bytes) -> bool:
    calculado = hashlib.scrypt(senha.encode(), salt=sal, **PARAM)
    return hmac.compare_digest(calculado, guardado)

sal, h = criar_hash("cavalo-bateria-grampo")
print(confere("cavalo-bateria-grampo", sal, h))   # True
print(confere("123456", sal, h))                  # False
```

Em um projeto real, prefira a função pronta do seu framework, que também guarda os parâmetros.

---

## 26.4 Boas políticas

- **Comprimento** importa mais que símbolos obrigatórios. Aceite frases longas.
- Compare com listas de senhas **vazadas**.
- Não force trocas periódicas sem motivo; elas geram `Senha1`, `Senha2`.
- Permita **colar**, para que gerenciadores de senha funcionem.
- Limite tentativas por **conta** e por **origem**, com espera crescente. O bloqueio definitivo permite que um atacante tranque contas alheias.
- Avise o usuário sobre login novo e troca de senha.

### Recuperação de senha

É uma **porta alternativa** e deve ser tão forte quanto a principal.

1. O usuário informa o e-mail. A resposta é **sempre** igual: "se a conta existir, enviaremos um link".
2. Gere um código aleatório, longo, de **uso único** e curta duração. Guarde só o hash dele.
3. Após a troca, encerre as outras sessões e avise o usuário.

Perguntas como "nome do animal" são senhas fracas, muitas vezes públicas em redes sociais.

### Delegar

- **OpenID Connect** ("Entrar com…") é **autenticação**. **OAuth 2.0** é **autorização** para acessar recursos. **SAML** é comum em empresas.
- O melhor sistema de login costuma ser o que você **não** precisou escrever.

---

## 26.5 Sessões

O HTTP não tem memória (capítulo 13). Após o login, um **token** representa o usuário em cada pedido.

> É a pulseira de um show. Na entrada conferem seu documento; lá dentro, só a pulseira. Quem a rouba entra no seu lugar.

### Sessão no servidor ou token assinado

| | Sessão no servidor | Token assinado (JWT) |
|---|---|---|
| No navegador | Identificador aleatório | Os próprios dados, assinados |
| Revogar | Fácil: apague | Difícil antes de expirar |
| Cuidado | Armazenamento compartilhado | Verificar assinatura, algoritmo e validade |

- O conteúdo do JWT é **legível** (Base64). Não guarde segredos nele.
- Erros clássicos: aceitar `alg: none` ou usar chave fraca.
- Para sites comuns, a sessão no servidor é mais simples e segura.

---

## 26.6 Ataques à sessão

| Ataque | Como | Defesa |
|---|---|---|
| **Previsão** | Token sequencial ou derivado do usuário | Aleatório, 128 bits ou mais |
| **Roubo na rede** | HTTP sem cifra | HTTPS e `Secure` |
| **Roubo por XSS** | Script lê o cookie | `HttpOnly` e capítulo 29 |
| **Vazamento** | Token na URL vai para históricos e registros | Nunca o coloque na URL |
| **Fixação** | O atacante impõe um token **antes** do login | Gerar **novo** token ao entrar |
| **Sessão eterna** | Token antigo ainda vale | Expiração |

### Fixação passo a passo

1. O atacante obtém um token válido, ainda sem login.
2. Faz a vítima usar esse mesmo token.
3. A vítima entra na conta. Se o token **não mudar**, o do atacante agora está autenticado.

### Exemplo: token que parece aleatório

```
dXNlcj1hbmE7ZGF0YT0yMDI2LTEyLTI4
```

Decodificando o Base64: `user=ana;data=2026-12-28`. Basta trocar o nome.

---

## 26.7 Cookie bem configurado

```http
Set-Cookie: __Host-sessao=9f8e...; Path=/; Secure; HttpOnly; SameSite=Lax
```

- O prefixo `__Host-` faz o navegador exigir `Secure`, `Path=/` e ausência de `Domain`, o que impede subdomínios de interferirem.

### Ciclo de vida

- [ ] Novo token no login e na mudança de privilégio
- [ ] Expiração por inatividade **e** por tempo total
- [ ] **Sair** invalida no **servidor**, não só apaga o cookie
- [ ] Trocar a senha encerra as outras sessões
- [ ] Ações sensíveis pedem nova autenticação

---

## Resumo

- MFA reduz muito o risco; passkeys também resistem a phishing.
- Senhas: hash lento com sal. Mensagens de erro: iguais.
- A recuperação de senha é uma segunda porta de entrada.
- O token de sessão vale tanto quanto a senha enquanto durar.

## Exercícios

1. Por que o sal não precisa ser secreto?
2. O "Sair" apenas remove o cookie do navegador. Qual o risco?
3. O login responde em 5 ms para e-mails inexistentes e em 300 ms para os existentes. O que isso revela?

<details><summary>Respostas</summary>

1. Sua função é tornar cada hash único e inutilizar tabelas prontas. Isso funciona mesmo que ele seja conhecido.
2. Quem copiou o token antes continua com acesso.
3. Quais contas existem: o hash lento só roda quando há usuário. Solução: calcular um hash fictício nos demais casos.
</details>

**Fontes:** Stuttard & Pinto, caps. 6 e 7; McDonald, caps. 9 e 10. Passkeys, JWT e as políticas atuais de senha foram complementados.

---

**Navegação:** ← [25. Segurança Web: fundamentos](25-seguranca-web-fundamentos.md) · [Índice](00-indice.md) · [27. Autorização e falhas de lógica](27-autorizacao-e-logica.md) →
