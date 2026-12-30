# 35. Arquitetura e risco

**O que você vai aprender:** a decidir, com dinheiro e tempo limitados, o que proteger primeiro, como resistir a falhas e como justificar a escolha.
**Antes de começar:** risco e STRIDE ([capítulo 18](18-fundamentos-de-seguranca.md)), priorização ([capítulo 33](33-gestao-de-vulnerabilidades.md)) e, na prática, o livro inteiro.

---

## 35.1 "O que é suficiente?"

A resposta decepcionante é que ninguém consegue provar que tratou de **todos** os problemas. Um sistema é inseguro se tiver uma falha; para mostrar que é seguro, seria preciso mostrar que não tem nenhuma.

A resposta útil muda a pergunta. Em vez de "é seguro?", perguntamos "é seguro **o bastante**, contra quem, e a que custo?". A partir daqui, poucas questões têm uma única resposta certa. O trabalho passa a ser comparar opções e **explicar a escolha**. Diante de qualquer proposta, três perguntas:

1. Que risco ela reduz, e quanto?
2. O que custa em dinheiro, tempo, complexidade e incômodo?
3. Quem decide, e quem assume o que sobrar?

---

## 35.2 Pensar antes: uma ameaça por vez

A loja vai aceitar pagamento com confirmação automática: o serviço de pagamento avisa por *webhook* (capítulo 31) quando o dinheiro cai. Ana, Bob e quem cuida da operação se sentam por uma hora com as quatro perguntas do capítulo 18.

**O que estamos construindo?** As linhas duplas são fronteiras de confiança:

```
navegador ║ aplicação ║ serviço de pagamento
              ║   ^
              ║   ╚═══ webhook "pagamento confirmado"
            banco de dados
```

**O que pode dar errado? E o que faremos?** Percorrendo o STRIDE em cada fronteira:

| | Ameaça | Resposta | Tipo |
|---|---|---|---|
| S | Webhook falso libera produto sem pagamento | HMAC, horário e consulta de confirmação | Reduzir |
| T | O cliente altera o valor no navegador | Valor calculado no servidor | Eliminar |
| R | O cliente nega a compra | Registro só com acréscimo | Reduzir |
| I | O registro guarda dados do cartão | O cartão é digitado só na página do serviço | Evitar |
| D | O serviço sai do ar e trava a loja | Tempo limite, fila, nova tentativa | Reduzir |
| E | A conta do atendente emite reembolsos | Papel próprio e dupla autorização acima de um valor | Reduzir |

A linha do cartão mostra a resposta mais barata de todas: **não ter** o dado. O que a loja não guarda não pode vazar dela.

**Fizemos um bom trabalho?** Cada resposta virou uma tarefa **e um teste**? O modelo deve ser revisto quando o desenho mudar: outra integração, outro dado, outra exposição. Um modelo simples e atual vale mais que um completo e esquecido.

---

## 35.3 Comparar riscos

São vinte ameaças e dinheiro para cinco. A ferramenta mais comum é a matriz:

| | Impacto baixo | Impacto médio | Impacto alto |
|---|---|---|---|
| **Provável** | Médio | Alto | **Crítico** |
| **Possível** | Baixo | Médio | Alto |
| **Raro** | Baixo | Baixo | Médio |

Serve para conversar, desde que as palavras tenham sentido combinado. Escreva algo como "provável: esperamos que ocorra este ano; alto: a loja fica um dia parada". Sem isso, cada pessoa preenche uma matriz diferente com as mesmas cores.

Quando a decisão envolve dinheiro, dá para estimar:

> perda anual esperada = frequência por ano × custo por ocorrência

Bob avalia o *ransomware*. Supõe um caso a cada cinco anos, com custo de R$ 500 mil entre dias parados e reconstrução. Com cópias testadas e MFA, estima metade da frequência e um custo muito menor, porque a loja se restaura em um dia:

| | Hoje | Com as medidas |
|---|---|---|
| Frequência por ano | 0,2 | 0,1 |
| Custo por ocorrência | R$ 500.000 | R$ 100.000 |
| **Perda anual esperada** | **R$ 100.000** | **R$ 10.000** |

São R$ 90 mil a menos por ano. Se as medidas custam R$ 30 mil, compensam.

De onde saíram o 0,2 e os 500 mil? De **estimativas**. Isso não invalida a conta, mas muda como lê-la. Teste as suposições: se a frequência real fosse um quarto da estimada, a redução seria de R$ 22,5 mil, e a medida deixaria de se pagar. A conclusão depende desse número, então é nele que vale investigar mais.

E a média esconde o desastre. "R$ 100 mil por ano" nunca acontece: em quatro anos não acontece nada, e no quinto a loja precisa de R$ 500 mil que não tem. Um evento raro capaz de **fechar a empresa** merece atenção mesmo com perda anual pequena. É para isso que existem seguros.

### Anotar o que se decidiu

| Risco | Dono | Decisão | Risco residual | Revisão |
|---|---|---|---|---|
| Webhook falso | Bob | Reduzir | Baixo | Março |
| Sistema contábil sem suporte | Ana | Aceitar até a troca | **Alto** | Todo mês |

O **risco residual** é o que sobra depois da medida, e sempre sobra algo. Aceitá-lo é legítimo. Mas quem aceita precisa ter **autoridade** para isso, e a aceitação precisa ter **data**. Sem data, "por enquanto" dura dez anos.

---

## 35.4 Supor que vai falhar

Até o melhor plano falha. A pergunta da **resiliência** é: quando falhar, o que continua funcionando?

Um pouco de conta ajuda. A loja depende de três partes **em série** (rede, aplicação e banco), cada uma disponível 99,9% do tempo. Todas precisam funcionar:

0,999 × 0,999 × 0,999 ≈ **99,7%**

O conjunto é pior que cada parte. Já em **paralelo**, com dois servidores de 99% em que basta um:

1 − (0,01 × 0,01) = **99,99%**

Duas peças medianas superam uma excelente, **se as falhas forem independentes**. É aqui que os projetos se enganam. Dois servidores na mesma tomada caem juntos. Duas cópias do mesmo programa travam com o mesmo pedido malformado. Lembre a Dyn no capítulo 20: muitas empresas com sistemas redundantes dependiam todas de um só fornecedor de DNS.

| Meta | Fora do ar em 30 dias |
|---|---|
| 99% | 7,2 horas |
| 99,9% | 43 minutos |
| 99,99% | 4,3 minutos |

Cada nove a mais costuma custar bem mais que o anterior. A loja de cerâmica precisa do quarto?

Para desastres, dois números orientam o plano. **RTO** (*Recovery Time Objective*): quanto tempo posso ficar parado? **RPO** (*Recovery Point Objective*): quantos dados posso perder? Com cópia diária, o RPO é de até um dia. Se Ana não aceita perder os pedidos de um dia, a cópia diária não serve, por melhor que seja.

### Falhar bem

O serviço de pagamento fica lento. Cada pedido da loja espera por ele, as conexões se acumulam, e em dois minutos a loja inteira para, incluindo páginas que nada têm a ver com pagamento. Uma falha pequena se propagou. Alguns padrões a contêm:

- **Tempo limite**: não esperar para sempre.
- **Nova tentativa com recuo e sorteio**: esperar cada vez mais, com um pouco de acaso, para que mil clientes não voltem juntos e derrubem quem se recuperava. É o recuo exponencial da Ethernet, do capítulo 4, trinta capítulos depois.
- **Disjuntor** (*circuit breaker*): após várias falhas, parar de chamar por um tempo e responder logo "indisponível".
- **Fila**: aceitar o pedido agora e cobrar quando o serviço voltar.
- **Compartimentos**: conexões separadas para o pagamento, de modo que ele não consuma as da vitrine.

E, quando um componente falha, o sistema deve **abrir** ou **fechar**? Depende do que ele faz. Se caiu o serviço de **autorização**, negue: melhor ninguém entrar do que todos. Se caiu o de sugestões, siga sem ele. Decida antes, por escrito, componente por componente.

Por fim, ensaie. Desligue uma peça em horário combinado e observe. A redundância que nunca foi testada costuma falhar justamente no primeiro teste, que é o incidente.

---

## 35.5 Toda escolha paga um preço

| Escolha | Ganha | Paga |
|---|---|---|
| Controle central (SSO, SDN) | Consistência, visão única | Alvo valioso; ponto único de falha |
| Mais camadas de defesa | Contém invasões | Atraso, custo, mais o que manter |
| Muitos serviços pequenos | Isolamento, equipes independentes | Mais rede, mais identidades, diagnóstico difícil |
| Inspecionar o TLS | Vê ataques escondidos | Privacidade; o inspetor vira alvo |
| Serviço gerenciado | Menos operação | Menos controle; dependência do provedor |
| Sessões curtas | Um token roubado vale pouco | Mais logins, pessoas contrariadas |

Não existe coluna sem custo. Quando uma proposta parecer só ter vantagens, a segunda coluna ainda não foi preenchida. Para desempatar, dois princípios de 1975 seguem imbatíveis: entre opções equivalentes, a mais **simples**; e, se atrapalhar demais as pessoas, será contornada.

Registre as decisões importantes. Bob escreve seis linhas:

```
Decisão:      validar webhooks com HMAC e consulta ao serviço
Contexto:     avisos falsos liberariam produtos sem pagamento
Opções:       só HMAC; só lista de IPs; HMAC + consulta
Motivo:       IP não é identidade; a consulta cobre o vazamento da chave
Consequência: uma chamada a mais; depende da API do serviço
Rever se:     o serviço oferecer autenticação mútua por certificado
```

Dois anos depois, quem quiser remover "aquela consulta lenta e inútil" saberá por que ela existe.

---

## 35.6 Medir e convencer

"Bloqueamos 40 mil ataques este mês" impressiona e não informa nada: a maioria era ruído de robôs, e o número sobe sem que a loja esteja melhor. Uma boa métrica **muda uma decisão**:

| Fraca | Melhor |
|---|---|
| Ataques bloqueados | Tempo para detectar e conter um incidente |
| Total de vulnerabilidades | Percentual das exploradas e expostas corrigidas no prazo |
| Pessoas treinadas | Percentual que **relatou** o phishing simulado, e em quanto tempo |
| Cópias feitas | Restaurações testadas e tempo real de recuperação |

Olhe a tendência, não o número isolado, e cuidado ao transformar métrica em meta. Se a equipe é avaliada por alertas fechados, alertas serão fechados. Sem investigação.

A última habilidade é explicar. "Temos uma CVE 9,8 no gateway" não ajuda Ana a decidir. Isto ajuda:

> "Alguém pode entrar na nossa rede pela VPN, e isso já está acontecendo em outras empresas. Corrigir exige duas horas de parada hoje à noite. Se esperarmos a manutenção do mês, o risco é ficar dias sem vender. Recomendo hoje."

Situação, consequência, opções, recomendação. A decisão continua sendo dela, agora com o que precisa para tomá-la.

---

## 35.7 Se for para começar amanhã

**Em casa:** atualizações automáticas; gerenciador de senhas e MFA, começando pelo **e-mail**, que recupera todas as outras contas; cópia de segurança testada, com uma via desconectada; roteador atualizado, com senha própria e rede de visitantes.

**Em uma aplicação pequena:** um framework atual com as proteções ligadas; consultas parametrizadas e codificação de saída; autorização central, negando por padrão, com testes dos casos negados; HTTPS, HSTS e cookies bem configurados; dependências monitoradas; registros, alertas e cópias testadas.

Nada disso é sofisticado. Medidas simples, mantidas com constância, evitam a maior parte dos incidentes comuns.

---

## 35.8 O que levar do livro

No primeiro capítulo, Ana digitou um endereço, e um vaso apareceu. Para explicar aquele segundo, passamos por rádio, luz, tabelas, contratos, números enormes e pessoas distraídas. Os detalhes vão mudar. Estas ideias, menos:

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

Monte um laboratório **isolado**, em máquinas virtuais, e refaça o caminho do livro:

1. **Modele** as ameaças do laboratório e escolha as três principais (caps. 18 e 35).
2. Crie duas redes separadas por um firewall Linux, "externa" e "interna" (caps. 6, 9 e 22).
3. Ponha no ar um servidor Web com HTTPS e certificado de uma autoridade sua (caps. 19 e 21).
4. Instale o OWASP Juice Shop na rede interna, atrás de um proxy reverso (caps. 13 e 32).
5. Capture o primeiro acesso e explique cada pacote (caps. 14 e 15).
6. Provoque duas falhas de rede e diagnostique-as por camada (cap. 17).
7. Ache três falhas de classes diferentes, relate-as no modelo de 33.2 e proponha correções (caps. 25 a 31).
8. Centralize os registros, gere alertas para suas próprias tentativas e escreva a linha do tempo (cap. 24).
9. Registre **uma decisão** de arquitetura, com opções e consequências (35.5).

Se você conseguir **explicar** cada passo a outra pessoa, o livro cumpriu seu papel.

---

## Resumo

- Segurança é gestão de risco: comparar, decidir, registrar e rever.
- Estimativas em dinheiro ajudam, desde que as suposições fiquem à vista e o pior caso não se esconda na média.
- Resiliência depende de falhas independentes, limites e ensaio.
- Toda escolha tem um preço. Se ele não aparece, falta procurar.

## Exercícios

1. Um serviço depende de quatro partes em série, cada uma com 99,9%. Ele pode prometer 99,9%? Que mudança ajudaria mais?
2. Uma medida de R$ 50 mil por ano reduz a perda anual esperada de R$ 40 mil para R$ 10 mil. Vale a pena? Cite uma situação em que valeria mesmo assim.
3. Dois servidores com 99% cada, em paralelo, na mesma zona, que por sua vez tem 99,9%. Qual é a disponibilidade aproximada do conjunto? O que isso ensina?
4. Ana quer "aceitar o risco" de um painel exposto sem MFA. O que você pede e o que oferece?
5. Escolha uma decisão técnica que você já tomou e a registre no formato de 35.5. Qual linha foi mais difícil de escrever?

<details><summary>Respostas</summary>

1. Não: 0,999⁴ ≈ 99,6%. Tornar redundante a parte menos confiável, com falhas independentes, ajuda mais que melhorar um pouco todas.
2. Só pela conta, não: custa 50 e economiza 30. Valeria se houvesse obrigação legal, ou se o pior caso pudesse fechar a empresa. Procure também uma opção mais barata.
3. 0,9999 × 0,999 ≈ 99,89%. A dependência comum domina: o par redundante não supera a zona em que está. Seria preciso usar duas zonas.
4. Que a decisão seja escrita, com o cenário, o risco residual, um responsável com autoridade e uma data de revisão. Ofereça uma alternativa barata, como pôr o painel atrás da VPN.
5. Pessoal. Costumam ser as linhas "Opções", quando só se pensou em uma, e "Rever se".
</details>

## A seguir

O livro termina aqui, e a loja continua. Se algo ficou nebuloso, o [glossário](99-glossario.md) indica o capítulo em que cada termo é explicado. Para ir além, os cinco livros citados nas fontes aprofundam cada parte. O melhor próximo passo, porém, é o projeto final: nada fixa um conceito como vê-lo quebrar e consertá-lo.

**Fontes:** Tanenbaum, §8.1.1 (princípios de Saltzer e Schroeder; a dificuldade de garantir segurança); Kurose & Ross, §6.6 (redundância e zonas); Stuttard & Pinto, cap. 2 (defesas centrais) e cap. 17 (fronteiras entre camadas); McDonald, cap. 18 (prioridades). Cálculo de risco, RTO/RPO, padrões de resiliência e métricas foram complementados; os valores em reais são ilustrativos. Aprofunde com NIST SP 800-30 e SP 800-160.

---

**Navegação:** ← [34. Nuvem e redes híbridas](34-nuvem-e-redes-hibridas.md) · [Índice](00-indice.md) · [Glossário](99-glossario.md) →
