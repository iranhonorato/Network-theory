# 12. DNS: os nomes da Internet

**Neste capítulo:** como `loja.exemplo` vira um endereço IP, e por que isso importa para a segurança.
**Pré-requisito:** [capítulo 11](11-congestionamento-filas-e-quic.md). O transporte está completo. Entramos na camada de aplicação pelo serviço que quase todas as outras usam primeiro.

---

## 12.1 Para que serve

- Pessoas lembram nomes; roteadores usam números.
- O **DNS** é um **banco de dados distribuído** e hierárquico, consultado normalmente por **UDP, porta 53**. Usa TCP para respostas grandes.

### Outras funções

- **Apelidos**: vários nomes para o mesmo servidor.
- **E-mail**: indica quem recebe as mensagens de um domínio.
- **Distribuição de carga**: um nome com vários IPs.

### Por que não um servidor único?

Seria um ponto único de falha, distante de muita gente, sobrecarregado e impossível de administrar.

---

## 12.2 A hierarquia

```
                 . (raiz)
          /         |        \
        com         br        org        ← TLD (domínio de topo)
         |          |
      exemplo     com.br                 ← domínios
         |
        www                              ← subdomínio
```

- **Raiz**: 13 identidades de servidor (A a M), replicadas em centenas de locais por *anycast* (capítulo 8).
- **TLD**: responsáveis por `.com`, `.br` etc. No Brasil, o **Registro.br**.
- **Autoritativo**: tem a resposta oficial de um domínio.
- **Resolvedor** (ou recursivo): faz o trabalho por você. Pode ser o do provedor ou um público, como `1.1.1.1`.

---

## 12.3 Uma consulta passo a passo

```
notebook → resolvedor: "IP de www.exemplo.com?"
   resolvedor → raiz:         "pergunte aos servidores de .com"
   resolvedor → .com:         "pergunte ao servidor de exemplo.com"
   resolvedor → autoritativo: "203.0.113.80"
resolvedor → notebook: "203.0.113.80"
```

- A consulta do notebook é **recursiva**: "me dê a resposta final".
- As do resolvedor são **iterativas**: "me diga a quem perguntar".

### Cache

- Cada resposta traz um **TTL** em segundos. (É diferente do TTL do IP.)
- Enquanto vale, ninguém repete a consulta.
- **Dica prática:** antes de mudar um servidor de endereço, reduza o TTL com antecedência.

---

## 12.4 Tipos de registro

| Tipo | Conteúdo | Exemplo |
|---|---|---|
| A | IPv4 | `203.0.113.80` |
| AAAA | IPv6 | `2001:db8::80` |
| CNAME | Apelido para outro nome | `www → loja.exemplo` |
| MX | Servidor de e-mail | `10 mail.loja.exemplo` |
| NS | Servidores autoritativos | `ns1.loja.exemplo` |
| TXT | Texto livre | Políticas de e-mail, verificações |
| PTR | Do IP para o nome | Consulta reversa |
| CAA | Quem pode emitir certificados | `0 issue "letsencrypt.org"` |

### Praticando

```bash
dig example.com A +short      # só a resposta
dig example.com MX            # servidores de e-mail
dig +trace example.com        # o caminho desde a raiz
```

---

## 12.5 Fragilidades

### Respostas sem prova de origem

- No DNS clássico, o resolvedor aceita a primeira resposta que **pareça** corresponder: mesmo identificador de 16 bits, mesma porta.
- **Envenenamento de cache**: o atacante responde antes do servidor real e o dado falso fica guardado para todos os usuários.
- O **ataque de Kaminsky** (2008) mostrou como envenenar um domínio inteiro.
- Correção parcial: **porta de origem aleatória**. O atacante precisa acertar o identificador **e** a porta. Detalhes no capítulo 20.

### Falta de privacidade

- Consultas em texto claro revelam quais sites você visita a quem estiver no caminho.

---

## 12.6 Defesas

| Mecanismo | Protege | Não protege |
|---|---|---|
| **DNSSEC** | Autenticidade e integridade (assinaturas) | Sigilo |
| **DoT** (DNS sobre TLS, porta 853) | Sigilo até o resolvedor | Contra o próprio resolvedor |
| **DoH** (DNS sobre HTTPS, porta 443) | Sigilo; mistura-se ao tráfego Web | Idem |

- DNSSEC e DoH/DoT **se complementam**.
- Com DoH, você troca quem vê suas consultas: do provedor para o operador do resolvedor.

### Cuidados de quem tem um domínio

- Ative autenticação em dois fatores no registrador. Quem controla a conta controla o site e o e-mail.
- **Subdomínio abandonado**: um CNAME que aponta para um serviço cancelado pode ser reivindicado por outra pessoa. Remova registros sem uso.
- Restrinja a **transferência de zona**, que entrega a lista completa de nomes.

---

## 12.7 E-mail: um cliente do DNS

1. O servidor da Ana consulta o **MX** do domínio de destino.
2. Entrega a mensagem por **SMTP**.
3. O destinatário a lê por **IMAP** ou pela Web.

O SMTP original aceita **qualquer remetente** declarado. Três registros TXT ajudam a corrigir isso:

- **SPF**: quais servidores podem enviar pelo domínio.
- **DKIM**: assinatura digital da mensagem.
- **DMARC**: o que fazer quando as verificações falham.

---

## Resumo

- O DNS traduz nomes por uma hierarquia: raiz, TLD, autoritativo.
- O cache dá velocidade e também amplia o efeito de uma resposta falsa.
- DNSSEC garante autenticidade; DoT e DoH garantem sigilo até o resolvedor.
- O DNS também sustenta a entrega e a autenticação do e-mail.

## Exercícios

1. Você mudou o IP do site e alguns visitantes ainda veem o antigo. Por quê?
2. Com DNSSEC, seu provedor ainda vê quais nomes você consulta?
3. Por que a porta aleatória dificulta o envenenamento?

<details><summary>Respostas</summary>

1. O registro antigo segue em cache até o TTL expirar.
2. Sim. DNSSEC assina, mas não cifra.
3. Aumenta muito o número de combinações: de cerca de 65 mil para bilhões.
</details>

**Fontes:** Kurose & Ross, §2.3–2.4; Tanenbaum, §7.1–7.2, §8.2.3 e §8.12.2. SPF, DKIM e DMARC foram complementados.

---

**Navegação:** ← [11. Congestionamento, filas e QUIC](11-congestionamento-filas-e-quic.md) · [Índice](00-indice.md) · [13. HTTP e a Web](13-http-e-a-web.md) →
