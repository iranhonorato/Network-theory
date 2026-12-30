# 33. Gestão de vulnerabilidades e resposta a incidentes

**O que você vai aprender:** a procurar falhas com método, a decidir o que corrigir primeiro e a descobrir se alguém chegou antes de você.
**Antes de começar:** risco como probabilidade e impacto ([capítulo 18](18-fundamentos-de-seguranca.md)), investigação ([capítulo 24](24-defesa-operacional.md)) e as falhas dos capítulos 25 a 32.

---

## 33.1 Quatrocentos itens críticos

O relatório tem quatrocentas linhas, todas em vermelho. Bob pode começar pela primeira e ir até o fim, o que levaria meses, ou fechar o arquivo, o que é mais comum. Nenhuma das duas funciona, e nenhuma ferramenta decide por ele. O que falta é um ciclo:

```
inventariar → descobrir → priorizar → corrigir → verificar → aprender
```

Ele começa pelo **inventário**, porque não se corrige o que não se sabe que existe, e cada item precisa de um **dono**. Boa parte dos incidentes começa em um servidor do qual ninguém se lembrava.

A descoberta usa várias fontes, e cada uma tem um ponto cego:

| Fonte | Encontra bem | Costuma perder |
|---|---|---|
| Verificador de dependências | Falhas públicas em bibliotecas | Falhas do seu código |
| *Scanner* de rede ou Web | Configuração, versões antigas | Lógica e autorização |
| Revisão de código | A causa raiz | Problemas do ambiente |
| Teste de invasão | Falhas combinadas | O que ficou fora do escopo |
| Pesquisadores externos | O inesperado | Depende de quem aparecer |

O relatório de Bob veio da primeira e da segunda. Nenhuma das quatrocentas linhas menciona o IDOR do capítulo 27. **O que o relatório não diz também é informação.**

---

## 33.2 Procurar com método

Para cobrir o ponto cego, Bob testa a própria loja. Sem roteiro, testaria o que lembra. Com um, percorre todas as áreas. (Só em sistema próprio ou com autorização escrita, definindo antes o escopo, as datas, os contatos e o que é **proibido**, como derrubar o serviço.)

1. **Mapear** conteúdo, funções e tecnologias (cap. 25).
2. **Controles no cliente**: alterar campos ocultos, pular validações (cap. 25).
3. **Autenticação**: enumeração, limites, recuperação (cap. 26).
4. **Sessão**: aleatoriedade, fixação, encerramento (cap. 26).
5. **Autorização**: repetir os pedidos de um usuário com a sessão de outro (cap. 27).
6. **Lógica**: ordem, repetição, valores extremos, simultaneidade (cap. 27).
7. **Entradas**: SQL, comandos, caminhos, XML, SSRF (caps. 27 e 28).
8. **Navegador**: XSS, CSRF, *clickjacking*, cabeçalhos (cap. 29).
9. **APIs**: objetos, funções, limites, versões antigas (cap. 31).
10. **Infraestrutura**: portas, TLS, versões, configuração (caps. 20, 21 e 32).
11. **Relatar.**

A ordem não é uma linha reta. Um erro detalhado visto no passo 7 pode revelar um nome de usuário que reabre o passo 3.

### Um relato que leva à correção

"O site é inseguro, dá para ver pedidos dos outros" gera uma discussão. Isto gera uma correção:

```
Título:      Cliente acessa pedidos de outros clientes (IDOR)
Gravidade:   Alta. Expõe nome, endereço e telefone de todos os clientes
Onde:        GET /pedidos/{id}
Passos:      1. Entrar como Davi. 2. Abrir /pedidos/1001, que é da Carla.
Esperado:    404
Obtido:      200, com os dados da Carla
Correção:    Filtrar pelo usuário da sessão na consulta
```

Ele permite **reproduzir**, **priorizar** e **saber quando acabou**: quando o obtido for igual ao esperado.

---

## 33.3 Ordenar

Voltemos às quatrocentas linhas. Todas são "críticas" porque a ferramenta usa uma nota técnica, o **CVSS**, de 0 a 10, que responde a uma única pergunta: quão grave é esta falha **em geral**? Ela não conhece a loja. Faltam outras quatro:

| Pergunta | Onde achar a resposta |
|---|---|
| Já está sendo explorada por aí? | **KEV**, catálogo da agência americana CISA com falhas de exploração confirmada |
| Qual a chance de vir a ser em breve? | **EPSS**, uma probabilidade estimada para os próximos 30 dias |
| Está **exposta** no meu caso? | Seu inventário |
| O que se perde? | O valor do que está ali |

Três itens mostram como isso muda a ordem:

| Falha | CVSS | Explorada? | Onde está | Prioridade |
|---|---|---|---|---|
| A | 9,8 | Não | Servidor de testes isolado, sem dados | 3ª |
| B | 7,5 | **Sim** | VPN exposta à Internet | **1ª** |
| C | 6,5 | Não se sabe | IDOR na loja, dados de clientes | 2ª |

A maior nota ficou por último. Para explorar A, alguém precisaria já estar dentro da rede de testes, e não encontraria nada. B está na porta da rua, e há gente a testando neste momento. **CVSS mede gravidade, não risco.**

Agrupar também ajuda. Das quatrocentas linhas, trezentas podem vir de uma só imagem de sistema desatualizada, e uma única atualização as elimina.

Defina **prazos** antes de precisar deles. Por exemplo: explorada e exposta, 48 horas; alta, 15 dias; média, 60. Os números dependem da sua realidade. O que importa é que existam, que sejam medidos e que o atraso seja uma **exceção registrada**, com motivo, dono e data, e não um esquecimento.

---

## 33.4 Corrigir de verdade

Acompanhe o IDOR até o fim.

1. **Conter**, se for urgente. Bob poderia desligar a página de pedidos por uma hora. A contenção é temporária, então anota-se quando será revista.
2. **Corrigir a causa** e procurar o **mesmo erro** em outros lugares. Quem esqueceu a verificação em `/pedidos/{id}` provavelmente a esqueceu em `/notas/{id}`. Esqueceu.
3. **Testar.** O teste "Davi recebe 404 no pedido da Carla" falhava e agora passa.
4. **Publicar** pelo processo normal, só que mais rápido.
5. **Verificar** em produção, repetindo os passos do relato.
6. **Olhar para trás.** Os registros mostram alguém usando a falha **antes** da correção?

O sexto passo é o mais esquecido, porque no quinto todos respiram aliviados. Corrigir fecha a porta. Não diz se alguém já entrou.

---

## 33.5 Quando o aviso vem de fora

O relato poderia ter vindo de um estranho. Muitas empresas não têm nem um endereço para recebê-lo, e a pessoa, sem resposta, desiste ou publica. Um arquivo em `/.well-known/security.txt` é o lugar padrão para o contato:

```
Contact: mailto:seguranca@loja.exemplo
Expires: 2027-12-31T23:59:59Z
Preferred-Languages: pt, en
```

Responda logo, ainda que só para confirmar o recebimento. Diga o que é permitido testar e combine um prazo de divulgação. E não ameace quem relata de boa-fé. Quem recebe um processo em troca de um favor ensina os próximos a não avisar.

---

## 33.6 Alguém chegou antes

Bob faz o sexto passo e busca, nos registros, sessões que acessaram pedidos de **outros** donos. Encontra uma: 4.000 pedidos diferentes em uma hora, três semanas atrás. A falha virou **incidente**, e valem as fases do capítulo 24, com particularidades da aplicação:

| Fase | Na aplicação |
|---|---|
| **Identificação** | Que contas e registros foram acessados por esta falha? |
| **Contenção** | Desligar a função, encerrar sessões, revogar tokens |
| **Erradicação** | Corrigir o código **e** procurar o que foi deixado: contas novas, arquivos enviados, tarefas agendadas |
| **Recuperação** | Publicar de uma origem confiável; conferir dados alterados |
| **Lições** | Por que o processo deixou passar? O que teria avisado antes? |

Na prática:

1. Guarda uma cópia dos registros e seu hash, antes que a rotação automática os apague.
2. Verifica que a sessão era de uma conta criada no mesmo dia, com um e-mail descartável. Procura outras contas da mesma origem.
3. Lista os clientes afetados e **quais dados** de cada um foram expostos: nome, endereço e telefone; não havia senhas nem cartões.
4. Com o jurídico, avalia a comunicação à ANPD e aos titulares, cujo prazo é curto (capítulo 24).
5. Cria um alerta: muitos 404 em pedidos, na mesma sessão. Antes da correção, o ataque devolvia 200 e não chamava a atenção; agora, qualquer nova tentativa produz 404 em série.

Repare no que tornou isso possível: os registros guardavam **quem** acessou **qual** pedido. Sem isso, a única resposta honesta seria "não sabemos", e a comunicação teria de abranger todos os clientes.

### A conversa seguinte

A análise **sem culpados** não pergunta quem escreveu a consulta. Pergunta: o que tornou o erro possível? A regra de autorização era copiada à mão em cada rota. Não havia testes de casos negados. O alerta não existia. Saem daí três ações, cada uma com dono e prazo. Três ações feitas valem mais que uma lista de vinte.

---

## Resumo

- Um relatório é matéria-prima. O ciclo começa no inventário e termina na verificação.
- Um roteiro evita esquecer áreas inteiras, sobretudo as que ferramentas não veem.
- Risco combina gravidade, exploração, exposição e valor. A maior nota nem sempre vem primeiro.
- Depois de corrigir, procure o mesmo erro em outros lugares e verifique se já foi usado.
- Registros bem feitos permitem dizer quem foi afetado, e quem não foi.

## Exercícios

1. Diante das quatrocentas linhas, descreva seus três primeiros passos.
2. Ordene e justifique: (a) CVSS 9,1 em uma impressora na rede interna segmentada; (b) CVSS 6,1, XSS armazenado nas avaliações da loja; (c) CVSS 8,8, no catálogo KEV, no servidor Web público.
3. Uma regra no WAF bloqueia a exploração de uma falha há oito meses. Nada mais foi feito. Qual é o problema?
4. Reescreva como um bom relato: "consegui trocar a senha de outra pessoa mexendo no pedido".

<details><summary>Respostas</summary>

1. Cruzar com o inventário para saber o que está exposto e onde há dados; separar o que consta no KEV; agrupar por causa, para resolver muitas com uma atualização.
2. (c), exposta e explorada; (b), que atinge todos os visitantes, inclusive administradores, apesar da nota menor; (a), pouco acessível, a tratar no ciclo normal.
3. A contenção virou permanente. A causa continua ali, e uma variação pode passar. Falta dono e prazo.
4. Por exemplo. Título: cliente troca a senha de qualquer conta. Gravidade: crítica. Onde: `POST /senha`. Passos: entrar como Davi; enviar o formulário sem o campo `senha_atual` e com o usuário da Carla. Esperado: erro. Obtido: senha alterada. Correção: tomar o usuário da sessão e exigir sempre a senha atual.
</details>

## A seguir

A loja cresceu, e o servidor alugado não dá mais conta. Bob propõe levar tudo para a nuvem, "onde a segurança já vem pronta". Vem mesmo?

**Fontes:** Stuttard & Pinto, cap. 21 (metodologia) e cap. 18 (atualização e contenção); McDonald, cap. 5 (testes de invasão e correção) e cap. 14 (avisos e priorização). CVSS, KEV, EPSS, `security.txt` (RFC 9116) e o fluxo de incidentes foram complementados.

---

**Navegação:** ← [32. Operação segura de aplicações](32-operacao-segura-de-aplicacoes.md) · [Índice](00-indice.md) · [34. Nuvem e redes híbridas](34-nuvem-e-redes-hibridas.md) →
