# 18. Fundamentos de segurança

**O que você vai aprender:** a dizer com precisão o que está sendo protegido, de quem e por quê, e a antecipar problemas de forma organizada.
**Antes de começar:** a tabela de confianças do [capítulo 14](14-a-vida-de-uma-requisicao.md), seção 14.9. Conhecer as ferramentas do [capítulo 17](17-operacao-e-diagnostico.md) ajuda nos exemplos.

---

## 18.1 Milhares de tentativas

Bob mostra a Ana o log do servidor: 4.312 tentativas de login durante a noite. Ela pergunta o que qualquer pessoa perguntaria: "mas quem ia querer atacar uma loja de cerâmica?".

Provavelmente ninguém em especial. Programas automáticos percorrem a Internet inteira testando senhas comuns em qualquer máquina que responda. A loja não foi escolhida; foi **encontrada**. "Ninguém teria interesse em mim" não é uma defesa.

A segunda pergunta dela é melhor: "e o que podem fazer?". Para respondê-la sem pânico nem desdém, precisamos de vocabulário.

---

## 18.2 O que se protege

Imagine três incidentes na loja. No primeiro, a lista de clientes aparece em um fórum. No segundo, alguém muda o preço de um vaso de R$ 200 para R$ 2. No terceiro, o site sai do ar no dia da promoção. Os três são "problemas de segurança", mas violam coisas distintas:

- **Confidencialidade**: só quem deve ler, lê. Foi violada no vazamento.
- **Integridade**: ninguém altera sem autorização e sem ser percebido. Foi violada no preço.
- **Disponibilidade**: o serviço funciona quando é necessário. Foi violada na queda.

A distinção é prática, porque uma defesa costuma proteger uma e não as outras. Cifrar o banco ajuda na primeira e não evita a terceira. Cópias de segurança ajudam na terceira e criam mais um lugar de onde os dados podem vazar. Às vezes elas competem: bloquear uma conta após três erros protege contra invasores e permite que alguém **bloqueie Carla de propósito**, errando a senha dela.

Para sustentar as três, são necessárias outras capacidades. **Autenticação** é provar quem se é. **Autorização** é definir o que cada um pode fazer. **Não repúdio** é impedir que alguém negue o que fez, como dizer "não fui eu que comprei".

---

## 18.3 Risco: juntar as palavras

Usamos termos de segurança como sinônimos no dia a dia, mas aqui cada um tem seu lugar:

- **Ativo**: o que tem valor. Os dados dos clientes, o dinheiro, a reputação.
- **Ameaça**: o que ou quem pode causar dano.
- **Vulnerabilidade**: a fraqueza que torna o dano possível.
- ***Exploit***: a técnica ou o código que se aproveita dela.
- **Risco**: a combinação da probabilidade com o impacto.

Uma porta sem tranca é a vulnerabilidade; o ladrão, a ameaça; a joia, o ativo. O risco depende do bairro e do valor da joia. Por isso a mesma falha pode ser urgente em um lugar e irrelevante em outro: um servidor desatualizado exposto à Internet com os dados dos clientes não se compara a outro igual, isolado e vazio, no laboratório de Bob. (A analogia só falha na escala. Um ladrão tenta uma porta por vez; um programa tenta milhões.)

Três termos completam o vocabulário. A **superfície de ataque** é o conjunto de pontos com que um atacante pode interagir; cada serviço ligado a aumenta. **CVE** é o identificador público de uma vulnerabilidade conhecida. E **dia zero** é uma falha explorada antes que exista correção.

### Quem está do outro lado

| Perfil | O que busca | Recursos |
|---|---|---|
| Curioso com ferramentas prontas | Diversão, fama | Baixos |
| Criminoso | Dinheiro, por fraude ou extorsão | Médios a altos |
| Funcionário mal-intencionado | Vingança, lucro | Já tem acesso |
| Ativista | Uma causa | Variáveis |
| Estado | Espionagem, sabotagem | Muito altos |

A loja precisa resistir aos três primeiros. Tentar resistir a um Estado consumiria todo o dinheiro dela sem garantir nada. Saber **contra quem** se defende é o que torna a segurança possível.

Parte do trabalho deles é feita por programas maliciosos (*malware*), que diferem no modo de chegar e no que fazem. O **vírus** se prende a um arquivo e depende de alguém executá-lo. O ***worm*** se espalha sozinho pela rede. O **cavalo de Troia** finge ser útil. O ***ransomware*** cifra os dados e cobra resgate. Máquinas infectadas e controladas a distância formam uma ***botnet***, provável origem das 4.312 tentativas.

---

## 18.4 Como um ataque se desenrola

Filmes mostram um gênio digitando por trinta segundos. A realidade se parece mais com uma sequência de pequenas conquistas:

```
reconhecimento → acesso inicial → aumento de privilégio → movimento lateral → objetivo
```

Veja como poderia ocorrer na loja. O atacante descobre que existe um painel administrativo (**reconhecimento**). Envia a Ana um e-mail falso e obtém a senha dela (**acesso inicial**). Encontra uma falha que o torna administrador da máquina (**aumento de privilégio**). Dali alcança o servidor do banco (**movimento lateral**). Copia os clientes (**objetivo**).

Isso muda a forma de pensar a defesa. O atacante precisa acertar **toda** a sequência, muitas vezes ao longo de dias. Cada seta é uma oportunidade de atrasá-lo e de **perceber**. A frase popular "o defensor precisa acertar sempre, e o atacante, uma só vez" vale para a porta de entrada; depois dela, a situação se inverte.

### O caminho mais curto passa por pessoas

O segundo passo não quebrou nenhuma tecnologia. Enganar pessoas, a **engenharia social**, costuma ser mais barato que explorar falhas. O e-mail falso que imita alguém de confiança é o ***phishing***. Os sinais se repetem: **urgência** ("sua conta será bloqueada hoje"), **autoridade** ("aqui é do banco"), **prêmio** e pedido de **sigilo**. Todos servem para impedir que a pessoa pare e pense.

A defesa que funciona é um hábito: confirmar por **outro canal**. Se Bob pede por mensagem uma transferência urgente, Ana liga para ele, no número que ela já tinha. E, como todo mundo um dia se distrai, bons sistemas não dependem só de atenção: o capítulo 26 mostra um tipo de login que resiste a páginas falsas mesmo quando a pessoa é enganada.

---

## 18.5 Oito princípios que não envelhecem

Em 1975, Jerome Saltzer e Michael Schroeder formularam princípios de projeto que continuam explicando a maioria das falhas atuais. Vale mais entendê-los que decorar listas de ataques, porque ataques mudam e princípios não.

**Menor privilégio.** Cada parte recebe só o que precisa para sua tarefa. O programa da loja consulta produtos; não precisa poder apagar o banco. Não se trata de desconfiar do programa, e sim de limitar o estrago no dia em que ele for enganado.

**Padrão seguro.** Na dúvida, negue. Um firewall que bloqueia tudo e libera exceções falha de forma visível: algo legítimo não funciona, e alguém reclama. Um que libera tudo e bloqueia exceções falha em silêncio.

**Mediação completa.** Verifique **todo** acesso, todas as vezes. Conferir a permissão só na tela inicial é como checar o ingresso na entrada do estádio e deixar os camarotes abertos.

**Economia de mecanismo.** Mantenha simples. O que é pequeno pode ser examinado; o serviço que está desligado não pode ser invadido.

**Separação de privilégios.** Divida o poder. Quem pede um pagamento não o aprova. Uma conta roubada deixa de ser suficiente.

**Mínimo compartilhamento.** Reduza o que é comum a todos, porque o que é compartilhado é também um caminho de um para o outro.

**Projeto aberto.** A segurança deve depender da chave, não do segredo sobre como o sistema funciona. Projetos vazam; chaves podem ser trocadas.

**Aceitação psicológica.** Se for difícil demais, será contornado. Exigir uma senha nova e complexa por mês produz bilhetes colados no monitor. Um gerenciador de senhas resolve melhor.

Dois princípios complementares atravessam o livro. **Defesa em profundidade** é usar várias barreiras **independentes**, já que nenhuma é perfeita. A palavra importante é "independentes": três barreiras que dependem da mesma senha são uma só. **Isolamento** é separar o que tem níveis de confiança diferentes, de modo que a queda de um lado não leve o outro.

---

## 18.6 Modelar ameaças: preocupar-se com método

Ana quer oferecer aos clientes a opção de enviar uma foto da peça na casa deles. Antes de programar, Bob propõe uma conversa de vinte minutos com quatro perguntas:

1. **O que estamos construindo?** Um desenho simples de como os dados circulam.
2. **O que pode dar errado?**
3. **O que faremos a respeito?**
4. **Fizemos um bom trabalho?**

A segunda pergunta trava, porque "tudo" não é uma resposta útil. Para destravar, existe um roteiro chamado **STRIDE**, em que cada letra é um tipo de ameaça:

| Ameaça | Viola | Na loja |
|---|---|---|
| **S**poofing, falsificar identidade | Autenticação | Entrar com a senha de Carla |
| **T**ampering, adulterar | Integridade | Alterar o preço no pedido |
| **R**epudiation, negar | Não repúdio | "Não fui eu que comprei" |
| **I**nformation disclosure, revelar | Confidencialidade | Uma mensagem de erro que mostra dados do banco |
| **D**enial of service, derrubar | Disponibilidade | Milhares de buscas pesadas por segundo |
| **E**levation of privilege, ganhar poder | Autorização | Um cliente virar administrador |

Aplicando à foto: alguém trocaria a imagem de outra pessoa? O arquivo pode ser um programa disfarçado? A foto traz a localização da casa de Carla embutida? E se enviarem um arquivo de 10 GB? Em cinco minutos surgem quatro requisitos que custariam muito mais depois.

Onde procurar primeiro? Nas **fronteiras de confiança**, os pontos em que um dado passa de um lugar menos confiável para um mais confiável:

```
navegador ║ aplicação ║ banco de dados
          ^           ^
       fronteira   fronteira
```

É nelas que se valida. A maioria das falhas da Parte V nasce de uma fronteira que ninguém percebeu.

Encontrado um risco, há quatro respostas legítimas: **reduzir**, com um controle; **evitar**, desistindo do recurso; **transferir**, como em um seguro; ou **aceitar**, de forma consciente e registrada. Ignorar não está na lista. O capítulo 35 aplica o método à loja inteira e mostra como comparar riscos entre si.

---

## 18.7 O limite é a autorização

Os próximos capítulos explicam ataques. Sem entendê-los, ninguém sabe o que está protegendo, do mesmo modo que um médico estuda doenças. Mas a mesma ação pode ser um serviço profissional ou um crime, e o que as separa é a **autorização**.

Um teste de invasão legítimo tem **escopo** (o que pode ser testado), **prazo** e **permissão por escrito** de quem responde pelo sistema. No Brasil, invadir dispositivo alheio é crime (art. 154-A do Código Penal), e dados pessoais são protegidos pela **LGPD**, a Lei Geral de Proteção de Dados.

E se você encontrar uma falha sem procurar? Comunique em particular, dê tempo para a correção e não acesse nada além do mínimo que demonstra o problema.

Para praticar, há ambientes feitos para isso: máquinas virtuais em uma rede isolada; **OWASP Juice Shop**, **WebGoat** e **DVWA**, aplicações vulneráveis de propósito; a **PortSwigger Web Security Academy** e competições do tipo CTF; e programas de recompensa (*bug bounty*), dentro das regras de cada um.

---

## Resumo

- Segurança protege confidencialidade, integridade e disponibilidade, que às vezes competem.
- Risco une probabilidade e impacto, e só faz sentido em um contexto.
- Um ataque é uma sequência de etapas. Cada uma pode ser atrasada e percebida.
- Os princípios de projeto explicam falhas em qualquer tecnologia.
- Modelar ameaças é perguntar com método o que pode dar errado, antes de construir.

## Exercícios

1. Bob faz cópias de segurança toda noite, mas nunca tentou restaurá-las. Que propriedade está em risco? Que nova ameaça as próprias cópias criam?
2. O botão "Excluir" fica escondido para usuários comuns, mas o servidor não confere a permissão. Que princípio falhou? Como alguém o acionaria?
3. Uma senha protege o painel, o banco e o backup. Ana diz que são três barreiras. Você concorda?
4. Aplique STRIDE a "redefinir a senha por e-mail". Encontre ao menos quatro ameaças.

<details><summary>Respostas</summary>

1. Disponibilidade: só se sabe se uma cópia serve ao restaurá-la. As cópias contêm todos os dados, então ameaçam a confidencialidade se ficarem mal protegidas.
2. Mediação completa. Basta enviar o pedido diretamente, sem usar o botão, como vimos com o `curl` no capítulo 13.
3. Não. As três caem com a mesma senha. Não são independentes.
4. Exemplos: pedir a troca em nome de Carla (S); alterar o endereço no pedido para receber o link (T); não registrar quem trocou (R); a página responder "este e-mail não existe" e revelar quem é cliente (I); enviar mil e-mails a uma pessoa (D); usar o link de um cliente para trocar a senha de um administrador (E).
</details>

## A seguir

Quem controla um ponto do caminho pode ler, alterar e falsificar mensagens. Parece uma batalha perdida: como conversar em segurança se o inimigo é o próprio mensageiro? A matemática tem uma resposta surpreendente.

**Fontes:** Tanenbaum, §8.1 (princípios de Saltzer e Schroeder); Kurose & Ross, §1.6 e §8.1. STRIDE, legislação e plataformas de prática foram complementados.

---

**Navegação:** ← [17. Operação e diagnóstico](17-operacao-e-diagnostico.md) · [Índice](00-indice.md) · [19. Criptografia](19-criptografia.md) →
