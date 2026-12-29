# 33. Gestão de vulnerabilidades e resposta a incidentes

**Neste capítulo:** achar falhas com método, decidir o que corrigir primeiro e agir quando uma delas foi explorada.
**Pré-requisito:** [capítulo 32](32-operacao-segura-de-aplicacoes.md). A aplicação está no ar e observada. Novas falhas vão aparecer; a diferença está em como você lida com elas.

---

## 33.1 O ciclo

```
inventariar → descobrir → priorizar → corrigir → verificar → aprender
```

- Comece pelo **inventário**. Não se corrige o que não se sabe que existe.
- Cada item precisa de um **dono**.

### Fontes de descoberta

| Fonte | Encontra bem | Costuma perder |
|---|---|---|
| Verificador de dependências | Falhas conhecidas (CVE) | Falhas do seu código |
| Scanner de rede ou Web | Configuração, versões antigas | Lógica e autorização |
| Revisão de código | Causa raiz | Problemas de ambiente |
| Teste de invasão | Falhas combinadas | O que ficou fora do escopo |
| Pesquisadores externos | O inesperado | — |
| Incidentes | O que já doeu | — |

---

## 33.2 Metodologia de avaliação

Um roteiro para testar **a sua própria** aplicação ou uma com autorização escrita.

### Antes

- Escopo, datas, contatos de emergência e o que é **proibido** (por exemplo, DoS).

### Passos

1. **Mapear** conteúdo, funções e tecnologias (cap. 25).
2. **Controles no cliente**: alterar campos ocultos e pular validações (cap. 25).
3. **Autenticação**: enumeração, limites, recuperação (cap. 26).
4. **Sessão**: aleatoriedade, fixação, encerramento (cap. 26).
5. **Autorização**: repetir pedidos de um usuário com a sessão de outro (cap. 27).
6. **Lógica**: ordem, repetição, valores extremos, concorrência (cap. 27).
7. **Entradas**: SQL, comandos, caminhos, XML, SSRF (caps. 27 e 28).
8. **Navegador**: XSS, CSRF, clickjacking, cabeçalhos (cap. 29).
9. **APIs**: objetos, funções, limites e versões antigas (cap. 31).
10. **Infraestrutura**: portas, TLS, versões, configuração, isolamento entre clientes (caps. 20, 21 e 32).
11. **Relatar**.

Os passos se alimentam: uma informação obtida no passo 8 pode reabrir o 3.

### Um bom relato de falha

```
Título:      Usuário acessa pedidos de outros clientes (IDOR)
Gravidade:   Alta. Expõe nome e endereço de todos os clientes
Onde:        GET /pedidos/{id}
Passos:      1. Entrar como Ana. 2. Abrir /pedidos/1002, que é do Bob.
Esperado:    404
Obtido:      200, com os dados do Bob
Correção:    Filtrar pelo usuário da sessão na consulta
```

Um relato assim permite **reproduzir, priorizar e corrigir**.

---

## 33.3 Priorizar

Nem todo aviso merece a mesma pressa. Muitas vezes, algo no seu ambiente já reduz o risco. Mas a decisão deve ser **avaliada**, não esquecida.

| Pergunta | Fonte |
|---|---|
| Qual a gravidade técnica? | **CVSS**, nota de 0 a 10 |
| Já está sendo explorada? | **KEV**, catálogo de falhas com exploração confirmada |
| Qual a chance de vir a ser? | **EPSS**, uma probabilidade |
| Está **exposta** no meu caso? | Seu inventário |
| O que se perde? | O valor do ativo |

### Exemplo

| Falha | CVSS | Explorada? | Onde está | Prioridade |
|---|---|---|---|---|
| A | 9,8 | Não | Servidor de testes isolado, sem dados | 3ª |
| B | 7,5 | **Sim** | VPN exposta à Internet | **1ª** |
| C | 6,5 | Não | IDOR na loja, dados de clientes | 2ª |

A maior nota ficou por último. **CVSS mede gravidade, não risco.**

### Prazos

Defina antes, por exemplo: explorada e exposta, 48 horas; alta, 15 dias; média, 60 dias. O valor exato depende da sua realidade. O importante é ter um prazo, medir e tratar atraso como **exceção registrada**, com dono e data.

---

## 33.4 Corrigir e verificar

1. **Conter**, se preciso: desligar a função, regra no WAF, bloquear a porta. É temporário, então marque a data de revisão.
2. **Corrigir a causa**. Procure o **mesmo erro** em outros lugares: quem errou uma vez costuma ter repetido o padrão.
3. **Testar**: um teste automático que falhava agora passa, e o resto continua funcionando.
4. **Publicar** pelo processo normal, só que mais rápido.
5. **Verificar** em produção, repetindo os passos do relato.
6. **Olhar para trás**: os registros mostram uso da falha **antes** da correção? Se sim, vá para 33.6.

O passo 6 é o mais esquecido. Corrigir fecha a porta; não diz se alguém entrou.

---

## 33.5 Receber relatos de fora

- Publique um contato. O arquivo `/.well-known/security.txt` é o lugar padrão.

```
Contact: mailto:seguranca@loja.exemplo
Expires: 2027-12-31T23:59:59Z
Preferred-Languages: pt, en
```

- Responda logo, mesmo que só para confirmar o recebimento.
- Diga o que é permitido testar e combine o prazo de divulgação.
- Não ameace quem relata de boa-fé: o próximo publicará sem avisar você.

---

## 33.6 Quando a falha foi explorada

O capítulo 24 traz o processo geral. Em uma aplicação, há particularidades:

| Fase | Na aplicação |
|---|---|
| **Identificação** | Quais contas, objetos e registros foram acessados pela falha? |
| **Contenção** | Desligar a função, encerrar sessões, revogar tokens e chaves |
| **Erradicação** | Corrigir o código **e** procurar o que foi deixado: contas novas, arquivos enviados, tarefas agendadas |
| **Recuperação** | Publicar de uma origem confiável, conferir dados alterados |
| **Lições** | Por que o processo deixou passar? O que teria avisado antes? |

### Exemplo: o IDOR do relato

1. Buscar nos registros sessões que acessaram pedidos de **outros** donos.
2. Encontrada uma sessão com 4.000 pedidos em uma hora, guardar a evidência e encerrá-la.
3. Corrigir a consulta e revisar as demais rotas com `{id}`.
4. Listar os clientes afetados e avaliar a comunicação à ANPD e aos titulares.
5. Criar um alerta: muitos 404 em objetos, na mesma sessão. A correção transforma novas tentativas nesse sinal.

### Análise sem culpados

- Pergunte "o que tornou o erro possível?", não "quem errou?".
- Termine com poucas ações, cada uma com dono e prazo.

---

## Resumo

- Vulnerabilidades se gerenciam em ciclo, a partir de um inventário.
- Testar com método evita esquecer áreas inteiras.
- Risco combina gravidade, exploração, exposição e valor do ativo.
- Depois de corrigir, verifique se a falha já foi usada.

## Exercícios

1. Um scanner aponta 400 falhas "críticas". Por onde começar?
2. A correção foi publicada. Por que ainda ler os registros antigos?
3. Uma regra no WAF bloqueou a exploração há oito meses, e nada mais foi feito. Qual é o problema?

<details><summary>Respostas</summary>

1. Pelas exploradas ativamente em sistemas expostos ou com dados valiosos. Agrupe também por causa: uma única atualização pode resolver dezenas.
2. Para saber se houve acesso antes da correção. Se houve, é um incidente.
3. A contenção virou permanente. A causa continua lá, e uma variação pode passar pelo WAF. Falta dono e prazo.
</details>

**Fontes:** Stuttard & Pinto, cap. 21 (metodologia) e cap. 18 (atualização e contenção); McDonald, cap. 5 (testes de invasão e correção de falhas) e cap. 14 (avisos e priorização). CVSS, KEV, EPSS, `security.txt` (RFC 9116) e o fluxo de incidentes foram complementados.

---

**Navegação:** ← [32. Operação segura de aplicações](32-operacao-segura-de-aplicacoes.md) · [Índice](00-indice.md) · [34. Nuvem e redes híbridas](34-nuvem-e-redes-hibridas.md) →
