# 26. Autenticação e sessões

**O que você vai aprender:** a verificar quem é o cliente, a guardar senhas de modo que um vazamento não seja um desastre e a proteger a sessão que vem depois.
**Antes de começar:** cookies ([capítulo 13](13-http-e-a-web.md)), hash e assinatura ([capítulo 19](19-criptografia.md)). As contas de **funcionários** estão no [capítulo 23](23-identidade-e-endpoints.md); aqui tratamos dos **clientes** da aplicação.

---

## 26.1 A senha de outro site

Uma manhã, trinta clientes reclamam de compras que não fizeram. Nos logs, cada conta foi acessada com a senha certa, na primeira tentativa. Ninguém adivinhou nada. As senhas vieram do vazamento de um **outro** site, e aquelas trinta pessoas usavam a mesma na loja.

O login é atacado de três maneiras, que diferem em como distribuem as tentativas:

- **Força bruta**: muitas senhas em **uma** conta.
- **Pulverização** (*password spraying*): **uma** senha comum em muitas contas. Escapa do bloqueio por conta, pois cada uma sofre só uma falha.
- **Reuso de vazamentos** (*credential stuffing*): pares de e-mail e senha já conhecidos. Uma tentativa por conta, com alta taxa de acerto.

Limitar tentativas **por conta** só atrapalha a primeira. É preciso limitar também **por origem**, observar o total de falhas e recusar, no cadastro, senhas que constem em listas de vazamentos. Prefira esperas crescentes ao bloqueio definitivo, que permitiria a qualquer um trancar a conta da Carla.

### Fatores

Uma senha é algo que se **sabe**. Há também o que se **tem**, como um celular, e o que se **é**, como a digital. O **MFA** combina tipos **diferentes**; duas senhas são um fator só. Contra as trinta compras, qualquer segundo fator bastaria. Contra uma página falsa, não:

| Segundo fator | Resiste a uma página falsa? | Por quê |
|---|---|---|
| SMS | Não | O código é digitado no site falso; o chip pode ser clonado |
| Aplicativo de códigos (TOTP) | Não | Idem, sem depender do chip |
| Notificação no celular | Pouco | Pode ser aprovada por cansaço |
| **Passkey ou chave física** | **Sim** | A credencial está ligada ao domínio |

A **passkey** é a assinatura digital do capítulo 19 a serviço do login. No cadastro, o aparelho cria um par de chaves **para aquele domínio** e entrega à loja a pública. No login, a loja envia um desafio aleatório, e o aparelho o assina após a pessoa desbloqueá-lo. Em `loja-exemplo.com`, o navegador não encontra chave para usar, por mais que Carla acredite na página. E, se o banco da loja vazar, só há chaves públicas, inúteis para quem as roubar.

---

## 26.2 O que o login conta sem querer

Compare duas respostas:

```
"Usuário não encontrado"   ← a conta não existe
"Senha incorreta"          ← a conta existe
```

A diferença permite testar um milhão de e-mails e montar a lista de clientes. É a **enumeração**. Use uma mensagem só: "usuário ou senha inválidos". Depois, lembre que há outros canais: o cadastro que diz "este e-mail já está em uso", a recuperação de senha e até o **tempo**. Se a conta não existe, o servidor responde em 5 ms; se existe, calcula o hash e leva 300.

Mais grave é quando o erro **abre** a porta:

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

Se o banco falhar, `buscar` lança uma exceção, o `except` a engole, e a função devolve `True`. Em caso de dúvida, **negue**: o `return True` deve existir em um único ponto, alcançado só quando tudo deu certo.

---

## 26.3 Guardar o que não se deve saber

A loja precisa conferir a senha de Carla, mas não precisa **conhecê-la**. Imagine que o banco vaze e veja como cada forma de guardar se comporta.

**Texto puro.** Todas as senhas expostas, e com elas o e-mail e o banco de quem as repete.

**Cifradas.** Melhor, até alguém levar também a chave, que costuma estar no mesmo servidor.

**Hash SHA-256.** Não há como reverter, mas há como **testar**: calcula-se o hash de cada senha provável e compara-se. O SHA-256 foi feito para ser rápido, e placas gráficas testam bilhões por segundo. Além disso, senhas iguais têm hashes iguais, e tabelas prontas já trazem os mais comuns.

**Hash com sal.** O **sal** é um valor aleatório, diferente para cada pessoa, somado à senha antes do hash e guardado ao lado dele. Duas senhas iguais produzem resultados distintos, as tabelas prontas perdem a utilidade, e cada conta precisa ser atacada em separado. Ele não precisa ser secreto. Mas cada teste continua rápido.

**Hash lento com sal.** Algoritmos feitos para isso (**Argon2id**, o preferido, **scrypt** e **bcrypt**) consomem tempo e memória de propósito. Para Carla, um décimo de segundo a mais no login. Para quem testa bilhões, a diferença entre horas e séculos.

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

Em um projeto real, use a função pronta do seu framework, que também guarda os parâmetros e permite aumentá-los com os anos. E lembre o limite: nenhum hash salva `123456`, que estará entre as primeiras tentativas.

### Regras que ajudam pessoas

Prefira **comprimento** a símbolos obrigatórios, e aceite frases longas. Não force trocas periódicas sem motivo; elas produzem `Vaso2025`, `Vaso2026`. Permita **colar**, ou os gerenciadores de senha deixam de funcionar. Avise sobre login em aparelho novo e troca de senha.

---

## 26.4 A porta dos fundos: "esqueci minha senha"

Bob caprichou no login. A recuperação, feita em meia hora, pergunta o nome do primeiro animal de estimação, que Carla publicou em uma rede social. A recuperação é uma **segunda porta de entrada**, e o invasor escolhe a mais fraca.

1. Carla informa o e-mail. A resposta é **sempre** a mesma: "se a conta existir, enviaremos um link".
2. O servidor gera um código aleatório e longo, de **uso único** e curta duração. Guarda apenas o **hash** dele, pela mesma razão das senhas.
3. O link vai ao e-mail cadastrado, nunca a um endereço que venha no pedido.
4. Trocada a senha, encerram-se todas as outras sessões, e Carla é avisada.

### Deixar que outro faça

O botão "Entrar com..." delega o login a um provedor. Dois nomes se confundem aqui. **OAuth 2.0** é **autorização**: permite que um aplicativo acesse algo seu em outro serviço, sem receber sua senha. **OpenID Connect** é uma camada sobre ele que faz **autenticação**: afirma quem você é. Em empresas, o **SAML** cumpre papel semelhante.

O fluxo recomendado, chamado *authorization code*, funciona assim:

1. A loja redireciona Carla ao provedor, com um valor aleatório chamado `state` e outro derivado de um segredo temporário (mecanismo **PKCE**).
2. Carla se autentica **no provedor**. A loja nunca vê a senha.
3. O provedor a devolve à loja com um **código** de uso único na URL.
4. O servidor da loja troca o código, junto com o segredo do passo 1, por um *token* assinado que identifica Carla.

Por que não entregar o token direto na URL? Porque URLs vazam em históricos e logs. Um código roubado não serve sem o segredo. O `state` impede que alguém faça Carla concluir um login iniciado por outra pessoa. A loja ainda deve verificar a assinatura, a validade e se o token foi emitido **para ela**: aceitar um token emitido para outro aplicativo é um erro conhecido. Use uma biblioteca consolidada. O melhor sistema de login costuma ser o que você não precisou escrever.

---

## 26.5 Depois do login, a sessão

O HTTP não tem memória. Feito o login, quem representa Carla em cada pedido é um **token**. É como a pulseira de um show: na entrada conferem o documento; lá dentro, só a pulseira. Todo o esforço das seções anteriores protege a entrada. Quem leva a pulseira dispensa tudo isso.

Há duas formas de construí-la:

| | Sessão no servidor | Token assinado (**JWT**) |
|---|---|---|
| O que o navegador leva | Um identificador aleatório | Os próprios dados, assinados |
| Para conferir | Buscar no banco | Verificar a assinatura |
| Para cancelar | Apagar no servidor | Difícil antes de expirar |

O JWT (*JSON Web Token*) dispensa a consulta, útil quando há muitos serviços. O preço aparece quando um é roubado: ele vale até expirar. Seu conteúdo é **legível** (Base64), então não leve segredos. Os erros clássicos são aceitar um token que declara "sem assinatura" (`alg: none`) e usar uma chave fraca. Para a loja, a sessão no servidor é mais simples e mais segura.

### Como se rouba uma pulseira

**Adivinhando.** Este token parece aleatório:

```
dXNlcj1jYXJsYTtkYXRhPTIwMjYtMTItMjg=
```

É Base64 de `user=carla;data=2026-12-28`. Troca-se o nome, e pronto. Um identificador deve vir de um gerador criptográfico, com 128 bits ou mais, sem significado nenhum.

**Lendo.** Na rede, se não houver HTTPS e `Secure`. Na página, por um script injetado, se faltar `HttpOnly`. Em logs e históricos, se o token estiver na URL. No próprio aparelho, por um programa malicioso.

**Impondo.** Este é o mais sutil, e se chama **fixação**:

1. O atacante abre a loja e recebe um token válido, ainda sem login.
2. Faz Carla usar **esse** token, por exemplo, com um link que o carrega.
3. Carla entra na conta. Se o token não mudar, o do atacante agora está autenticado.

Ele não roubou a pulseira; distribuiu uma cópia antes. A defesa é uma linha: **gerar um token novo no momento do login**.

---

## 26.6 Um cookie bem configurado

```http
Set-Cookie: __Host-sessao=9f8e...; Path=/; Secure; HttpOnly; SameSite=Lax
```

Cada palavra responde a um dos roubos acima. `Secure` cuida da rede; `HttpOnly`, dos scripts; `SameSite`, dos pedidos vindos de outros sites (capítulo 29). O prefixo `__Host-` faz o navegador recusar o cookie se faltar `Secure`, se o caminho não for `/` ou se houver `Domain`, o que impede um subdomínio menos protegido de impor um cookie à loja.

E a sessão precisa de um ciclo de vida:

- [ ] Token novo no login e em toda mudança de privilégio
- [ ] Expiração por inatividade **e** por tempo total
- [ ] **Sair** invalida no **servidor**, não só apaga o cookie
- [ ] Trocar a senha encerra as demais sessões
- [ ] Ações sensíveis, como mudar o e-mail, pedem nova autenticação

O último item limita o dano de uma sessão roubada: o invasor vê os pedidos, mas não toma a conta.

---

## Resumo

- Reuso de senhas é o ataque mais prático. MFA o detém, e passkeys resistem também a páginas falsas.
- Senhas: hash lento, com sal. Mensagens e tempos de resposta: iguais.
- A recuperação de senha precisa ser tão forte quanto o login.
- A sessão vale tanto quanto a senha enquanto durar. Renove o token ao entrar e invalide-o ao sair.

## Exercícios

1. Por que o sal não precisa ser secreto? O que mudaria se fosse o mesmo para todos?
2. O login responde em 5 ms para e-mails inexistentes e em 300 ms para os demais. O que isso revela e como corrigir?
3. O botão "Sair" apenas apaga o cookie do navegador. Descreva um cenário em que isso prejudica Carla.
4. Corrija a função `entrar` da seção 26.2.
5. No fluxo de login delegado, um atacante lê o código em um log do servidor. Por que ele, sozinho, não basta?

<details><summary>Respostas</summary>

1. Sua função é tornar cada hash único, o que funciona mesmo que ele seja conhecido. Se fosse o mesmo para todos, senhas iguais voltariam a ter hashes iguais, e um só teste valeria contra todas as contas.
2. Revela quais contas existem. Calcule um hash fictício quando a conta não existir, para igualar os tempos.
3. Alguém copiou o token antes, em um computador compartilhado. Carla clica em "Sair" e acha que encerrou, mas o token continua aceito.
4. Por exemplo: `conta = buscar(usuario)` e `return conta is not None and senha_ok(conta, senha)`, deixando a exceção subir para uma página de erro. Nenhum erro devolve `True`.
5. O código é de uso único e só pode ser trocado por quem tem o segredo temporário gerado no início (PKCE), que não passou pela URL.
</details>

## A seguir

Sabemos que é Davi. Ele está logado, com senha forte e passkey. Então troca um número na barra de endereços, e o pedido da Carla aparece na tela.

**Fontes:** Stuttard & Pinto, caps. 6 e 7; McDonald, caps. 9 e 10. Passkeys, JWT, OAuth com PKCE (RFCs 6749 e 7636), OpenID Connect e as políticas atuais de senha (NIST SP 800-63B) foram complementados.

---

**Navegação:** ← [25. Segurança Web: fundamentos](25-seguranca-web-fundamentos.md) · [Índice](00-indice.md) · [27. Autorização e falhas de lógica](27-autorizacao-e-logica.md) →
