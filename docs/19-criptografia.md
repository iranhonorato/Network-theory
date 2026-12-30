# 19. Criptografia

**O que você vai aprender:** como dois desconhecidos conversam em segredo diante de todos, como provar que uma mensagem não foi alterada e por que quase sempre se quebra o **uso**, não o algoritmo.
**Antes de começar:** confidencialidade, integridade e autenticação ([capítulo 18](18-fundamentos-de-seguranca.md)). Não é preciso matemática além de potências e resto de divisão.

---

## 19.1 O mensageiro é o inimigo

Carla envia à loja o número do cartão. A mensagem atravessa o Wi-Fi de um café, dois provedores e uma dezena de roteadores. Suponha que um deles seja hostil. Ele tem três poderes: **ler**, **alterar** e **falsificar**. Cada ferramenta deste capítulo retira um deles:

| Necessidade | Ferramenta | Seção |
|---|---|---|
| Que ninguém leia | Cifra simétrica | 19.3 |
| Combinar uma chave diante de todos | Diffie–Hellman | 19.4 |
| Provar autoria | Assinatura digital | 19.5 |
| Detectar alteração proposital | MAC | 19.6 |
| Saber de quem é uma chave | Certificado | 19.7 |

Antes, uma regra que orienta todas: o **princípio de Kerckhoffs**. O sistema deve ser seguro mesmo que o adversário saiba tudo sobre ele, **menos a chave**. Parece generosidade, mas é prudência. Um algoritmo público foi atacado por especialistas durante anos; um "algoritmo exclusivo e secreto" só foi examinado por quem o vendeu.

---

## 19.2 Aprender com cifras fracas

**Cifrar** é transformar um texto de modo que só quem tem a **chave** o recupere. A cifra de César desloca as letras: com chave 3, `REDE` vira `UHGH`. Há 25 deslocamentos possíveis, e testam-se todos em um minuto.

Melhoremos: em vez de deslocar, trocamos cada letra por outra qualquer, segundo uma tabela secreta. As chaves possíveis são 26 × 25 × 24..., mais de 10²⁶. Testar todas é inviável. E, no entanto, a cifra é quebrada com lápis e papel. Olhe de novo `UHGH`: o `H` aparece duas vezes, porque o `E` aparecia duas vezes. Em um texto longo em português, o símbolo mais comum provavelmente é `A` ou `E`. O segredo das letras vai caindo uma a uma.

A lição vale até hoje: **muitas chaves não bastam; é preciso esconder padrões**.

### A cifra perfeita, e por que não a usamos

A operação **XOR** compara dois bits e dá 1 se forem diferentes. Aplicada duas vezes com a mesma chave, volta ao original:

```
texto    01101000
chave    10110101
cifrado  11011101    → XOR com a chave de novo = 01101000
```

Se a chave for **aleatória**, **do tamanho da mensagem** e **usada uma única vez**, a cifra é inquebrável, e isso pode ser provado: qualquer texto daquele tamanho seria igualmente possível. É o ***one-time pad***. O problema é entregar em segredo uma chave tão longa quanto a conversa. Quem consegue isso já teria um canal seguro para a própria conversa.

E o "uma única vez" é literal. Cifrando duas mensagens com a mesma chave e fazendo XOR entre os resultados, a chave se cancela: `C1 XOR C2 = M1 XOR M2`. Sobra uma combinação dos dois textos, cheia de padrões. Guarde este erro, porque ele voltará disfarçado.

---

## 19.3 Uma chave para os dois lados

A **criptografia simétrica** usa a mesma chave para cifrar e decifrar. É rápida e protege quase todo o volume de dados da Internet. O padrão é o **AES** (*Advanced Encryption Standard*), uma **cifra de bloco**: recebe 128 bits e uma chave de 128, 192 ou 256 bits, e devolve 128 bits embaralhados. Ele substituiu o **DES**, cuja chave de 56 bits ficou ao alcance de quem testa todas.

O AES sabe tratar **um bloco**. Uma foto tem milhares. O modo de encadeá-los é o **modo de operação**, e errar nele anula um algoritmo perfeito:

- **ECB** cifra cada bloco isoladamente. Blocos iguais geram cifras iguais, e o padrão reaparece: uma imagem cifrada assim continua reconhecível, porque áreas da mesma cor viram áreas do mesmo "ruído". É a cifra de substituição de novo. **Não use.**
- **CBC** mistura cada bloco com o anterior. Esconde padrões, mas não detecta alterações, e já sofreu ataques engenhosos em que o servidor, ao informar erros de formato, ajudava a decifrar.
- **CTR** cifra um contador (1, 2, 3...) e usa o resultado como sequência para um XOR. É um *one-time pad* feito em casa, com uma sequência que só **parece** aleatória.
- **GCM** é o CTR com uma etiqueta que denuncia qualquer alteração. É o recomendado.

Outra família, as **cifras de fluxo**, gera diretamente essa sequência. A moderna **ChaCha20-Poly1305** é rápida mesmo em celulares sem hardware dedicado. A antiga **RC4** está obsoleta.

### O erro disfarçado

Tanto no GCM quanto no ChaCha20, a sequência depende da chave e de um número, o **nonce** (*number used once*). Ele não precisa ser secreto, mas **não pode se repetir** com a mesma chave. Se repetir, a sequência será a mesma, e voltamos ao cancelamento da seção anterior. Bibliotecas inteiras já foram comprometidas por um contador que voltava a zero quando o aparelho reiniciava.

### Sigilo não é integridade

Suponha uma mensagem em CTR que diz `pagar 100`. O atacante não consegue lê-la, mas conhece o formato. Se inverter certos bits do texto cifrado na posição do `1`, os mesmos bits se invertem no texto decifrado, e o `1` pode virar `9`. Ele alterou o que não conseguia ler.

Por isso o padrão atual é a **criptografia autenticada** (AEAD, *Authenticated Encryption with Associated Data*), que cifra e protege contra alterações em uma só operação. AES-GCM e ChaCha20-Poly1305 são desse tipo. Se um único bit mudar, a decifração falha por inteiro.

---

## 19.4 Combinar um segredo em voz alta

Falta um detalhe enorme. Carla nunca visitou a loja. Como combinam a chave, se todos escutam?

> **A analogia das tintas.** Carla e a loja escolhem, em público, uma cor base. Cada uma mistura a ela a sua cor secreta e envia o resultado. Ao receber a mistura da outra, cada uma acrescenta a própria cor secreta. As duas chegam à **mesma** cor final: base + Carla + loja. Quem escuta viu a base e as duas misturas, mas não sabe separar tintas já misturadas.
>
> **Onde a analogia falha:** separar tintas é impossível; o equivalente matemático é apenas **inviável** com os computadores atuais, desde que os números sejam grandes.

É o **Diffie–Hellman**. "Misturar" é elevar um número a uma potência e tomar o resto da divisão (mod). Com números pequenos, só para acompanhar, a base pública é `g = 5` e o módulo, `p = 23`:

| | Carla | Loja |
|---|---|---|
| Escolhe em segredo | a = 6 | b = 15 |
| Envia em público | 5⁶ mod 23 = **8** | 5¹⁵ mod 23 = **19** |
| Calcula com o que recebeu | 19⁶ mod 23 = **2** | 8¹⁵ mod 23 = **2** |

As duas chegam a 2, que nunca passou pela rede. Funciona porque elevar a 6 e depois a 15 dá o mesmo que elevar a 15 e depois a 6. Quem escuta conhece 5, 23, 8 e 19 e precisaria descobrir que potência de 5 deixa resto 8. Com 23, testa-se em segundos. Com números de centenas de dígitos, não se conhece um método viável. Hoje se usa a mesma ideia sobre **curvas elípticas**, com números menores; o nome que você verá é **X25519**.

Há um benefício extra. Se as chaves secretas forem sorteadas a cada conversa e apagadas depois, quem roubar o servidor **amanhã** não decifra o que gravou **hoje**. É o **sigilo futuro** (*forward secrecy*).

E um limite decisivo: Carla combinou uma chave, mas **com quem**? Um intermediário pode fazer um acordo com ela, outro com a loja e repassar tudo, lendo no meio. O Diffie–Hellman não percebe. Precisamos provar identidade.

---

## 19.5 Duas chaves: uma pública, outra privada

Na **criptografia de chave pública**, cada um tem um **par** de chaves ligadas matematicamente. Uma é divulgada, a outra nunca sai de casa. O que uma faz, só a outra completa:

| Quero | Uso | Efeito |
|---|---|---|
| Que só a loja leia | A chave **pública da loja** para cifrar | Só a privada dela decifra |
| Provar que fui eu, a loja | A **minha chave privada** para assinar | Qualquer um confere com a minha pública |

O segundo uso é a **assinatura digital**. Ela prova a origem e a integridade ao mesmo tempo, diante de qualquer pessoa. E, como só o dono tem a chave privada, ele não pode negar a autoria com facilidade. Diferente da assinatura em papel, ela depende do **conteúdo**: não dá para recortá-la e colar em outro documento.

O **RSA** se apoia na dificuldade de fatorar números enormes; use 2.048 bits ou mais e os esquemas de preenchimento corretos (OAEP para cifrar, PSS para assinar). **ECDSA** e **Ed25519** usam curvas elípticas, com chaves bem menores.

Por que não usar isso para tudo? Porque é muito mais lento que o AES. A prática é o **modelo híbrido**: chave pública para o encontro inicial, simétrica para os dados. Você o verá no TLS, no SSH, na VPN e no e-mail cifrado.

### E os computadores quânticos?

Um computador quântico grande o suficiente quebraria RSA, Diffie–Hellman e curvas elípticas. O AES com 256 bits resistiria. Tal máquina não existe hoje, até onde se sabe, mas alguém pode **gravar agora e decifrar depois**. Por isso já há padrões **pós-quânticos**, como o **ML-KEM**, publicado em 2024, usado em conjunto com os atuais: para quebrar a conversa, seria preciso vencer os dois.

---

## 19.6 Impressões digitais

Uma **função hash** transforma qualquer quantidade de dados em um valor curto e fixo, de 256 bits por exemplo. Boas funções têm três propriedades: não se volta do resultado aos dados; mudar uma letra muda tudo; e é inviável achar dois dados com o mesmo resultado, a chamada **colisão**. Use **SHA-256**, **SHA-3** ou **BLAKE2**. No **MD5** e no **SHA-1**, já se fabricam colisões.

Por que 256 bits, se 128 já são um número astronômico? Por causa do **paradoxo do aniversário**. Em uma sala com 23 pessoas, a chance de duas fazerem aniversário no mesmo dia passa de 50%. Parece pouca gente para 365 dias, mas o que conta são os **pares**: 23 × 22 ÷ 2 = 253. Do mesmo modo, achar **alguma** colisão em um hash de *n* bits custa cerca de 2^(n/2) tentativas, não 2^n. Com 128 bits, seriam 2⁶⁴, ao alcance de grandes organizações.

### Hash não é assinatura

Bob publica um programa com seu SHA-256 ao lado. Isso detecta um download corrompido. Não detecta um invasor, que troca o programa **e** o hash. Para enfrentar um adversário, a impressão precisa envolver um segredo:

- **MAC** (*Message Authentication Code*), como o **HMAC**: hash calculado com uma **chave compartilhada**. Quem não tem a chave não consegue produzir a etiqueta certa.
- **Assinatura**: usa a chave privada. Qualquer um verifica.

A diferença aparece em uma disputa. Com um MAC, os dois lados têm a chave, e ambos poderiam ter criado a mensagem. Só a assinatura aponta o autor a terceiros.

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

Por que `compare_digest`, e não `==`? Uma comparação comum pode parar no primeiro byte errado. Medindo o **tempo** de resposta muitas vezes, um atacante descobriria quantos bytes acertou e adivinharia um de cada vez. Repare no que ainda falta: nada impede alguém de reenviar a mensagem válida "pagar 100" dez vezes. Contra essa **repetição** (*replay*), inclui-se nela um contador ou nonce que o receptor só aceite uma vez.

---

## 19.7 De quem é esta chave?

Voltemos a Carla. A loja envia sua chave pública, e Carla confere assinaturas com ela. Mas como sabe que a chave é **da loja**, e não do intermediário? Se a resposta fosse "a loja garante", andaríamos em círculos.

É preciso um terceiro em quem Carla já confie. Um **certificado** é um documento que liga um **nome** a uma **chave pública**, assinado por uma **autoridade certificadora** (AC). O conjunto de regras, autoridades e certificados se chama **PKI** (*Public Key Infrastructure*). Algumas dezenas de autoridades **raiz** vêm instaladas no sistema ou no navegador:

```
AC raiz (já instalada)
  └─ assina → AC intermediária
                └─ assina → certificado de loja.exemplo
```

O navegador percorre a corrente de baixo para cima e verifica: ela termina em uma raiz conhecida? O **nome** no certificado é o do site? Está dentro da **validade**? Não foi **revogado**? E, por fim, exige que o servidor **assine algo na hora**, provando que possui a chave privada. O certificado em si é público, e qualquer um pode copiá-lo.

### O que fazer quando a chave vaza

Bob publica por engano a chave privada da loja. O certificado continua válido por semanas. A autoridade pode **revogá-lo**, mas como avisar os navegadores? Listas completas são grandes. Consultar a autoridade a cada visita é lento e lhe revela quem visita o quê; além disso, se a consulta falha, a maioria dos navegadores segue em frente, e um atacante no caminho pode fazê-la falhar. Hoje, os navegadores recebem resumos periódicos das revogações, e a tendência é encurtar a vida dos certificados, para que o problema expire sozinho. Isso torna a **renovação automática** obrigatória na prática.

### O que o cadeado não diz

- Qualquer autoridade confiável pode emitir para **qualquer** nome; uma só comprometida afeta todos. Por isso toda emissão é publicada em registros de **transparência de certificados**, onde Bob pode vigiar se alguém emitiu um para a loja. O registro CAA (capítulo 12) restringe quem pode emitir.
- O cadeado prova que você fala com **aquele domínio**. Não diz se o dono é honesto. `loja-exemplo.com`, criado por um golpista, terá um certificado perfeitamente válido.

---

## 19.8 Onde as coisas quebram

Chaves previsíveis anulam qualquer algoritmo. Um gerador comum de números, feito para jogos e simulações, permite prever os próximos a partir dos anteriores. Em Python, use o módulo `secrets`, nunca `random`, para qualquer segredo.

O padrão se repete no capítulo inteiro. Ninguém quebrou o AES; repetiram o nonce, usaram ECB, sortearam mal a chave ou a deixaram no código. Daí as regras práticas:

- **Não invente** algoritmos nem protocolos.
- Use bibliotecas de alto nível, como libsodium ou Tink, que escolhem o modo e o nonce por você.
- Prefira AEAD.
- Guarde chaves fora do código e planeje como trocá-las.
- Lembre que codificar (Base64) não é cifrar.

E **senhas**? Têm um tratamento próprio, com hashes propositalmente **lentos**, que veremos no capítulo 26.

---

## Resumo

- A cifra simétrica é rápida; Diffie–Hellman combina a chave; a assinatura e o certificado dizem com quem.
- Cifrar não impede alterações. Use criptografia autenticada.
- Integridade contra um adversário exige um segredo: MAC ou assinatura.
- Um certificado prova o controle de um nome, não a honestidade do dono.
- Falhas de uso são muito mais comuns que quebras de algoritmo.

## Exercícios

1. Refaça a tabela de 19.4 com `a = 3` e `b = 4`. Qual é a chave comum?
2. Um site publica um programa e o SHA-256 dele na mesma página. Contra o que isso protege? O que mudaria com uma assinatura?
3. Ana quer enviar algo que só Bob leia e que ele tenha certeza de ser dela. Que chaves ela usa, e para quê?
4. Um colega cifrou os cartões dos clientes com AES-256 em modo ECB. Ele diz que "AES-256 é inquebrável". Explique o problema com um exemplo que envolva dois clientes.

<details><summary>Respostas</summary>

1. Carla envia 5³ mod 23 = 10; a loja, 5⁴ mod 23 = 4. Carla calcula 4³ mod 23 = 18; a loja, 10⁴ mod 23 = 18.
2. Contra corrupção acidental. Um invasor trocaria os dois. A assinatura exige a chave privada, que não está no servidor do site.
3. A pública de Bob para cifrar, e a privada dela para assinar.
4. Blocos iguais geram cifras iguais. Se Carla e Davi tiverem o mesmo dado em um bloco, quem vê o banco percebe a coincidência sem decifrar nada; e quem souber o dado de um descobre o do outro.
</details>

## A seguir

Você tem as ferramentas. Agora vamos ver do que elas nos defendem, começando por quem já está dentro da mesma rede Wi-Fi que você.

**Fontes:** Tanenbaum, §8.4–8.8; Kurose & Ross, §8.2–8.4; Forshaw, cap. 7; McDonald, cap. 13. ML-KEM (FIPS 203), a situação atual da revogação e as recomendações de algoritmos foram complementadas.

---

**Navegação:** ← [18. Fundamentos de segurança](18-fundamentos-de-seguranca.md) · [Índice](00-indice.md) · [20. Ataques à rede](20-ataques-a-rede.md) →
