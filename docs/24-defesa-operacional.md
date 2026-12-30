# 24. Defesa operacional

**O que você vai aprender:** a transformar registros em alertas, alertas em investigação e investigação em resposta, acompanhando um incidente do começo ao fim.
**Antes de começar:** logs e linha de base ([capítulo 17](17-operacao-e-diagnostico.md)), taxa-base ([capítulo 22](22-firewalls-e-deteccao.md)) e contas ([capítulo 23](23-identidade-e-endpoints.md)).

---

## 24.1 Os sinais estavam lá

Reconstruída no dia seguinte, a madrugada foi assim:

```
02:10  VPN        200 falhas de login na conta bob, de 198.51.100.9
02:14  VPN        login com sucesso, mesma origem
02:15  servidor   conta administrativa "suporte2" criada
02:20  firewall   2 GB enviados para 203.0.113.77
```

Quatro linhas, em três máquinas. Nenhuma, sozinha, tiraria alguém da cama: pessoas erram senhas, entram à noite, criam contas, enviam arquivos. **Juntas**, em dez minutos, contam uma invasão.

A defesa operacional existe para fazer essa junção em tempo útil:

```
preparar → coletar → detectar → investigar → responder → aprender
   ^                                                        |
   +--------------------------------------------------------+
```

A meta não é impedir tudo, e sim perceber cedo e limitar o dano. Medem-se dois tempos: o **MTTD**, tempo médio até detectar, e o **MTTR**, até responder. (Algumas equipes usam o R para *recuperar*; combine a definição.) Naquela noite, o primeiro foi de sete horas.

---

## 24.2 Coletar antes de precisar

Um registro que não existia no momento do fato não pode ser criado depois. O que vale a pena guardar é o que responde às perguntas de uma investigação:

| Fonte | Responde |
|---|---|
| Autenticação (SSO, VPN, SSH) | Quem entrou, de onde, com qual fator |
| Firewall e fluxos | Quem falou com quem, e quanto |
| DNS | Que nomes cada máquina consultou |
| Aparelhos (EDR) | Que processos rodaram |
| Aplicação | Quem fez o quê: logins, trocas de senha, pagamentos, exportações, acessos **negados**, mudanças de permissão |

Cada linha precisa, no mínimo, de horário, origem e conta. Os horários devem vir de relógios sincronizados por NTP, de preferência em UTC. Se o firewall estivesse sete minutos adiantado, os 2 GB teriam saído "depois" de o invasor sair, e a história seria outra.

O invasor também conhece os registros, e costuma apagá-los. Por isso eles seguem, na hora, para um servidor **separado**, que só aceita **acrescentar**. Se ficam em um banco, a aplicação recebe apenas a permissão de inserir. A leitura também é restrita, e senhas, tokens e números de cartão nunca são gravados: um log descuidado é um presente para quem o alcança.

Quanto tempo guardar? Invasões às vezes são descobertas meses depois, o que pede prazos longos. Dados pessoais não podem ficar guardados sem finalidade, o que pede prazos curtos. A resposta deve ser uma decisão escrita. E crie um alerta para quando uma fonte **parar** de enviar: o silêncio também é um sinal.

---

## 24.3 Juntar as peças

Um **SIEM** (*Security Information and Event Management*) recebe registros de muitas fontes e faz três coisas com eles. **Normaliza**: `src_ip`, `client` e `origem` viram o mesmo campo. **Correlaciona**: relaciona eventos da mesma conta, máquina ou período. E **alerta**, além de permitir pesquisas.

A correlação parece mágica até ser escrita. A regra "várias falhas seguidas de um sucesso" cabe em poucas linhas:

```python
from collections import defaultdict, deque

JANELA, LIMITE = 600, 5        # 10 minutos, 5 falhas

def detectar(eventos):
    """eventos: (segundo, origem, conta, sucesso), em ordem de tempo."""
    falhas = defaultdict(deque)
    for t, origem, conta, sucesso in eventos:
        fila = falhas[origem]
        while fila and t - fila[0] > JANELA:
            fila.popleft()             # esquece falhas antigas
        if not sucesso:
            fila.append(t)
        elif len(fila) >= LIMITE:
            yield f"ALERTA: {origem} entrou como {conta} após {len(fila)} falhas"

eventos = [(i * 10, "198.51.100.9", "bob", False) for i in range(6)]
eventos += [(30, "192.168.0.10", "ana", False), (70, "192.168.0.10", "ana", True),
            (80, "198.51.100.9", "bob", True)]

for alerta in detectar(sorted(eventos)):
    print(alerta)
# ALERTA: 198.51.100.9 entrou como bob após 6 falhas
```

Para cada origem, a regra mantém as falhas dos últimos dez minutos. Ana errou uma vez e entrou: abaixo do limite, silêncio. A outra origem acumulou seis falhas antes de acertar.

Toda regra tem um contorno, e conhecê-lo faz parte de escrevê-la. Se o atacante usar uma origem diferente a cada tentativa, nenhuma acumula cinco falhas. É preciso contar também **por conta**. E, se ele testar uma única senha em mil contas, nenhuma conta acumula falhas. Aí se contam contas distintas por período.

---

## 24.4 Alertas que alguém consegue atender

Lembre a taxa-base: detectar mais, sem cuidado, produz só mais ruído. Os alertas valiosos são os que quase não têm explicação inocente.

Na loja, os melhores vêm da **própria aplicação**, porque só ela sabe o que é **impossível**. O formulário traz um campo oculto com o número do produto. Nenhum cliente comum consegue alterá-lo pela tela. Se ele chegar modificado, alguém está mexendo nos pedidos à mão. Um produto genérico de segurança não teria como saber disso.

Regras de rede ainda têm seu lugar. Este é um exemplo clássico do Snort:

```
alert icmp $EXTERNAL_NET any -> $HOME_NET any (msg:"ICMP PING NMAP"; dsize:0; itype:8;)
```

Lê-se: avise quando chegar, de fora para dentro, um ICMP do tipo 8 (*echo request*) sem conteúdo, que era a marca do `nmap`. Mostra a força e a fraqueza das assinaturas: precisa e barata, mas contornada por quem acrescentar um byte.

Um alerta útil diz **o que** aconteceu, **por que** importa, quem, onde e quando, a **gravidade** conforme o ativo atingido, e qual é o **primeiro passo** de quem o recebe. Ao recebê-lo, faz-se a **triagem**, com três saídas possíveis:

- **verdadeiro positivo**: abre-se um incidente;
- **falso positivo**: ajusta-se a regra, para que não se repita;
- **atividade legítima incomum**: registra-se, talvez com uma exceção **com prazo**.

E como saber se as regras funcionam? Teste-as. Simule o comportamento no laboratório e veja se o alerta chega. A base **MITRE ATT&CK**, um catálogo público de técnicas observadas em ataques reais, ajuda a perceber o que você **não** detecta.

---

## 24.5 Investigar

Voltemos à madrugada, agora com o alerta funcionando. Quem o recebe precisa responder, nesta ordem: é verdadeiro? Por onde entraram? Que contas e máquinas foram atingidas? O que foi acessado? E a mais urgente: **ainda estão aqui?**

A ferramenta principal é a **linha do tempo**, que reúne todas as fontes:

| Hora (UTC) | Fonte | Fato |
|---|---|---|
| 02:10 | VPN | 200 falhas na conta `bob`, de `198.51.100.9` |
| 02:14 | VPN | Login de `bob`, mesma origem |
| 02:15 | Servidor | Conta `suporte2` criada por `bob` |
| 02:20 | Firewall | 2 GB para `203.0.113.77` |

Cada fato leva a outros. **Pivotar** é pegar um dado e procurá-lo em **todas** as fontes. O endereço `203.0.113.77` aparece em algum outro lugar? Aparece: o computador do estoque falou com ele três dias antes. A história não começou às 2h10.

Duas disciplinas evitam conclusões erradas. Separe **fato** ("houve login às 02:14") de **hipótese** ("a senha veio do vazamento do fórum"), por escrito, em colunas diferentes. E procure o que **contraria** sua hipótese. As 200 falhas, por exemplo, não combinam com alguém que já tinha a senha. Talvez testasse variações da senha vazada.

---

## 24.6 Preservar evidências

Investigar altera o que se investiga. Um administrador que entra na máquina invadida "para dar uma olhada" muda horários de arquivos, sobrescreve memória e ainda digita sua senha em um computador hostil.

A regra é coletar primeiro o que some primeiro, a **ordem de volatilidade**: memória, processos e conexões; depois arquivos temporários; depois o disco; por fim, registros remotos e cópias de segurança, que podem esperar. Daí um conselho contraintuitivo: na dúvida, **isole a máquina da rede sem desligá-la**. Desligar apaga a memória, onde podem estar o programa do invasor e as chaves dele.

Trabalhe em cópias e guarde o original. Calcule o **hash** na coleta e guarde-o em outro lugar; ele prova depois que nada mudou:

```bash
sha256sum imagem-disco.raw | tee imagem-disco.sha256
sha256sum -c imagem-disco.sha256          # confere mais tarde
```

Se houver chance de processo judicial, registre a **cadeia de custódia** (quem coletou, quando, onde ficou, quem teve acesso) e envolva cedo o jurídico e peritos.

---

## 24.7 Responder

A resposta costuma ser organizada em seis fases:

1. **Preparação**, antes de tudo: contatos, cópias de segurança, papéis.
2. **Identificação**: é um incidente? Qual a extensão?
3. **Contenção**: isolar máquinas, bloquear contas, **encerrar sessões**.
4. **Erradicação**: remover a **causa**, não só o sintoma.
5. **Recuperação**: restaurar e vigiar de perto.
6. **Lições**: o que mudar, sem caça às bruxas.

(A revisão mais recente do guia do NIST, de 2025, reorganiza essas atividades segundo as funções do seu *Cybersecurity Framework*. O conteúdo é parecido, e as seis fases continuam úteis como roteiro.)

### O dilema da contenção

São 2h30. Bob, agora acordado, pode bloquear a conta já. Mas viu a `suporte2`, e desconfia que haja outros acessos. Se agir só sobre o que conhece, avisa o invasor, que usará a porta que Bob ainda não achou. Se esperar para mapear tudo, os dados continuam saindo. A regra prática: com destruição ou vazamento **em curso**, contenha já, com o que se sabe. Sem isso, algumas horas de observação discreta podem valer a pena, e a decisão deve ser de alguém com autoridade para tomá-la.

Mesmo em uma equipe pequena, convém dividir papéis: quem **coordena** e decide, quem **investiga**, quem **anota** ações e horários e quem **fala** com clientes e direção. Quem está com as mãos no teclado não deveria estar também ao telefone.

### Roteiro (*playbook*): conta comprometida

- [ ] Encerrar todas as sessões e trocar a senha
- [ ] Conferir os fatores de MFA: o invasor pode ter cadastrado o dele
- [ ] Revogar tokens, chaves SSH e senhas de aplicativo
- [ ] Procurar regras de encaminhamento no e-mail
- [ ] Listar o que a conta fez desde o primeiro acesso suspeito
- [ ] Verificar contas criadas ou alteradas por ela
- [ ] Buscar a mesma origem em outras contas

O primeiro item tem uma armadilha: em muitos sistemas, trocar a senha **não** encerra as sessões abertas. O invasor continua, com o cookie que já tem.

Certas reações podem ser automáticas, como tornar as respostas cada vez mais lentas para uma origem suspeita ou exigir novo login. Ganham tempo. Mas pense em quem mais pode acioná-las: um bloqueio de conta após cinco erros permite que qualquer um tranque Carla para fora.

### Comunicar

Tenha um canal **fora** do ambiente invadido, pois o atacante pode estar lendo o e-mail. No Brasil, a LGPD exige comunicar à **ANPD** (Autoridade Nacional de Proteção de Dados) e às pessoas afetadas os incidentes que possam causar risco ou dano relevante. O regulamento em vigor fixa o prazo de **três dias úteis** a partir do conhecimento de que dados pessoais foram afetados, com contagem em dobro para agentes de pequeno porte. Confirme a regra vigente com o jurídico **antes** de precisar dela.

### Cópias de segurança

Se o ataque for de *ransomware*, tudo dependerá disto. A regra **3-2-1**: **três** cópias, em **dois** tipos de mídia, **uma** fora do local, e desconectada. Desconectada porque o *ransomware* procura e cifra as cópias que alcança. E **teste a restauração**: uma cópia nunca restaurada é uma esperança, não um plano.

---

## 24.8 Ensaiar

Em um **exercício de mesa**, a equipe se senta por uma hora e discute um cenário: "são 3h de domingo, e os arquivos estão cifrados. Quem liga para quem?". Ninguém toca em um computador. Mesmo assim, costumam aparecer o telefone desatualizado, a senha da cópia guardada dentro do sistema cifrado e a decisão que ninguém presente pode tomar. É melhor descobrir em uma terça à tarde.

---

## Resumo

- Fatos isolados parecem inocentes; a correlação revela a história.
- Registros valem quando centralizados, sincronizados e fora do alcance do invasor.
- Os melhores alertas descrevem o que é impossível no uso normal.
- Investigar é montar uma linha do tempo e separar fato de hipótese.
- Preserve primeiro o que some primeiro; contenha sem desligar.
- Papéis, contatos e cópias testadas são decididos antes do incidente.

## Exercícios

1. Por que desligar imediatamente um servidor invadido pode atrapalhar? Em que situação você o faria mesmo assim?
2. Bob trocou a senha da conta, e o invasor continuou nela. Dê três explicações.
3. Descreva um ataque que escapa da regra em Python e a mudança que o detectaria.
4. Os registros de um servidor pararam às 02:16, logo após a criação de um administrador. O que você pensa e o que faz?
5. Reescreva como fato e hipótese: "o contador vazou os dados, porque a conta dele acessou o servidor às 3h".

<details><summary>Respostas</summary>

1. Perde-se a memória, com processos, conexões e talvez chaves. Se houver destruição em curso, como arquivos sendo cifrados, e não for possível isolar a máquina, desligar pode ser o menor mal.
2. A sessão já aberta continuou válida; havia um token ou chave SSH; ele cadastrou um segundo fator próprio ou usa outra conta que criou.
3. Muitas origens contra a mesma conta: contar falhas também por conta. Ou uma senha em muitas contas: contar contas distintas com falha por período.
4. O invasor pode ter desligado o registro. Trate como parte do incidente, isole a máquina e use a cópia central, o firewall e as demais fontes.
5. Fato: a conta do contador acessou o servidor às 3h. Hipóteses: foi ele; alguém usou a senha dele; foi uma tarefa automática. Falta ainda verificar se algum dado saiu.
</details>

## A seguir

A rede está protegida, e há alguém vigiando. No entanto, a regra 2 do firewall diz "Internet → loja, porta 443: permitir". Ela precisa dizer isso, ou não há loja. Por essa porta aberta passa agora todo o resto do livro.

**Fontes:** Stuttard & Pinto, cap. 2 (registros, alertas e reação a ataques) e cap. 18 (tabela de registros só com `INSERT`); McDonald, cap. 5 (monitoramento) e cap. 11 (trilhas de auditoria); Kurose & Ross, §8.9.2 (IDS, sensores e a regra do Snort); Tanenbaum, §8.3. SIEM, triagem, evidências e resposta foram complementados: NIST SP 800-61 (revisões 2 e 3), RFC 3227, MITRE ATT&CK, LGPD e Resolução CD/ANPD nº 15/2024 (consultada por meio de resumos, não do texto oficial).

---

**Navegação:** ← [23. Identidade e endpoints](23-identidade-e-endpoints.md) · [Índice](00-indice.md) · [25. Segurança Web: fundamentos](25-seguranca-web-fundamentos.md) →
