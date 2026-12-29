# 23. Identidade e endpoints

**Neste capítulo:** proteger as contas e as máquinas que ficam atrás do firewall.
**Pré-requisito:** [capítulo 22](22-firewalls-e-deteccao.md). A rede está segmentada, mas quem usa uma **conta válida** em uma **máquina autorizada** passa pelas regras. É aí que muitas invasões avançam.

---

## 23.1 A identidade é o novo perímetro

Compare dois caminhos até o banco da loja:

```
Explorar uma falha:   Internet → falha no servidor → rede interna → banco
Usar uma conta:       Internet → VPN com a senha do Bob → banco
```

O segundo não dispara regra de firewall nem assinatura de IDS. Três perguntas orientam a defesa:

1. **Quem** está pedindo? (identidade)
2. **De onde**, isto é, de qual aparelho e em que estado? (endpoint)
3. **Precisa** disso agora? (privilégio)

---

## 23.2 Tipos de conta

| Conta | Exemplo | Risco típico |
|---|---|---|
| **Pessoal** | `ana@loja` | Phishing, senha repetida |
| **Administrativa** | `ana-admin` | Alvo principal: abre tudo |
| **De serviço** | Backup, integração | Senha que nunca muda, sem dono |
| **De terceiros** | Suporte, contador | Esquecida depois do contrato |
| **De emergência** (*break-glass*) | `emergencia-1` | Usada no dia a dia por comodidade |

### Ciclo de vida

- **Entrada**: acesso conforme a função.
- **Mudança**: ao trocar de área, **remova** o acesso antigo. Sem isso, os privilégios só acumulam.
- **Saída**: bloquear no mesmo dia, incluindo sessões abertas, chaves SSH e tokens.
- **Revisão periódica**: o responsável confirma quem ainda precisa.

Um diretório central com **SSO** ajuda: um único lugar para bloquear. Em troca, ele se torna um alvo crítico.

---

## 23.3 Credenciais

- **Gerenciador de senhas** para todos: senhas longas e únicas.
- **MFA em tudo que é exposto**: e-mail, VPN, nuvem, administração. Comece pelos administradores, com passkeys ou chaves físicas.
- **SSH com chaves**, protegidas por frase secreta, sem login direto de `root`.
- **Senhas de fábrica** trocadas antes de ligar o equipamento à rede. Robôs procuram instalações com a configuração padrão o tempo todo.
- **Contas de serviço**: credenciais de curta duração, renovadas automaticamente; nunca a senha de uma pessoa.

### Quando o atacante contorna o MFA

| Técnica | Defesa |
|---|---|
| Site falso que repassa o código na hora | Passkey ou chave física (ligadas ao domínio) |
| Insistir em notificações até alguém aceitar | Pedir a digitação de um número; limitar tentativas |
| Roubar o **cookie de sessão** já autenticado | Proteger o endpoint, sessões curtas, reautenticação |
| Convencer o suporte a trocar o fator | Procedimento de verificação por outro canal |

---

## 23.4 Privilégios

O **menor privilégio** é um dos oito princípios do capítulo 18: cada parte recebe autoridade suficiente para sua tarefa e nada mais. Se for tomada, o invasor ganha pouco.

### Uma matriz, várias camadas

Defina o privilégio de cada papel em **cada** camada, não só na aplicação:

| Papel | Servidor de aplicação | Aplicação | Banco |
|---|---|---|---|
| Visitante | Páginas públicas | Ver produtos | Só leitura de `produtos` |
| Atendente | `/atendimento` | Ver pedidos | Leitura de `pedidos` |
| Administrador | `/admin` | Tudo | Escrita, com conta própria |

- Se a camada de cima falhar, a de baixo ainda limita.
- **Papéis demais** ficam impossíveis de administrar; **papéis de menos** dão a cada pessoa mais do que ela precisa. Busque o meio-termo.
- **Dupla autorização**: para operações críticas, uma pessoa pede e outra aprova. Assim, uma conta roubada não basta.

### No dia a dia

- Conta comum para e-mail e navegação; conta **separada** para administrar.
- `sudo` com comandos específicos em vez de acesso total:

```
# /etc/sudoers.d/deploy  (edite com: visudo -f)
deploy ALL=(root) /usr/bin/systemctl restart loja
```

- **Acesso sob demanda** (*just-in-time*): o privilégio é concedido por uma hora, com motivo registrado.
- **Bastion**: um único ponto de entrada administrativo, com MFA e gravação de comandos.
- **PAM** é a categoria de ferramentas que reúne cofre de senhas, acesso temporário e gravação.

### Aumento de privilégio

Depois do acesso inicial, o invasor procura:

- programa desatualizado com falha local;
- `sudo` permissivo demais;
- arquivo com senha legível por todos;
- tarefa agendada de `root` que executa um script que ele pode alterar.

Confira na **sua** máquina:

```bash
sudo -l                                         # o que posso executar como root
find / -xdev -perm -4000 -type f 2>/dev/null    # programas que rodam com o dono do arquivo
find /etc -xdev -type f -perm -o+w 2>/dev/null  # configurações que qualquer um altera
```

---

## 23.5 Protegendo o endpoint

**Endpoint** é o aparelho na ponta: notebook, servidor, celular.

### Reforço (*hardening*)

- [ ] Atualizações automáticas de sistema, navegador e programas
- [ ] Só os serviços necessários (`ss -tulpn`, `systemctl list-unit-files --state=enabled`)
- [ ] Firewall local ativo, também para IPv6
- [ ] **Disco cifrado**: um notebook perdido não vira vazamento
- [ ] Bloqueio de tela
- [ ] Usuário comum sem privilégio de administrador
- [ ] Macros de documentos da Internet bloqueadas
- [ ] Inventário: não se protege o que não se conhece

### Antivírus e EDR

| | Antivírus tradicional | EDR |
|---|---|---|
| Olha | Arquivos | Comportamento: processos, conexões, comandos |
| Detecta | O que já é conhecido | Também sequências suspeitas |
| Responde | Remove o arquivo | Isola a máquina, guarda o histórico |

Exemplo de sequência suspeita:

```
leitor de e-mail → documento → shell → download → nova tarefa agendada
```

Cada passo isolado pode ser normal. Juntos, não.

- O EDR exige **quem leia** os alertas, e seu agente tem privilégio alto: mantenha-o atualizado e restrinja seu painel.

---

## 23.6 Freando o movimento lateral

A Ana abriu um anexo malicioso. O que impede o invasor de chegar ao banco?

| Etapa do invasor | Barreira |
|---|---|
| Executar o anexo | Macros bloqueadas, EDR |
| Virar administrador local | Usuário comum, sistema atualizado |
| Reaproveitar a senha de administrador em outras máquinas | Senha local **diferente** em cada uma |
| Alcançar o servidor | Segmentação (capítulo 22) |
| Entrar no servidor | MFA, bastion |
| Ler o banco | Conta com menor privilégio |
| Enviar os dados | Filtro de saída e alerta |

Nenhuma barreira é perfeita. Cada uma dá **tempo** e gera **sinais** para a equipe de defesa.

---

## 23.7 Acesso condicional

Une identidade e endpoint em uma decisão, que é a base do *zero trust*:

| Identidade | Aparelho | Pedido | Decisão |
|---|---|---|---|
| Ana, MFA | Gerenciado e atualizado | Pedidos do dia | Permitir |
| Ana, MFA | Pessoal | Pedidos do dia | Permitir só no navegador, sem download |
| Ana, MFA | Gerenciado | Exportar todos os clientes | Pedir nova autenticação e motivo |
| Ana, senha só | Desconhecido, outro país | Qualquer | Negar e alertar |

---

## Resumo

- Conta válida passa pelo firewall; por isso, identidade é perímetro.
- Contas têm ciclo de vida. O risco cresce nas esquecidas.
- Separe conta comum e administrativa, e conceda privilégio por tempo limitado.
- Endpoint seguro: atualizado, cifrado, com poucos privilégios e observado.

## Exercícios

1. O Bob mudou de Finanças para Marketing e manteve os dois acessos. Qual é o problema?
2. Todas as máquinas têm a mesma senha de administrador local. O que acontece se uma for invadida?
3. A empresa ativou códigos por aplicativo para todos. O phishing deixou de ser um problema?

<details><summary>Respostas</summary>

1. Acúmulo de privilégios. Quem tomar a conta do Bob terá os dois acessos. Falta remover na mudança e revisar periodicamente.
2. O invasor usa a mesma senha em todas: movimento lateral imediato.
3. Não. Um site falso pode repassar o código na hora, e o cookie de sessão pode ser roubado. Passkeys resistem ao primeiro caso; proteger o endpoint, ao segundo.
</details>

**Fontes:** Tanenbaum, §8.1.1 (menor autoridade, separação de privilégios e isolamento); Stuttard & Pinto, cap. 6 (autenticação) e cap. 8 (modelo de privilégios em camadas, papéis e dupla autorização); McDonald, cap. 9 (MFA) e cap. 14 (credenciais padrão). Ciclo de vida de contas, EDR e acesso condicional foram complementados; aprofunde com NIST SP 800-63 (identidade digital), NIST SP 800-207 (*zero trust*), CIS Controls e a base MITRE ATT&CK.

---

**Navegação:** ← [22. Firewalls, detecção e arquitetura de defesa](22-firewalls-e-deteccao.md) · [Índice](00-indice.md) · [24. Defesa operacional](24-defesa-operacional.md) →
