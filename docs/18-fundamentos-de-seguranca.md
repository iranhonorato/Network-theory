# 18. Fundamentos de segurança

**Neste capítulo:** o vocabulário e os princípios que orientam todo o resto.
**Pré-requisito:** [capítulo 17](17-operacao-e-diagnostico.md). Já sabemos observar a rede e reconhecer o que é normal. No [capítulo 16](16-analise-de-protocolos.md) surgiram perguntas de segurança. Agora vamos organizá-las.

---

## 18.1 O que se protege

### A tríade CIA

- **Confidencialidade**: só quem deve ler, lê.
- **Integridade**: ninguém altera sem ser percebido.
- **Disponibilidade**: o serviço funciona quando é necessário.

### Complementos

- **Autenticação**: provar quem é.
- **Autorização**: definir o que pode fazer.
- **Não repúdio**: não conseguir negar o que fez.

| Incidente na loja.exemplo | Propriedade violada |
|---|---|
| Vazou a lista de clientes | Confidencialidade |
| Alguém mudou o preço de um produto | Integridade |
| O site saiu do ar na promoção | Disponibilidade |

---

## 18.2 Vocabulário

- **Ativo**: o que tem valor. Dados, dinheiro, reputação.
- **Ameaça**: o que pode causar dano.
- **Vulnerabilidade**: a fraqueza que permite o dano.
- **Exploit**: a técnica ou o código que se aproveita da fraqueza.
- **Risco**: probabilidade × impacto.
- **Superfície de ataque**: todos os pontos com os quais um atacante pode interagir.
- **CVE**: identificador público de uma vulnerabilidade conhecida.
- **Dia zero** (*zero-day*): falha explorada antes de existir correção.

> Uma porta sem tranca é a vulnerabilidade. O ladrão é a ameaça. A joia é o ativo. O risco depende do bairro e do valor da joia.

---

## 18.3 Oito princípios que não envelhecem

Formulados por Saltzer e Schroeder em 1975 e ainda atuais:

| Princípio | Em palavras simples | Exemplo |
|---|---|---|
| **Economia de mecanismo** | Mantenha simples | Desligue serviços sem uso |
| **Padrão seguro** | Negue, exceto se permitido | Firewall que bloqueia tudo por padrão |
| **Mediação completa** | Verifique **todo** acesso | Conferir a permissão em cada pedido |
| **Menor privilégio** | Só o necessário | O site não usa a conta de administrador do banco |
| **Separação de privilégios** | Divida o poder | Quem pede o pagamento não o aprova |
| **Mínimo compartilhamento** | Reduza o que é comum a todos | Isolar um cliente do outro |
| **Projeto aberto** | A segurança não depende de segredo do projeto, só da chave | Algoritmos públicos |
| **Aceitação psicológica** | Se for difícil, será contornado | Gerenciador de senhas em vez de regras absurdas |

### Defesa em profundidade

- Nenhuma barreira é perfeita. Use várias, **independentes**.
- Exemplo contra roubo de dados: código seguro + conta de banco limitada + rede segmentada + alertas + dados cifrados.

### Isolamento

- Separe o que tem níveis de confiança diferentes. Se um lado cair, o outro resiste.

---

## 18.4 Quem ataca e por quê

| Perfil | Motivação | Recursos |
|---|---|---|
| Curioso com ferramentas prontas | Diversão, fama | Baixos |
| Criminoso | Dinheiro: ransomware, fraude | Médios a altos |
| Funcionário mal-intencionado | Vingança, lucro | Já tem acesso |
| Ativista | Causa | Variáveis |
| Estado | Espionagem, sabotagem | Muito altos |

A maioria dos ataques é **automatizada e oportunista**. "Ninguém teria interesse no meu site" não é uma defesa: robôs varrem a Internet inteira.

### Programas maliciosos

- **Vírus**: precisa de um arquivo hospedeiro e de uma ação do usuário.
- **Worm**: espalha-se sozinho pela rede.
- **Cavalo de Troia**: finge ser útil.
- **Ransomware**: cifra os dados e cobra resgate.
- **Botnet**: rede de máquinas infectadas sob comando remoto.

---

## 18.5 Os ingredientes de um ataque

1. **Reconhecimento**: descobrir máquinas, serviços e pessoas.
2. **Escuta** (*sniffing*): capturar tráfego.
3. **Falsificação** (*spoofing*): fingir ser outro.
4. **Interrupção** (DoS): derrubar um serviço.

Ataques reais **combinam** esses ingredientes. O capítulo 20 detalha cada um.

### Etapas de uma invasão típica

```
reconhecimento → acesso inicial → aumento de privilégio → movimento lateral → objetivo
```

Cada seta é uma chance de **detectar e interromper**.

### Engenharia social

- Enganar pessoas costuma ser mais fácil do que quebrar criptografia.
- Sinais: urgência, autoridade, prêmio, sigilo.
- Defesa: confirmar por **outro canal** e usar autenticação resistente a phishing (capítulo 26).

---

## 18.6 Modelagem de ameaças

Esta é a introdução. O capítulo 35 aplica a técnica a um sistema inteiro e prioriza os riscos encontrados.

Quatro perguntas:

1. **O que estamos construindo?** Desenhe o fluxo de dados.
2. **O que pode dar errado?**
3. **O que faremos a respeito?**
4. **Fizemos um bom trabalho?**

### STRIDE, para a segunda pergunta

| Ameaça | Viola | Exemplo no login da loja |
|---|---|---|
| **S**poofing | Autenticação | Usar a senha de outro |
| **T**ampering | Integridade | Alterar o preço no pedido |
| **R**epudiation | Não repúdio | "Não fui eu que comprei" |
| **I**nformation disclosure | Confidencialidade | Erro que mostra dados do banco |
| **D**enial of service | Disponibilidade | Milhares de logins por segundo |
| **E**levation of privilege | Autorização | Cliente virar administrador |

### Fronteiras de confiança

- Marque onde os dados passam de um lugar menos confiável para um mais confiável. É ali que se **valida**.

```
navegador ║ aplicação ║ banco de dados
          ^           ^
       fronteira   fronteira
```

### Tratar o risco

- **Reduzir**, **evitar**, **transferir** (seguro, terceiros) ou **aceitar** de forma consciente e registrada.

---

## 18.7 Ética e lei

- A mesma técnica serve para defender e atacar. A diferença está na **autorização**.
- Um teste de invasão legítimo tem **escopo**, **prazo** e **permissão por escrito**.
- No Brasil: art. 154-A do Código Penal (invasão de dispositivo), Marco Civil da Internet e **LGPD** (dados pessoais).
- Achou uma falha? Comunique em particular, dê prazo para a correção e não acesse dados além do necessário para demonstrá-la.

### Onde praticar legalmente

- máquinas virtuais em rede isolada;
- **OWASP Juice Shop**, **WebGoat** e **DVWA**, aplicações vulneráveis de propósito;
- **PortSwigger Web Security Academy** e plataformas de CTF;
- programas de recompensa (*bug bounty*), dentro das regras de cada um.

---

## Resumo

- Segurança protege confidencialidade, integridade e disponibilidade.
- Risco une probabilidade e impacto. Não existe risco zero.
- Os oito princípios orientam decisões em qualquer tecnologia.
- Modelar ameaças é perguntar de forma organizada o que pode dar errado.
- Sem autorização, não há teste: há crime.

## Exercícios

1. Um backup nunca testado afeta qual propriedade?
2. A aplicação esconde o botão "Excluir" de usuários comuns, mas não confere a permissão no servidor. Qual princípio falhou?
3. Aplique STRIDE a "enviar foto de perfil".

<details><summary>Respostas</summary>

1. Disponibilidade, e possivelmente integridade.
2. Mediação completa.
3. Exemplos: trocar a foto de outro (S/E), enviar arquivo malicioso (T/E), negar o envio (R), foto com localização embutida (I), arquivo gigante (D).
</details>

**Fontes:** Tanenbaum, §8.1; Kurose & Ross, §1.6 e §8.1. STRIDE, legislação e plataformas de prática foram complementados.

---

**Navegação:** ← [17. Operação e diagnóstico](17-operacao-e-diagnostico.md) · [Índice](00-indice.md) · [19. Criptografia](19-criptografia.md) →
