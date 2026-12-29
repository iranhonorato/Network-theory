# 31. Engenharia de segurança

**Neste capítulo:** colocar a segurança **dentro** do desenvolvimento, em vez de deixá-la para o fim.
**Pré-requisito:** [capítulo 30](30-vulnerabilidades-de-software.md). Você conhece as falhas e suas correções. Agora o objetivo é um processo em que elas apareçam cedo ou nem apareçam.

---

## 31.1 O ciclo de desenvolvimento seguro

Muitas falhas não vêm de falta de conhecimento, e sim de **falta de atenção sob prazo**. Um processo claro compensa isso.

| Fase | Prática de segurança |
|---|---|
| **1. Projeto** | Requisitos e modelagem de ameaças (capítulos 18 e 35) |
| **2. Código** | Controle de versão, padrões seguros, revisão por outra pessoa |
| **3. Teste** | Testes automáticos, matriz de autorização, fuzzing, ambiente isolado |
| **4. Publicação** | Confiável, reproduzível e reversível |
| **5. Operação** | Registros, métricas, erros, teste de invasão |

Quanto mais cedo a falha é achada, mais barata é a correção.

### Uma esteira de exemplo

```
commit → testes → análise estática → dependências → segredos → revisão → publicação
```

- Bloqueie a publicação só para achados **graves e confiáveis**. Se tudo bloqueia, a equipe aprende a contornar.

---

## 31.2 Revisão de código

- **Quatro olhos**: ninguém publica sozinho. Quem não escreveu enxerga o que o autor supôs.
- Revisar leva tempo; reserve-o. Aprovar sem ler é pior que não ter revisão, porque dá falsa confiança.

### Três formas de procurar falhas

1. **Seguir o dado externo**, da entrada até o uso perigoso.
2. **Buscar assinaturas**: trechos que costumam indicar problema.
3. **Ler linha a linha** o que é crítico: autenticação, sessão, autorização, validação e código nativo.

```bash
grep -rnE 'innerHTML|dangerouslySetInnerHTML|\|safe' src/       # XSS
grep -rnE 'execute\(.*(\+|%|f")' --include='*.py' src/          # SQL montado com texto
grep -rnE 'shell=True|os\.system|verify=False' --include='*.py' src/
```

Cada resultado é uma **suspeita**, não uma falha. Confirme lendo o contexto.

### Caixa-branca e caixa-preta

| | Caixa-branca (com o código) | Caixa-preta (por fora) |
|---|---|---|
| Acha com facilidade | Senha embutida, lógica escondida | Problemas repetidos em muitos campos |
| Tem dificuldade | Saber se outra camada já protege | Ver o que não dá sinal externo |

**Combine**: achou no código, confirme no sistema em execução. Viu algo estranho no sistema, procure a causa no código.

### Perguntas do revisor

- [ ] Quem pode chamar isto, e onde a permissão é conferida?
- [ ] De onde vem cada dado, e para onde vai?
- [ ] O que acontece em caso de **erro**?
- [ ] Há limite de tamanho, quantidade e tempo?
- [ ] O registro ajuda sem expor segredos?
- [ ] Existe teste para o caso **negado**?

---

## 31.3 Testes e ambientes

- Escreva um teste para cada falha corrigida, **antes** de corrigir. Ela não volta sem ser notada.
- Teste regras de segurança: "o Bob não vê o pedido da Ana".
- 100% de cobertura não prova ausência de falhas: executar uma linha não é testar todos os cenários.

### Ambiente de teste

- Parecido com a produção, para o teste valer.
- **Isolado** dela na rede, para não servir de ponte.
- **Sem dados reais**. Cópias de produção mal limpas já causaram vazamentos conhecidos.

---

## 31.4 Publicação

Uma boa publicação é:

- **Confiável**: você sabe exatamente qual código, dependência e configuração foi ao ar. *Checksums* conferem os arquivos.
- **Reproduzível**: um script repete os passos. Vinte e quatro passos manuais produzem erros.
- **Reversível**: voltar à versão anterior é rápido e completo. Uma volta parcial pode ressuscitar uma configuração insegura.

Isso é também uma defesa: sem publicação rápida, uma correção urgente demora dias.

- A esteira de publicação tem acesso à produção. Proteja-a como um **administrador**: MFA, menor privilégio e registros.

---

## 31.5 Dependências

A maior parte do código de uma aplicação **não foi escrita por você**.

### Riscos

- Falha conhecida em biblioteca desatualizada. Exemplo: **Log4Shell** (2021).
- Pacote malicioso ou com nome parecido ao verdadeiro (*typosquatting*).
- Conta de um mantenedor invadida.

### Práticas

- **Saiba o que usa**: lista de dependências, inclusive as indiretas e o sistema operacional (**SBOM**).
- **Trave versões** com arquivo de *lock*, guardado no controle de versão.
- **Alertas automáticos**: `npm audit`, `pip-audit`, Dependabot.
- **Consiga atualizar rápido**, fora do calendário normal. Uma correção publicada também avisa os atacantes.
- **Menos é mais**: cada dependência aumenta a superfície.
- Scripts de outros domínios: use **SRI**, que confere o hash do arquivo.

```bash
openssl dgst -sha384 -binary lib.js | openssl base64 -A
```

```html
<script src="https://cdn.exemplo/lib.js"
        integrity="sha384-..." crossorigin="anonymous"></script>
```

Nem todo alerta tem a mesma urgência. O capítulo 33 mostra como priorizar.

---

## 31.6 Segredos

- Separe **configuração** de **código**. Senhas e chaves nunca vão ao repositório: o histórico do Git **guarda** o que foi apagado.
- Use um **gerenciador de segredos**. Variáveis de ambiente com acesso restrito são um mínimo aceitável, mas podem vazar em relatórios de erro.
- Um segredo por aplicação e por ambiente. Assim, um vazamento não derruba tudo.
- Prefira credenciais **temporárias** às permanentes.
- Ensaie a **troca**. Um segredo que ninguém sabe trocar vira refém.
- Ative um verificador de segredos no repositório e antes do commit.

**Vazou?** Nesta ordem:

1. **Revogue e troque** a chave.
2. Procure uso indevido nos registros.
3. Só depois limpe o histórico. Apagar o commit não basta.

---

## 31.7 APIs

Muitas aplicações são apenas uma tela sobre uma API. O atacante **pula a tela** e fala direto com ela.

- A API pode ter funções e validações **diferentes** das do site. Teste-a separadamente.

| Risco | Exemplo | Defesa |
|---|---|---|
| **Objeto alheio** (BOLA, o IDOR das APIs) | `GET /api/pedidos/1002` | Conferir o dono em cada objeto |
| **Função alheia** | Cliente chama `DELETE /api/produtos/7` | Conferir o papel em cada operação |
| **Dados demais** | A resposta traz CPF e a tela o esconde | Devolver só os campos necessários |
| **Atribuição em massa** | `"admin": true` no JSON | Lista de campos permitidos |
| **Consumo sem limite** | `?limite=1000000` | Paginação com teto, limite de taxa, tempo máximo |
| **Versões esquecidas** | `/api/v1` sem as correções da v2 | Inventário e desativação |
| **Confiança em terceiros** | Gravar sem validar a resposta de um parceiro | Tratar como entrada externa |

### Um contrato explícito

```python
PERMITIDOS = {"nome": str, "telefone": str}

def validar(dados):
    if not isinstance(dados, dict):
        raise ValueError("esperado um objeto")
    extras = dados.keys() - PERMITIDOS.keys()
    if extras:
        raise ValueError(f"campos não aceitos: {sorted(extras)}")
    for campo, valor in dados.items():
        if not isinstance(valor, PERMITIDOS[campo]) or len(valor) > 100:
            raise ValueError(f"valor inválido em {campo}")
    return dados

print(validar({"nome": "Ana"}))           # {'nome': 'Ana'}
try:
    validar({"nome": "Ana", "admin": True})
except ValueError as erro:
    print(erro)                           # campos não aceitos: ['admin']
```

### Webhooks

- Qualquer um pode chamar a URL. Verifique a **assinatura HMAC** (capítulo 19) e o horário, para evitar repetição.
- Trate o mesmo evento recebido duas vezes sem repetir o efeito.

---

## Resumo

- Segurança entra em todas as fases, do projeto à operação.
- Revisão eficaz segue o dado, busca assinaturas e lê com calma o que é crítico.
- Publicação confiável, reproduzível e reversível permite corrigir rápido.
- Dependências e segredos precisam de inventário e troca ensaiada.
- Em APIs, confira a permissão por **objeto** e por **função**.

## Exercícios

1. Uma chave de API foi enviada ao Git por engano e o commit foi apagado. Está resolvido?
2. A tela de perfil não mostra o CPF, mas ele vem no JSON. Há falha?
3. A revisão achou SQL montado com texto. Um colega diz que "o valor é validado antes". O que fazer?

<details><summary>Respostas</summary>

1. Não. Revogue e troque a chave; ela pode ter sido copiada.
2. Sim. Qualquer um lê a resposta da API. Remova o campo no servidor.
3. Confirmar no sistema de teste e, mesmo que a validação funcione hoje, trocar por consulta parametrizada: a proteção deixa de depender de outro trecho.
</details>

**Fontes:** McDonald, cap. 5 (ciclo de desenvolvimento, quatro olhos, testes, publicação) e cap. 14 (dependências, SRI, configuração); Stuttard & Pinto, cap. 19 (revisão de código) e caps. 3 e 10 (serviços Web). SBOM, gestão moderna de segredos e a tabela de APIs, baseada no OWASP API Security Top 10, foram complementados.

---

**Navegação:** ← [30. Vulnerabilidades de software](30-vulnerabilidades-de-software.md) · [Índice](00-indice.md) · [32. Operação segura de aplicações](32-operacao-segura-de-aplicacoes.md) →
