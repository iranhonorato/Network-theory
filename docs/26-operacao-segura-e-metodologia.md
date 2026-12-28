# 26. Operação segura e metodologia

**Neste capítulo:** juntar tudo em um modo de trabalhar. Aqui o livro se fecha.
**Pré-requisito:** [capítulo 25](25-vulnerabilidades-de-software.md) e, na prática, todos os anteriores.

---

## 26.1 Código de terceiros

A maior parte do código de uma aplicação **não foi escrita por você**.

### Riscos

- Falha conhecida em biblioteca desatualizada. Exemplo: **Log4Shell** (2021).
- Pacote malicioso ou com nome parecido ao verdadeiro (*typosquatting*).
- Conta de um mantenedor invadida.

### Práticas

- **Saiba o que usa**: lista de dependências, inclusive as indiretas (**SBOM**).
- **Trave versões** com arquivo de *lock*.
- **Alertas automáticos**: `npm audit`, `pip-audit`, Dependabot.
- **Consiga atualizar rápido**. Uma correção publicada também avisa os atacantes.
- **Menos é mais**: cada dependência aumenta a superfície.
- Scripts de outros domínios: use **SRI**, que confere o hash do arquivo.

```html
<script src="https://cdn.exemplo/lib.js"
        integrity="sha384-..." crossorigin="anonymous"></script>
```

---

## 26.2 Configuração

- [ ] Senhas de fábrica trocadas
- [ ] Listagem de diretórios desligada
- [ ] Modo de depuração desligado em produção
- [ ] Painéis administrativos fora da Internet ou atrás de VPN e MFA
- [ ] Bancos e caches sem acesso público
- [ ] `.git`, `.env` e backups fora da pasta pública
- [ ] Ambientes de teste protegidos e **sem dados reais**
- [ ] Armazenamento em nuvem privado por padrão

### Segredos

- Nunca no código nem no repositório. O histórico do Git **guarda** o que foi apagado.
- Use um cofre de segredos ou variáveis de ambiente com acesso restrito.
- **Vazou?** Troque a chave imediatamente. Apagar o commit não basta.

### Webhooks

- Qualquer um pode chamar a URL. Verifique a **assinatura HMAC** (capítulo 17) e o horário, para evitar repetição.

---

## 26.3 Vazamento de informação

| Fonte | Revela | Correção |
|---|---|---|
| `Server`, `X-Powered-By` | Tecnologia e versão | Remover |
| Pilha de erro | Código, caminhos, consultas | Mensagem genérica com código de referência |
| Comentários no HTML e *source maps* | Lógica interna | Remover na publicação |
| Mensagens diferentes | Contas existentes | Unificar (capítulo 21) |

```
Usuário vê:    "Algo deu errado. Código: 7F3A."
Registro tem:  7F3A → pilha completa, usuário, horário
```

Isso **atrasa** o atacante. Não substitui a correção das falhas.

---

## 26.4 Arquitetura em camadas

```
Internet → CDN/WAF → proxy reverso → aplicação → banco
                                              ↘ cache, filas
```

- Cada camada **desconfia** da anterior e tem a própria credencial.
- O banco aceita conexões **só** da aplicação.
- Em ambientes compartilhados, isole clientes. Confira o cliente em **toda** consulta.
- **WAF** ganha tempo até a correção. Não é a correção.

---

## 26.5 Segurança no ciclo de desenvolvimento

| Fase | Prática |
|---|---|
| **Projeto** | Modelagem de ameaças (capítulo 15) |
| **Código** | Padrões seguros, revisão por outra pessoa |
| **Construção** | Análise estática, dependências, busca de segredos |
| **Teste** | Matriz de autorização, fuzzing, testes dinâmicos |
| **Publicação** | Automatizada, repetível, com retorno fácil |
| **Operação** | Registros, alertas, atualizações, teste de invasão |

Quanto mais cedo a falha é achada, mais barata é a correção.

---

## 26.6 Metodologia de avaliação

Um roteiro para testar **a sua própria** aplicação ou uma com autorização escrita.

### Antes

- Escopo, datas, contatos de emergência e o que é **proibido** (por exemplo, DoS).

### Passos

1. **Mapear** conteúdo, funções e tecnologias (cap. 20).
2. **Controles no cliente**: alterar campos ocultos e pular validações (cap. 20).
3. **Autenticação**: enumeração, limites, recuperação (cap. 21).
4. **Sessão**: aleatoriedade, fixação, encerramento (cap. 21).
5. **Autorização**: repetir pedidos de um usuário com a sessão de outro (cap. 22).
6. **Lógica**: ordem, repetição, valores extremos, concorrência (cap. 22).
7. **Entradas**: SQL, comandos, caminhos, XML, SSRF (cap. 23).
8. **Usuário**: XSS, CSRF, clickjacking, cabeçalhos (cap. 24).
9. **Infraestrutura**: portas, TLS, versões, configuração (caps. 16, 18, 26).
10. **Relatar**.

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

## 26.7 Prioridades: por onde começar

### Em casa

1. Atualizações automáticas.
2. Gerenciador de senhas e MFA, primeiro no **e-mail**, que recupera todas as outras contas.
3. Backup testado, com uma cópia desconectada.
4. Roteador atualizado, com senha própria e rede de visitantes.

### Em uma aplicação pequena

1. Framework atual, com proteções padrão ligadas.
2. Consultas parametrizadas e codificação de saída.
3. Autorização central, negando por padrão, com testes.
4. HTTPS, HSTS e cookies bem configurados.
5. Dependências monitoradas.
6. Registros, alertas e backups testados.

Esses itens simples evitam a maioria dos incidentes comuns.

---

## 26.8 Ideias para levar do livro

1. **Camadas** dividem problemas. Diagnostique na ordem delas.
2. **Meça antes de mudar.** O gargalo raramente está onde se imagina.
3. **Protocolos confiam por padrão.** A segurança precisa ser acrescentada.
4. **Toda entrada é suspeita**, seja um pacote, um campo ou um nome de arquivo.
5. **Separe dados de comandos.**
6. **Negue por padrão; conceda o mínimo.**
7. **Nenhuma defesa basta sozinha.**
8. **Simplicidade é segurança.**

---

## 26.9 Projeto final

Monte um laboratório isolado, em máquinas virtuais, e aplique o livro inteiro:

1. Duas redes separadas por um firewall Linux: "externa" e "interna" (caps. 6, 19).
2. Um servidor Web com HTTPS e certificado de uma AC sua (caps. 17, 18).
3. O OWASP Juice Shop na rede interna, atrás de um proxy reverso (cap. 11).
4. Capture e explique cada pacote do primeiro acesso (caps. 12, 13).
5. Ache três falhas de classes diferentes, relate no modelo de 26.6 e proponha correções (caps. 20–24).
6. Gere alertas para suas próprias tentativas (cap. 19).

Se você conseguir **explicar** cada passo a outra pessoa, o livro cumpriu seu papel.

---

## Resumo

- Segurança é processo: dependências, configuração, segredos, registros.
- Testar com método evita esquecer áreas inteiras.
- Medidas simples, bem mantidas, evitam a maior parte dos problemas.

## Exercícios

1. Uma chave de API foi enviada ao Git por engano e o commit foi apagado. Está resolvido?
2. Por que proteger o e-mail primeiro?
3. O WAF bloqueou um ataque de SQL. A falha está corrigida?

<details><summary>Respostas</summary>

1. Não. Revogue e troque a chave; ela pode ter sido copiada.
2. Porque ele recebe os links de recuperação das outras contas.
3. Não. Outra variação pode passar. Corrija a consulta.
</details>

**Fontes:** McDonald, caps. 5, 12, 14, 16 e 18; Stuttard & Pinto, caps. 15, 17, 18 e 21. SBOM, SRI e exemplos recentes foram complementados.

---

**Navegação:** ← [25. Vulnerabilidades de software](25-vulnerabilidades-de-software.md) · [Índice](00-indice.md) · [Glossário](99-glossario.md) →
