# 24. Defesa operacional

**Neste capítulo:** transformar registros em alertas, alertas em investigação e investigação em resposta.
**Pré-requisito:** [capítulo 23](23-identidade-e-endpoints.md). Firewall, IDS, identidade e endpoints produzem sinais. Alguém precisa juntá-los e agir.

---

## 24.1 O ciclo

```
preparar → coletar → detectar → investigar → responder → aprender
   ^                                                        |
   +--------------------------------------------------------+
```

- **MTTD**: tempo médio até **detectar**. **MTTR**: tempo médio até **responder** (algumas equipes usam o R para *recuperar*; combine a definição).
- A meta não é impedir tudo. É perceber cedo e limitar o dano.

---

## 24.2 Registros centralizados

### O que coletar

| Fonte | Responde |
|---|---|
| Autenticação (SSO, VPN, SSH) | Quem entrou, de onde, com qual fator |
| Firewall e fluxos de rede | Quem falou com quem, quanto |
| DNS | Quais nomes cada máquina consultou |
| Endpoints (EDR) | Quais processos rodaram |
| Aplicação | Quem fez o quê: trocas de senha, exportações, erros |
| Nuvem | Quem mudou qual configuração |

Na aplicação, registre no mínimo:

- todo evento de autenticação: sucesso, falha, troca de senha;
- transações importantes, como pagamentos e transferências;
- acessos **negados** pelo controle de permissão;
- pedidos com sinais evidentes de ataque;
- **mudanças de permissão** e **contas novas**.

Cada registro traz, ao menos, **horário, IP de origem e conta**.

### Como coletar

- Horário sincronizado por **NTP**, para comparar máquinas, de preferência em UTC.
- Cópia em servidor **separado**, que só aceite **acrescentar** registros, pois o invasor apaga os locais. Se os registros ficam em um banco, dê à aplicação apenas `INSERT` na tabela.
- Restrinja também a **leitura**: um log com tokens de sessão é uma mina de ouro para o atacante.
- Nunca grave senhas, tokens ou cartões.
- Defina a **retenção**. Invasões podem ser descobertas meses depois; dados pessoais, porém, não podem ficar guardados sem finalidade.
- **Alerte quando uma fonte parar** de enviar. Silêncio também é sinal.

---

## 24.3 SIEM: juntar as peças

Um **SIEM** faz quatro coisas:

1. **recebe** registros de várias fontes;
2. **normaliza**: `src_ip`, `client` e `origem` viram o mesmo campo;
3. **correlaciona** eventos por usuário, máquina e tempo;
4. **alerta** e permite pesquisar.

### Exemplo de correlação

```
02:10  200 falhas de login de 198.51.100.9
02:14  login com sucesso, mesma origem
02:15  novo administrador criado
02:20  2 GB enviados para fora
```

Separados, parecem detalhes. Juntos, contam uma invasão.

### A regra em código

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

eventos = [(i * 10, "198.51.100.9", "ana", False) for i in range(6)]
eventos += [(30, "192.168.0.10", "bob", False), (70, "192.168.0.10", "bob", True),
            (80, "198.51.100.9", "ana", True)]

for alerta in detectar(sorted(eventos)):
    print(alerta)
# ALERTA: 198.51.100.9 entrou como ana após 6 falhas
```

- O Bob errou uma vez e entrou: normal, sem alerta.
- **Limite da regra:** um atacante que use uma origem por tentativa escapa. Por isso se correlaciona também por **conta**.

---

## 24.4 Alertas que alguém consegue atender

### Anomalias que valem um alerta

| Tipo | Exemplo |
|---|---|
| **De uso** | Muitos pedidos de um só IP ou usuário |
| **De negócio** | Número incomum de transferências para a mesma conta |
| **Ataque conhecido** | Texto típico de injeção em um parâmetro |
| **Impossível para usuário comum** | Um campo **oculto** ou um cookie chegou alterado |

- O último tipo é o mais valioso. Só a **própria aplicação** sabe o que é impossível nela; por isso, seus alertas têm bem menos alarmes falsos que os de um produto genérico.
- **Agrupe** eventos relacionados em um só alerta.

### Assinaturas de rede

Um exemplo clássico de regra do Snort:

```
alert icmp $EXTERNAL_NET any -> $HOME_NET any (msg:"ICMP PING NMAP"; dsize:0; itype:8;)
```

Leia assim: avise quando um ICMP vier de fora para dentro, do tipo 8 (*echo request*) e com carga vazia, que era a marca do `nmap`.

- Com sensores em vários pontos (borda, DMZ, rede interna), cada um analisa menos tráfego, e a posição do alerta já diz até onde o ataque chegou.

### Volume e qualidade

Lembre a taxa-base (capítulo 22): poucos ataques entre muitos eventos geram muitos alarmes falsos.

Um bom alerta traz:

- **o que** aconteceu e **por que** importa;
- quem, onde e quando;
- **gravidade**, considerando o ativo atingido;
- o **primeiro passo** de quem o recebe.

### Triagem

| Resultado | Ação |
|---|---|
| **Verdadeiro positivo** | Abrir incidente |
| **Falso positivo** | Ajustar a regra |
| **Atividade legítima incomum** | Registrar; talvez criar exceção **com prazo** |

- **Teste** suas detecções: simule o comportamento no laboratório e veja se o alerta chega.
- A base **MITRE ATT&CK** lista técnicas reais e ajuda a ver o que você **não** detecta.

---

## 24.5 Investigação

Parta do alerta e responda:

1. É verdadeiro?
2. Qual foi a **entrada**?
3. Quais **contas e máquinas** foram atingidas?
4. O que foi acessado ou enviado?
5. O invasor **ainda está** aqui?

### Linha do tempo

| Hora (UTC) | Fonte | Fato |
|---|---|---|
| 01:52 | E-mail | Ana recebe link falso |
| 02:14 | VPN | Login da Ana de `198.51.100.9` |
| 02:15 | Diretório | Conta `suporte2` criada |
| 02:20 | Firewall | 2 GB para `203.0.113.77` |

- **Pivotar**: pegue um dado (`203.0.113.77`) e procure-o em **todas** as fontes. Alguma outra máquina falou com ele?
- Separe **fato** ("houve login às 02:14") de **hipótese** ("a senha veio do phishing").
- Cuidado com o viés: busque também o que **contraria** sua hipótese.

---

## 24.6 Preservação de evidências

Evidência serve para entender o caso e, às vezes, para um processo judicial.

### Ordem de volatilidade

Colete primeiro o que some primeiro:

1. memória, processos e conexões;
2. arquivos temporários;
3. disco;
4. registros remotos e backups.

### Cuidados

- Na dúvida, **isole da rede sem desligar**: a memória some com a energia.
- Trabalhe em **cópias**. Guarde o original.
- Calcule o **hash** no momento da coleta e guarde-o em outro lugar:

```bash
sha256sum imagem-disco.raw | tee imagem-disco.sha256
sha256sum -c imagem-disco.sha256          # confere depois
```

- **Cadeia de custódia**: quem coletou, quando, onde ficou, quem teve acesso.
- Não "dê uma olhada" na máquina invadida com a conta de administrador: você altera evidências e expõe a senha.
- Se houver chance de processo, envolva cedo o jurídico e peritos.

---

## 24.7 Resposta a incidentes

### Reação automática

Alguns controles podem agir antes de alguém ler o alerta:

- responder cada vez mais **devagar** a uma origem suspeita;
- encerrar a sessão e exigir novo login;
- bloquear temporariamente a conta ou o IP.

Isso não vence um atacante paciente, mas afasta os demais e **ganha tempo**. Cuidado com bloqueios que o próprio atacante possa provocar contra clientes legítimos.

### As seis fases

1. **Preparação**: contatos, backups, papéis definidos.
2. **Identificação**: é mesmo um incidente? Qual a extensão?
3. **Contenção**: isolar máquinas, bloquear contas, **encerrar sessões**.
4. **Erradicação**: remover a **causa**, não só o sintoma.
5. **Recuperação**: restaurar e vigiar de perto.
6. **Lições**: o que mudar, sem caça às bruxas.

> **Dilema da contenção.** Agir cedo demais avisa o invasor antes de você conhecer todos os acessos dele. Agir tarde aumenta o dano. Se há destruição ou vazamento em curso, contenha já.

### Papéis

| Papel | Faz |
|---|---|
| **Coordenação** | Decide prioridades e distribui tarefas |
| **Técnico** | Investiga e contém |
| **Registro** | Anota ações e horários |
| **Comunicação** | Fala com direção, clientes, autoridades |

### Playbook: conta comprometida

- [ ] Encerrar todas as sessões e trocar a senha
- [ ] Conferir e refazer os fatores de MFA
- [ ] Revogar tokens, chaves SSH e senhas de aplicativo
- [ ] Procurar regras de encaminhamento no e-mail
- [ ] Listar o que a conta fez desde o primeiro acesso suspeito
- [ ] Verificar contas criadas ou alteradas por ela
- [ ] Buscar a mesma origem em outras contas

### Comunicação

- Tenha um canal **fora** do ambiente invadido. O atacante pode ler seu e-mail.
- A LGPD exige comunicar à **ANPD** e aos titulares os incidentes com risco ou dano relevante. O prazo regulamentar é curto, então confirme a regra vigente **antes** de precisar dela.

### Backups: regra 3-2-1

- **3** cópias, em **2** mídias, **1** fora do local e desconectada.
- **Teste a restauração.** Ransomware procura e cifra backups acessíveis.

---

## 24.8 Treinar antes

- **Exercício de mesa**: a equipe se reúne e discute um cenário. "São 3h de domingo e os arquivos estão cifrados. Quem liga para quem?"
- Costuma revelar o telefone desatualizado, o backup inacessível e a decisão que ninguém pode tomar.

---

## Resumo

- Registros valem quando centralizados, sincronizados e protegidos.
- O SIEM correlaciona; pessoas decidem.
- Investigar é montar uma linha do tempo separando fato de hipótese.
- Preserve evidências começando pelo mais volátil.
- Plano, papéis e backups testados fazem a diferença no pior dia.

## Exercícios

1. Por que desligar imediatamente um servidor invadido pode atrapalhar?
2. Você trocou a senha de uma conta comprometida e o atacante continuou nela. Como?
3. A regra em Python alerta por origem. Descreva um ataque que escapa e uma melhoria.
4. Os registros de um servidor pararam às 02:16, logo após a criação de um administrador. O que pensar?

<details><summary>Respostas</summary>

1. Perde-se a memória, com processos, conexões e talvez chaves.
2. A sessão já aberta, um token ou uma chave SSH continuaram válidos. É preciso revogar todos.
3. Tentativas distribuídas por muitas origens contra a mesma conta. Conte também falhas por conta; para pulverização, conte contas distintas por período.
4. O invasor pode ter desligado o registro. Trate como parte do incidente e use a cópia central e outras fontes.
</details>

**Fontes:** Stuttard & Pinto, cap. 2 (registros de auditoria, alertas e reação a ataques) e cap. 18 (tabela de registros só com `INSERT`); McDonald, cap. 5 (monitoramento) e cap. 11 (trilhas de auditoria); Kurose & Ross, §8.9.2 (IDS, sensores e a regra do Snort); Tanenbaum, §8.3. SIEM, triagem, evidências e fases da resposta foram complementados: NIST SP 800-61 (resposta a incidentes), RFC 3227 (coleta de evidências), MITRE ATT&CK e LGPD.

---

**Navegação:** ← [23. Identidade e endpoints](23-identidade-e-endpoints.md) · [Índice](00-indice.md) · [25. Segurança Web: fundamentos](25-seguranca-web-fundamentos.md) →
