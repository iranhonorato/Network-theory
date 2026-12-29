# 35. Arquitetura e risco

**Neste capítulo:** decidir, com recursos limitados, o que proteger primeiro e como resistir a falhas. Aqui o livro se fecha.
**Pré-requisito:** [capítulo 34](34-nuvem-e-redes-hibridas.md) e, na prática, todos os anteriores.

---

## 35.1 De "é seguro?" para "é seguro o bastante?"

- Ninguém consegue provar que tratou de **todas** as questões de segurança. O que se faz é aplicar princípios de forma consistente e reduzir o risco até um nível aceitável.
- Quanto mais alta a responsabilidade, menos perguntas têm uma única resposta certa. O trabalho passa a ser **comparar opções e explicar a escolha**.

Três perguntas para qualquer proposta:

1. Qual risco ela reduz, e quanto?
2. O que ela custa em dinheiro, tempo, complexidade e incômodo?
3. Quem decide e quem assume o que sobrar?

---

## 35.2 Modelagem de ameaças na prática

O capítulo 18 apresentou as quatro perguntas e o STRIDE. Vamos aplicá-los à nova função da loja: **pagamento com aviso do banco por webhook**.

### 1. O que estamos construindo?

```
navegador ║ aplicação ║ API do banco
              ║   ^
              ║   ╚═══ webhook "pagamento confirmado"
            banco de dados
```

As linhas duplas são **fronteiras de confiança**.

### 2. O que pode dar errado?

| # | STRIDE | Ameaça |
|---|---|---|
| A1 | S | Alguém envia um webhook falso e recebe sem pagar |
| A2 | T | O cliente altera o valor no navegador |
| A3 | R | O cliente nega a compra, e não há registro |
| A4 | I | O registro guarda dados do cartão |
| A5 | D | A API do banco fica fora do ar e trava a loja |
| A6 | E | A conta do atendente emite reembolsos |

### 3. O que faremos?

| # | Medida | Tipo |
|---|---|---|
| A1 | Assinatura HMAC, horário e consulta de confirmação ao banco | Reduzir |
| A2 | Valor calculado no servidor | Eliminar |
| A3 | Registro de auditoria só com acréscimo | Reduzir |
| A4 | Cartão tratado só na página do banco | Evitar |
| A5 | Tempo limite, fila e nova tentativa | Reduzir |
| A6 | Papel próprio e dupla autorização acima de um valor | Reduzir |

### 4. Fizemos um bom trabalho?

- Cada medida virou tarefa **e teste**?
- Reveja quando o desenho mudar: nova integração, novo tipo de dado, nova exposição.

Faça em uma hora, com quem constrói e quem opera. Um modelo simples e atual vale mais que um completo e esquecido.

---

## 35.3 Priorizar riscos

### Matriz simples

| | Impacto baixo | Impacto médio | Impacto alto |
|---|---|---|---|
| **Provável** | Médio | Alto | **Crítico** |
| **Possível** | Baixo | Médio | Alto |
| **Raro** | Baixo | Baixo | Médio |

Útil para conversar, mas subjetiva. Escreva o que "provável" e "alto" significam para vocês.

### Estimativa em dinheiro

> perda anual esperada = frequência por ano × custo por ocorrência

| | Sem medida | Com medida |
|---|---|---|
| Ransomware: frequência | 0,2 (uma vez a cada 5 anos) | 0,1 |
| Custo por ocorrência | R$ 500.000 | R$ 100.000 (backup testado) |
| **Perda anual esperada** | **R$ 100.000** | **R$ 10.000** |

- Reduz R$ 90.000 por ano. Se a medida custa R$ 30.000 por ano, compensa.
- Os números são **estimativas**. Use faixas e deixe claras as suposições.
- A média esconde o desastre: um evento raro que **fecha a empresa** merece atenção mesmo com perda anual pequena.

### Registro de riscos

| Risco | Dono | Decisão | Risco residual | Revisão |
|---|---|---|---|---|
| Webhook falso | Líder de pagamentos | Reduzir | Baixo | Março |
| Sistema antigo sem suporte | Diretoria | Aceitar até a troca | **Alto** | Todo mês |

- **Risco residual** é o que sobra depois da medida.
- Quem aceita deve ter **autoridade** para isso, e a aceitação deve ter **data**.

---

## 35.4 Resiliência

Suponha que algo **vai** falhar. O que continua funcionando?

### Contas de disponibilidade

- **Em série**, tudo precisa funcionar. Três partes de 99,9%:

  0,999 × 0,999 × 0,999 ≈ **99,7%**

- **Em paralelo**, basta uma. Duas partes de 99%:

  1 − (0,01 × 0,01) = **99,99%**

- A segunda conta só vale se as falhas forem **independentes**. Duas máquinas na mesma tomada não são redundância. Nem duas cópias com a mesma falha de software.

| Meta | Fora do ar em 30 dias |
|---|---|
| 99% | 7,2 horas |
| 99,9% | 43 minutos |
| 99,99% | 4,3 minutos |

Cada "9" a mais costuma custar bem mais que o anterior. Pergunte se o negócio precisa dele.

### Recuperação

- **RTO**: quanto tempo posso ficar parado?
- **RPO**: quantos dados posso perder? Backup diário significa perder até um dia.

### Projetar para falhar bem

| Padrão | Para quê |
|---|---|
| **Tempo limite** | Não esperar para sempre |
| **Nova tentativa com recuo e sorteio** | Não derrubar quem está voltando. É a ideia do recuo exponencial da Ethernet (capítulo 4) |
| **Disjuntor** (*circuit breaker*) | Parar de chamar quem está falhando |
| **Fila** | Absorver picos |
| **Compartimentos** | Um cliente ou uma zona com problema não afeta os demais |
| **Degradação** | Manter o essencial |

- **Falhar aberto ou fechado?** Se o serviço de **autorização** cair, negue. Se cair o de recomendações, siga sem ele.
- Ensaie: desligue uma peça em horário controlado e observe.

---

## 35.5 Trade-offs de arquitetura

| Escolha | Ganha | Paga |
|---|---|---|
| Controle central (SSO, SDN) | Consistência, visão única | Alvo valioso, ponto único de falha |
| Mais camadas de defesa | Contém invasões | Latência, custo, mais o que manter |
| Muitos serviços pequenos | Isolamento, equipes independentes | Mais rede, mais identidades, diagnóstico difícil |
| Inspecionar o TLS | Vê ataques escondidos | Privacidade; o inspetor vira alvo |
| Serviço gerenciado | Menos operação | Menos controle, dependência do provedor |
| Sessões curtas | Token roubado vale pouco | Mais logins, usuário contrariado |

Dois princípios do capítulo 18 desempatam muitas discussões:

- **Economia de mecanismo**: entre duas opções equivalentes, a mais **simples**.
- **Aceitação psicológica**: se atrapalhar demais, será contornada.

### Registre a decisão

```
Decisão:      validar webhooks com HMAC e consulta ao banco
Contexto:     avisos falsos liberariam produtos sem pagamento
Opções:       só HMAC; só lista de IPs; HMAC + consulta
Motivo:       IP não é identidade; a consulta cobre vazamento da chave
Consequência: uma chamada a mais; depende da API do banco
Rever se:     o banco oferecer autenticação mútua por certificado
```

Seis linhas poupam meses de "por que fizeram assim?".

---

## 35.6 Métricas

Uma boa métrica **muda uma decisão**.

| Fraca | Melhor |
|---|---|
| Ataques bloqueados pelo firewall | Tempo para detectar e conter um incidente |
| Total de vulnerabilidades | % de falhas exploradas e expostas corrigidas no prazo |
| Pessoas treinadas | % que **relataram** o phishing simulado, e em quanto tempo |
| Backups feitos | Restaurações testadas e tempo real de recuperação |
| Ferramentas compradas | % de sistemas com MFA, registros e dono definido |

- Olhe a **tendência**, não o número isolado.
- Uma métrica que vira meta tende a ser manipulada: contar alertas fechados estimula fechar sem investigar.

### Falar com quem decide

Troque "temos uma CVE 9,8 no gateway" por:

> "Um atacante pode entrar na rede pela VPN, e isso já ocorre em outras empresas. Corrigir exige duas horas de parada hoje à noite. Se esperarmos a janela do mês, o risco é parar as vendas. Recomendo hoje."

Situação, consequência, opções, recomendação.

---

## 35.7 Prioridades: por onde começar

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

## 35.8 Ideias para levar do livro

1. **Camadas** dividem problemas. Diagnostique na ordem delas.
2. **Meça antes de mudar.** O gargalo raramente está onde se imagina.
3. **Protocolos confiam por padrão.** A segurança precisa ser acrescentada.
4. **Toda entrada é suspeita**, seja um pacote, um campo ou um nome de arquivo.
5. **Separe dados de comandos.**
6. **Negue por padrão; conceda o mínimo.**
7. **Nenhuma defesa basta sozinha.** Suponha a falha e limite o dano.
8. **Simplicidade é segurança.**

---

## 35.9 Projeto final

Monte um laboratório isolado, em máquinas virtuais, e aplique o livro inteiro:

1. **Modele** as ameaças do laboratório e escolha as três mais importantes (cap. 35).
2. Duas redes separadas por um firewall Linux: "externa" e "interna" (caps. 6, 9 e 22).
3. Um servidor Web com HTTPS e certificado de uma AC sua (caps. 19 e 21).
4. O OWASP Juice Shop na rede interna, atrás de um proxy reverso (caps. 13 e 32).
5. Capture e explique cada pacote do primeiro acesso (caps. 14 e 15).
6. Provoque duas falhas de rede e diagnostique-as por camada (cap. 17).
7. Ache três falhas de classes diferentes, relate no modelo de 33.2 e proponha correções (caps. 25 a 31).
8. Centralize os registros, gere alertas para suas próprias tentativas e escreva a linha do tempo (cap. 24).
9. Registre **uma decisão** de arquitetura, com opções e consequências (cap. 35).

Se você conseguir **explicar** cada passo a outra pessoa, o livro cumpriu seu papel.

---

## Resumo

- Segurança é gestão de risco: comparar, decidir, registrar, rever.
- Modelar ameaças funciona melhor cedo, simples e com quem constrói.
- Resiliência depende de falhas independentes, limites e ensaio.
- Toda escolha tem custo. Explicite-o.
- Medidas simples, bem mantidas, evitam a maior parte dos problemas.

## Exercícios

1. Por que proteger o e-mail primeiro?
2. Um serviço depende de quatro partes em série, cada uma com 99,9%. Ele pode prometer 99,9%?
3. Uma medida de R$ 50.000 por ano reduz a perda anual esperada de R$ 40.000 para R$ 10.000. Vale a pena?
4. O diretor quer "aceitar o risco" de um sistema exposto sem MFA. O que você pede?

<details><summary>Respostas</summary>

1. Porque ele recebe os links de recuperação das outras contas.
2. Não. 0,999⁴ ≈ 99,6%. É preciso melhorar as partes ou acrescentar redundância.
3. Só pela conta, não: custa 50 e economiza 30. Pode valer por obrigação legal ou se o pior caso ameaçar a empresa. Procure também opção mais barata.
4. Que a decisão seja escrita, com o cenário explicado, o risco residual, um responsável com autoridade e uma data de revisão. E ofereça uma alternativa barata, como pôr o sistema atrás da VPN.
</details>

**Fontes:** Tanenbaum, §8.1.1 (princípios de Saltzer e Schroeder; a dificuldade de garantir segurança); Kurose & Ross, §6.6 (redundância e zonas); Stuttard & Pinto, cap. 2 (defesas centrais) e cap. 17 (fronteiras entre camadas); McDonald, cap. 18 (prioridades). STRIDE aplicado, cálculo de risco, RTO/RPO, padrões de resiliência e métricas foram complementados; aprofunde com NIST SP 800-30 e SP 800-160.

---

**Navegação:** ← [34. Nuvem e redes híbridas](34-nuvem-e-redes-hibridas.md) · [Índice](00-indice.md) · [Glossário](99-glossario.md) →
