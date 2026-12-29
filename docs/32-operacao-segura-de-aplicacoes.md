# 32. Operação segura de aplicações

**Neste capítulo:** manter protegida uma aplicação que já está no ar.
**Pré-requisito:** [capítulo 31](31-engenharia-de-seguranca.md). O código foi revisado e publicado. Um servidor mal configurado ainda pode pôr tudo a perder.

---

## 32.1 Configuração

O programa é tão seguro quanto a sua configuração. Robôs procuram instalações com os valores padrão.

- [ ] Senhas de fábrica trocadas
- [ ] Listagem de diretórios desligada
- [ ] Modo de depuração desligado em produção
- [ ] Páginas de exemplo e funções sem uso removidas
- [ ] Métodos HTTP desnecessários desligados
- [ ] Painéis administrativos fora da Internet ou atrás de VPN e MFA
- [ ] Bancos e caches sem acesso público
- [ ] `.git`, `.env` e backups fora da pasta pública
- [ ] Ambientes de teste protegidos e **sem dados reais**
- [ ] Armazenamento em nuvem privado por padrão

### Mantenha assim

- Descreva a configuração em arquivos versionados e aplique-a por automação.
- Compare de tempos em tempos o que **está** no ar com o que **deveria** estar. Ajustes manuais de emergência costumam ficar esquecidos.

---

## 32.2 Vazamento de informação

| Fonte | Revela | Correção |
|---|---|---|
| `Server`, `X-Powered-By` | Tecnologia e versão | Remover |
| Pilha de erro | Código, caminhos, consultas | Mensagem genérica com código de referência |
| Comentários no HTML e *source maps* | Lógica interna | Remover na publicação |
| Mensagens diferentes | Contas existentes | Unificar (capítulo 26) |

```
Usuário vê:    "Algo deu errado. Código: 7F3A."
Registro tem:  7F3A → pilha completa, usuário, horário
```

- Erros inesperados merecem atenção: muitas vezes são alguém **testando** a aplicação.
- Esconder detalhes **atrasa** o atacante. Não substitui a correção das falhas.

---

## 32.3 Arquitetura em camadas

```
Internet → CDN/WAF → proxy reverso → aplicação → banco
                                              ↘ cache, filas
```

Bem feita, ela **limita o estrago**: tomar uma camada não entrega as outras. Três regras:

### 1. Minimize a confiança

- O erro comum é o banco confiar cegamente na aplicação. Com uma única conta que pode tudo, uma injeção de SQL alcança **todos** os dados.
- Dê contas diferentes a tarefas diferentes: leitura para visitantes, escrita só onde for preciso.

### 2. Separe

- O banco aceita conexões **só** da aplicação, na porta do banco.
- Uma camada não lê os arquivos da outra.
- Em ambientes compartilhados, isole clientes. Confira o cliente em **toda** consulta.

### 3. Defenda em profundidade

- Atualize e reforce **todas** as máquinas, não só a exposta.
- Restrinja a **saída** do servidor. Logo após invadir, muitos atacantes abrem uma conexão para fora ou varrem a DMZ.
- Dados cifrados em disco protegem contra o roubo do disco ou do backup. **Não** protegem contra um pedido que a aplicação aceita como legítimo: ela mesma decifra e entrega.
- **WAF** ganha tempo até a correção. Não é a correção: ele é genérico e não entende a lógica da sua aplicação.

---

## 32.4 Observar a aplicação

| Atividade | Pergunta | Exemplo |
|---|---|---|
| **Registros** | O que aconteceu? | Cada pedido, com horário, URL e código de resposta |
| **Métricas** | Está normal? | Tempo de resposta do servidor e do banco |
| **Relato de erros** | O que quebrou? | Exceções agrupadas, com contagem |

Além da saúde, vigie sinais de abuso:

- respostas 403 e 404 em sequência da mesma sessão;
- falhas de validação em campos que o usuário comum não altera;
- exportações ou consultas muito acima do normal.

Envie esses eventos ao sistema central do capítulo 24.

---

## 32.5 Continuar no ar

- **Limites** em tudo: taxa, tamanho, tempo, quantidade.
- **CDN, cache e filas** absorvem picos, legítimos ou não.
- **Degrade com elegância**: se a recomendação de produtos falhar, a compra continua.
- **Backup** automático, com restauração testada (capítulo 24).
- Certificados e domínios com renovação automática e aviso de vencimento.

---

## 32.6 Rotina

| Quando | O quê |
|---|---|
| **Sempre** | Alertas, renovação automática, backup |
| **A cada publicação** | Teste rápido, comparação de erros antes e depois |
| **Semanal** | Novos avisos de vulnerabilidade |
| **Mensal** | Atualizações, contas e acessos sem uso |
| **Semestral** | Restauração completa, exercício de incidente, troca de segredos |

As frequências são um ponto de partida. Ajuste-as ao seu risco.

---

## Resumo

- Configuração padrão é um convite. Automatize e verifique a sua.
- Camadas só ajudam se cada uma desconfiar da outra e tiver credencial própria.
- Cifrar dados não protege contra um pedido aceito pela aplicação.
- Registros, métricas e erros mostram problemas antes dos clientes.

## Exercícios

1. O WAF bloqueou um ataque de SQL. A falha está corrigida?
2. Aplicação e banco rodam na mesma máquina, com o mesmo usuário. O que se perde?
3. O banco é cifrado em disco. Um atacante usa um IDOR para ler pedidos. A cifra ajuda?

<details><summary>Respostas</summary>

1. Não. Outra variação pode passar. Corrija a consulta.
2. O isolamento. Uma falha na aplicação alcança os arquivos do banco, e vice-versa.
3. Não. A aplicação decifra os dados antes de responder. A correção é conferir o dono.
</details>

**Fontes:** Stuttard & Pinto, cap. 15 (vazamento de informação), cap. 17 (arquitetura em camadas) e cap. 18 (configuração do servidor); McDonald, cap. 5 (observação após a publicação), cap. 12 (vazamento), cap. 14 (configuração) e cap. 17 (picos de tráfego). A rotina e o controle de desvios de configuração foram complementados.

---

**Navegação:** ← [31. Engenharia de segurança](31-engenharia-de-seguranca.md) · [Índice](00-indice.md) · [33. Gestão de vulnerabilidades e resposta a incidentes](33-gestao-de-vulnerabilidades.md) →
