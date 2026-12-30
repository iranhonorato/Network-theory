# 23. Identidade e endpoints

**O que você vai aprender:** a proteger as contas e as máquinas de quem trabalha na loja, e a impedir que uma conta roubada vire a empresa inteira.
**Antes de começar:** menor privilégio ([capítulo 18](18-fundamentos-de-seguranca.md)), segmentação ([capítulo 22](22-firewalls-e-deteccao.md)) e permissões no Linux ([capítulo 9](09-fundamentos-de-sistemas.md)).

---

## 23.1 O login das 2h14

Às 2h14 de uma terça-feira, "Bob" entra na VPN. Usuário e senha corretos. Bob, porém, está dormindo. Compare os dois caminhos que um atacante tinha até o banco de dados:

```
Explorar uma falha:   Internet → falha no servidor → rede interna → banco
Usar uma conta:       Internet → VPN com a senha do Bob → banco
```

O segundo não dispara regra de firewall nem assinatura de IDS. A rede faz a pergunta que sabe fazer, "esta conversa é permitida?", e a resposta é sim. Por isso se diz que **a identidade é o novo perímetro**. As perguntas que faltam são outras:

1. **Quem** está pedindo, e com que grau de certeza?
2. **De qual aparelho**, e em que estado ele está?
3. **Precisa** disso, agora?

A primeira é sobre identidade, a segunda sobre ***endpoints*** (os aparelhos nas pontas), e a terceira sobre privilégio. O capítulo segue essa ordem.

---

## 23.2 Toda conta tem uma vida

A loja cresceu: contratou atendentes, um contador externo e um serviço de backup. Cada um tem uma conta, e nem todas são de pessoas:

| Conta | Exemplo | Como costuma dar errado |
|---|---|---|
| **Pessoal** | `ana` | Phishing, senha repetida |
| **Administrativa** | `ana-admin` | É o alvo principal: abre tudo |
| **De serviço** | A do backup | A senha nunca muda, e ninguém é dono |
| **De terceiros** | A do contador | Continua ativa depois do contrato |
| **De emergência** | `emergencia-1` | Vira de uso diário, por comodidade |

O risco cresce nas que ninguém lembra. Por isso a conta precisa de um ciclo de vida. Na **entrada**, recebe acesso conforme a função. Na **mudança**, e este é o passo esquecido, **perde** o acesso antigo. Um atendente que passou pelo financeiro e pelo estoque, e guardou tudo, acumula em dois anos mais poder que a diretoria. Na **saída**, é bloqueada no mesmo dia, incluindo sessões abertas, chaves SSH e tokens. E de tempos em tempos o responsável **revisa** quem ainda precisa de quê.

Fazer isso em quinze sistemas é impossível. Um diretório central com **SSO** (*Single Sign-On*, uma só entrada para vários sistemas) permite bloquear em um lugar só. Em troca, esse lugar se torna o alvo mais valioso da empresa e merece a proteção mais forte.

---

## 23.3 Provar quem é

Bob usava a mesma senha na VPN e em um fórum de fotografia, que vazou. Foi assim que o atacante entrou. A primeira medida é um **gerenciador de senhas**, que cria e guarda uma diferente para cada lugar.

A segunda é o **MFA** (*Multi-Factor Authentication*, autenticação por múltiplos fatores): além de algo que se **sabe**, algo que se **tem**, como o celular ou uma chave física. Só com a senha, o login das 2h14 teria parado ali. O capítulo 26 compara os fatores em detalhe. Aqui importa saber que eles não são iguais, porque os atacantes se adaptaram:

- **Página falsa que repassa.** A vítima digita senha e código em um site imitador, que os usa no verdadeiro em segundos. Contra isso, só fatores ligados ao **domínio**, como **passkeys** e chaves físicas: o navegador se recusa a usá-los no endereço errado, mesmo que a pessoa seja enganada.
- **Cansaço.** O atacante dispara dezenas de notificações, até alguém aprovar para que parem. Pedir a digitação de um número mostrado na tela resolve boa parte.
- **Roubo do cookie.** Depois do login, quem vale é a sessão. Um programa malicioso no notebook copia o cookie e dispensa senha e código. A defesa passa a ser o aparelho, assunto de 23.5.
- **O suporte.** "Perdi o celular, pode cadastrar este novo?" O procedimento precisa verificar a pessoa por outro canal.

Comece o MFA pelo que está exposto e pelos administradores. No SSH, use chaves com frase secreta. Troque senhas de fábrica **antes** de ligar o equipamento à rede. E dê às contas de serviço credenciais de curta duração, renovadas por máquina, nunca a senha de uma pessoa.

---

## 23.4 Poder só na medida e só na hora

Suponha que, apesar de tudo, a conta caia. O que decide o estrago é o que ela **podia**. Bob lia e-mail, navegava e administrava o banco com a mesma conta. Um anexo malicioso aberto por ela teria os poderes de administrador.

**Separar** é o primeiro passo: uma conta comum para o dia a dia, outra para administrar, usada só quando preciso. Depois, dar a cada papel o mínimo, em **cada camada**:

| Papel | Aplicação | Banco |
|---|---|---|
| Visitante | Ver produtos | Só leitura de `produtos` |
| Atendente | Ver pedidos | Leitura de `pedidos` |
| Administrador | Tudo | Escrita, com conta própria |

Por que repetir a restrição no banco, se a aplicação já a impõe? Porque a aplicação pode falhar. Se um visitante explorar uma injeção de SQL, encontrará uma conta que só lê produtos. É a defesa em profundidade.

Há um equilíbrio a achar. Papéis demais ficam impossíveis de administrar, e as pessoas pedem todos. Papéis de menos dão a cada um mais do que precisa.

No servidor, o `sudo` pode autorizar **um** comando, em vez de tudo. O sistema de publicação da loja só precisa reiniciá-la:

```
# /etc/sudoers.d/deploy  (edite com: visudo -f)
deploy ALL=(root) /usr/bin/systemctl restart loja
```

O passo seguinte é limitar o poder no **tempo**. No acesso ***just-in-time***, ninguém é administrador permanentemente: pede-se o privilégio por uma hora, com um motivo registrado. Às 2h14, a conta roubada não teria nenhum. Para operações críticas, como um reembolso alto, a **dupla autorização** exige que outra pessoa aprove. E um ***bastion***, máquina que serve de entrada única para administração, concentra MFA e registro de comandos em um só ponto. Ferramentas que reúnem tudo isso formam a categoria **PAM** (*Privileged Access Management*).

### O que o invasor procura ao entrar

Com uma conta comum em uma máquina, ele tenta **aumentar o privilégio**, e quase sempre usa descuidos, não genialidade: um programa desatualizado com falha local; um `sudo` permissivo demais; um arquivo com senha legível por todos; ou uma tarefa agendada que roda como `root` e executa um script que qualquer um pode alterar. Neste último caso, basta acrescentar uma linha e esperar.

Procure antes dele, na **sua** máquina:

```bash
sudo -l                                         # o que posso executar como root
find / -xdev -perm -4000 -type f 2>/dev/null    # programas que rodam com os poderes do dono
find /etc -xdev -type f -perm -o+w 2>/dev/null  # configurações que qualquer um altera
```

O segundo comando sempre mostra alguns resultados legítimos, como o próprio `sudo`. Investigue o que você não reconhece.

---

## 23.5 O aparelho na ponta

De nada serve autenticar Ana com perfeição se quem controla o notebook dela é outro. Reforçar um aparelho (*hardening*) é retirar dele o que facilita a vida do invasor:

- [ ] Atualizações automáticas do sistema, do navegador e dos programas
- [ ] Só os serviços necessários (`ss -tulpn`, `systemctl list-unit-files --state=enabled`)
- [ ] Firewall local ativo, também para IPv6
- [ ] **Disco cifrado**: um notebook perdido não vira um vazamento
- [ ] Bloqueio de tela
- [ ] Uso diário sem privilégio de administrador
- [ ] Macros de documentos vindos da Internet bloqueadas
- [ ] Inventário: não se protege o que não se sabe que existe

Cada item responde a uma situação concreta. O disco cifrado protege contra o roubo do aparelho **desligado**; não faz nada contra um programa malicioso, porque, com a máquina em uso, os dados já estão decifrados.

### Do arquivo ao comportamento

O antivírus tradicional compara arquivos com uma lista de ameaças conhecidas. Um arquivo novo passa. O **EDR** (*Endpoint Detection and Response*) observa **comportamentos**. Considere esta sequência no notebook da Ana:

```
leitor de e-mail → documento → shell → download → nova tarefa agendada
```

Cada passo, isolado, acontece todos os dias. Encadeados, em dez segundos, contam uma história que nenhum uso normal conta. O EDR pode **isolar** a máquina da rede e guardar o histórico para a investigação.

Ele não dispensa pessoas: alguém precisa ler os alertas. E seu agente roda com privilégios altos em todos os aparelhos, o que faz do painel dele, mais uma vez, um alvo que exige MFA e poucos administradores.

---

## 23.6 A mesma noite, com barreiras

Refaçamos a história. Ana abre um anexo malicioso. O que há entre ele e o banco de clientes?

| O invasor tenta | Encontra |
|---|---|
| Executar o anexo | Macros bloqueadas; EDR observando |
| Virar administrador da máquina | Usuário comum, sistema atualizado |
| Usar a senha de administrador local em outras máquinas | Senha **diferente** em cada uma |
| Alcançar o servidor | Segmentação (capítulo 22) |
| Entrar no servidor | MFA e bastion |
| Ler o banco | Conta com poucos privilégios |
| Enviar os dados | Filtro de saída e alerta |

Nenhuma linha é perfeita. Se cada uma detivesse apenas metade das tentativas, de forma independente, as sete deixariam passar menos de 1% (0,5⁷ ≈ 0,8%). Na prática elas não são totalmente independentes, e o número é só uma ilustração. Mas a ideia se sustenta: cada barreira gasta **tempo** do invasor e produz **sinais**.

---

## 23.7 Juntando identidade e aparelho

O **acesso condicional** transforma as três perguntas do início em uma decisão, a cada pedido:

| Quem | Aparelho | Pedido | Decisão |
|---|---|---|---|
| Ana, com MFA | Gerenciado e atualizado | Pedidos do dia | Permitir |
| Ana, com MFA | Pessoal | Pedidos do dia | Permitir no navegador, sem baixar |
| Ana, com MFA | Gerenciado | Exportar todos os clientes | Pedir nova autenticação e motivo |
| Ana, só senha | Desconhecido, em outro país | Qualquer | Negar e alertar |

A mesma pessoa recebe respostas diferentes conforme o contexto. É a confiança zero do capítulo 22 na prática. Cuidado apenas com regras tão rígidas que empurrem as pessoas para atalhos, como mandar a planilha para o e-mail pessoal.

---

## Resumo

- Uma conta válida atravessa o firewall. A identidade precisa ser protegida como um perímetro.
- Contas têm ciclo de vida, e o risco se acumula nas mudanças e nas esquecidas.
- Fatores ligados ao domínio resistem a páginas falsas; os demais ajudam, com limites.
- Privilégio menor, em cada camada e por tempo limitado, reduz o valor de uma conta roubada.
- Aparelhos atualizados, cifrados e observados protegem até a sessão já autenticada.

## Exercícios

1. Uma atendente passou para o marketing e manteve os dois acessos. Que risco isso cria, e em que momento o processo falhou?
2. Todas as máquinas têm a mesma senha de administrador local. O que acontece quando uma é invadida?
3. A loja ativou códigos por aplicativo para todos. Dê duas formas de o phishing ainda funcionar e uma defesa para cada.
4. No arquivo `sudoers` acima, o que mudaria se a linha terminasse em `ALL` em vez do comando? E se o usuário `deploy` pudesse alterar o arquivo que define o serviço `loja`?

<details><summary>Respostas</summary>

1. Acúmulo de privilégios: quem tomar a conta terá os dois acessos. Falhou a etapa de mudança, e a revisão periódica não percebeu.
2. O invasor usa a mesma senha em todas as outras. O movimento lateral é imediato.
3. Um site falso repassa o código na hora (defesa: passkey ou chave física). Um programa malicioso rouba o cookie já autenticado (defesa: proteger o aparelho, sessões curtas e nova autenticação em ações sensíveis).
4. Com `ALL`, `deploy` seria administrador completo. E, se puder alterar a definição do serviço, consegue o mesmo efeito: escreve ali o comando que quiser e o "reinicia" como `root`. O menor privilégio precisa incluir os arquivos que o comando usa.
</details>

## A seguir

O login das 2h14 deixou registros: na VPN, no servidor, no firewall. Estavam todos lá, em máquinas diferentes, e ninguém os leu até a manhã seguinte. O capítulo 24 trata de como juntar esses sinais e agir a tempo.

**Fontes:** Tanenbaum, §8.1.1 (menor autoridade, separação de privilégios e isolamento); Stuttard & Pinto, cap. 6 (autenticação) e cap. 8 (modelo de privilégios em camadas, papéis e dupla autorização); McDonald, cap. 9 (MFA) e cap. 14 (credenciais padrão). Ciclo de vida de contas, EDR e acesso condicional foram complementados; aprofunde com NIST SP 800-63 e SP 800-207, CIS Controls e MITRE ATT&CK.

---

**Navegação:** ← [22. Firewalls, detecção e arquitetura de defesa](22-firewalls-e-deteccao.md) · [Índice](00-indice.md) · [24. Defesa operacional](24-defesa-operacional.md) →
