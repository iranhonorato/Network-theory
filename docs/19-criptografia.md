# 19. Criptografia

**Neste capítulo:** as ferramentas matemáticas que permitem conversar com segurança em uma rede hostil.
**Pré-requisito:** [capítulo 18](18-fundamentos-de-seguranca.md). Quem ataca uma rede pode **ler**, **alterar** e **falsificar** mensagens. Cada ferramenta aqui responde a um desses poderes. No próximo capítulo, você verá quais ataques elas bloqueiam e quais não.

---

## 19.1 Visão geral

| Necessidade | Ferramenta |
|---|---|
| Sigilo | Cifra simétrica |
| Detectar mudança acidental | Hash |
| Detectar mudança proposital | MAC, assinatura |
| Combinar uma chave em público | Diffie–Hellman |
| Provar autoria a todos | Assinatura digital |
| Guardar senhas | Hash lento com sal |

### Princípio de Kerckhoffs

O sistema deve ser seguro mesmo que tudo seja público, **menos a chave**. Desconfie de "algoritmo secreto exclusivo".

---

## 19.2 Primeiros passos: cifras simples

### César e substituição

- Desloque cada letra 3 posições: `REDE` → `UHGH`.
- Uma substituição qualquer tem 26! chaves e **mesmo assim é fraca**: a frequência das letras denuncia o texto. Em português, `A` e `E` dominam.
- **Lição:** muitas chaves não bastam. A cifra precisa esconder **padrões**.

### XOR e a chave de uso único

```
texto   01101000
chave   10110101
XOR     11011101    → aplicar a chave de novo recupera o texto
```

- Se a chave for **aleatória, do tamanho da mensagem e usada uma única vez**, a cifra é inquebrável (*one-time pad*).
- Pouco prática: seria preciso entregar chaves gigantes em segredo.
- **Reutilizar é fatal**: `C1 XOR C2 = M1 XOR M2`, e a chave desaparece da conta.

---

## 19.3 Criptografia simétrica

Uma **mesma chave** cifra e decifra. É muito rápida.

### Cifras de bloco: AES

- Blocos de 128 bits, chaves de 128, 192 ou 256.
- Substitui o **DES** (chave de 56 bits, quebrável por força bruta).

### Modos de operação

| Modo | Ideia | Avaliação |
|---|---|---|
| **ECB** | Cada bloco isolado | **Não use**: blocos iguais geram cifras iguais |
| **CBC** | Cada bloco depende do anterior | Exige cuidado; sofreu ataques de *padding oracle* |
| **CTR** | Transforma o bloco em fluxo | Bom, mas sem integridade |
| **GCM** | CTR + autenticação | **Recomendado** |

> **Exemplo do ECB.** Uma imagem cifrada em ECB continua reconhecível, porque áreas de mesma cor produzem blocos iguais.

### Cifras de fluxo

- Geram uma sequência pseudoaleatória e fazem XOR com os dados.
- **ChaCha20-Poly1305**: moderna e rápida sem hardware especial. **RC4**: obsoleta.

### Nonce

- Número usado **uma só vez** com cada chave. Não é secreto.
- Repetir um nonce no GCM ou no ChaCha20 destrói a segurança, pelo mesmo motivo do XOR acima.

### Criptografia autenticada (AEAD)

- Sigilo **e** integridade em uma só operação. É o padrão atual: AES-GCM e ChaCha20-Poly1305.
- **Cifrar sem autenticar permite alterar** a mensagem sem conhecer o conteúdo.

---

## 19.4 O problema da chave

Como combinar uma chave com um site que você nunca visitou, se todos escutam?

### Diffie–Hellman

> **Analogia das tintas.** Ana e a loja combinam em público uma cor base. Cada uma mistura a sua cor secreta e envia o resultado. Ao receber, cada uma acrescenta a própria cor secreta. As duas chegam à **mesma** cor final. Quem escuta vê as misturas, mas não consegue separá-las.

Com números pequenos (só para ilustrar), `p = 23` e `g = 5`:

| | Ana | Loja |
|---|---|---|
| Segredo | a = 6 | b = 15 |
| Envia | 5⁶ mod 23 = **8** | 5¹⁵ mod 23 = **19** |
| Calcula | 19⁶ mod 23 = **2** | 8¹⁵ mod 23 = **2** |

- Na prática, usa-se a versão com **curvas elípticas** (X25519).
- **Sigilo futuro** (*forward secrecy*): com chaves temporárias, roubar a chave do servidor **amanhã** não revela conversas gravadas **hoje**.
- **Limite:** DH sozinho não diz **com quem** você combinou. Um intermediário pode fazer um acordo com cada lado. É preciso autenticar.

---

## 19.5 Criptografia de chave pública

Cada pessoa tem um **par** de chaves:

| Operação | Chave usada | Resultado |
|---|---|---|
| Cifrar para a Ana | Pública da Ana | Só a Ana lê |
| Assinar como a Ana | Privada da Ana | Todos verificam |

- **RSA**: baseia-se na dificuldade de fatorar números grandes. Use 2048 bits ou mais, sempre com o preenchimento correto (OAEP, PSS).
- **Curvas elípticas** (ECDSA, Ed25519): mesma segurança com chaves menores.
- É **muito mais lenta** que a simétrica. Na prática, usa-se o modelo **híbrido**: chave pública para combinar uma chave, simétrica para os dados.

### Computação quântica

- Um computador quântico grande quebraria RSA, DH e curvas elípticas. AES-256 resistiria.
- Já existem padrões **pós-quânticos**, como o **ML-KEM** (2024), adotados junto com os atuais. A motivação é o ataque "grave agora, decifre depois".

---

## 19.6 Hash

Transforma qualquer dado em uma impressão digital de tamanho fixo.

- **Mão única**: não se volta ao original.
- **Resistente a colisões**: inviável achar dois dados com o mesmo hash.
- Uma mudança mínima altera tudo.

| Algoritmo | Situação |
|---|---|
| MD5, SHA-1 | Quebrados para colisões; não use em segurança |
| SHA-256, SHA-3, BLAKE2 | Bons |

- **Paradoxo do aniversário:** com 23 pessoas, a chance de duas fazerem aniversário no mesmo dia passa de 50%. Há poucas pessoas, mas muitos **pares**.
- Pelo mesmo motivo, achar uma colisão em um hash de *n* bits custa cerca de 2^(n/2), e não 2^n. Daí os 256 bits.

---

## 19.7 MAC e assinatura

Um hash sozinho não protege contra um adversário: ele altera a mensagem **e recalcula** o hash.

- **MAC** (como o HMAC): hash com **chave compartilhada**. Prova integridade e origem para quem tem a chave.
- **Assinatura digital**: usa a chave privada. Qualquer um verifica, e o autor não pode negar.

```python
import hashlib, hmac, secrets

chave = secrets.token_bytes(32)
mensagem = b"pagar 100 para bob"
etiqueta = hmac.new(chave, mensagem, hashlib.sha256).digest()

def valida(msg, tag):
    esperado = hmac.new(chave, msg, hashlib.sha256).digest()
    return hmac.compare_digest(esperado, tag)     # compara em tempo constante

print(valida(mensagem, etiqueta))                 # True
print(valida(b"pagar 900 para bob", etiqueta))    # False
```

- `compare_digest` evita revelar, pelo **tempo** de resposta, quantos bytes estavam certos.
- Para impedir a **repetição** de uma mensagem válida, inclua um nonce ou contador.

---

## 19.8 Certificados e PKI

**Pergunta:** como saber que a chave pública é mesmo da loja?

- **Certificado** (X.509): documento que liga um **nome** a uma **chave pública**, assinado por uma **autoridade certificadora (AC)**.

```
AC raiz (já instalada no sistema)
  └─ assina → AC intermediária
                └─ assina → certificado de loja.exemplo
```

### O que o navegador verifica

1. A cadeia leva a uma raiz confiável.
2. O **nome** corresponde ao site.
3. Está dentro da **validade**.
4. Não foi revogado.

### Limites

- Qualquer AC confiável pode emitir para qualquer nome. Por isso existem os registros públicos de **transparência de certificados** e o registro CAA (capítulo 12).
- O cadeado prova que você fala com **aquele domínio**. Não prova que o dono é honesto. Sites de golpe também têm certificado.

---

## 19.9 Aleatoriedade

- Chaves previsíveis anulam qualquer algoritmo.
- Use geradores **criptográficos**: em Python, `secrets`, nunca `random`.

---

## 19.10 Regras práticas

- **Não invente** algoritmos nem protocolos.
- Use bibliotecas de alto nível (libsodium, Tink).
- Prefira AEAD.
- Nunca deixe chaves no código. Planeje a troca delas.
- Codificação (Base64) não é criptografia.

---

## Resumo

- Simétrica é rápida; chave pública resolve o encontro entre desconhecidos; na prática, usam-se juntas.
- Integridade contra adversários exige MAC ou assinatura.
- Diffie–Hellman combina chaves; certificados dizem com quem.
- Erros de uso (nonce repetido, ECB, chave previsível) são mais comuns que quebras de algoritmo.

## Exercícios

1. Um arquivo e seu SHA-256 estão no mesmo site invadido. O hash ajuda?
2. A Ana quer enviar algo que só o Bob leia e que ele saiba ser dela. Quais chaves usa?
3. Por que o DH precisa ser combinado com certificados?

<details><summary>Respostas</summary>

1. Não contra o invasor, que troca os dois. Ajudaria uma assinatura.
2. A pública do Bob para cifrar e a privada dela para assinar.
3. Para impedir que um intermediário negocie com os dois lados.
</details>

**Fontes:** Tanenbaum, §8.4–8.8; Kurose & Ross, §8.2–8.4; Forshaw, cap. 7; McDonald, cap. 13. As recomendações atuais e a parte pós-quântica foram complementadas.

---

**Navegação:** ← [18. Fundamentos de segurança](18-fundamentos-de-seguranca.md) · [Índice](00-indice.md) · [20. Ataques à rede](20-ataques-a-rede.md) →
