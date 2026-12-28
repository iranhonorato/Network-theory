# 19. Firewalls, detecção e arquitetura de defesa

**Neste capítulo:** controlar o que passa, perceber o que escapou e reagir.
**Pré-requisito:** [capítulo 18](18-tls-vpn-e-wifi-seguro.md). A criptografia protege as conversas legítimas. Falta decidir **quais conversas podem existir**.

---

## 19.1 Tipos de firewall

### Filtro de pacotes (sem estado)

- Analisa cada pacote isoladamente: IPs, portas, protocolo, flags.
- Rápido, mas sem memória. Um pacote com ACK "parece" resposta mesmo que não haja conexão.

### Com estado (*stateful*)

- Mantém uma **tabela de conexões**. Só aceita respostas de conversas iniciadas de dentro.

### De aplicação

- Entende o conteúdo: HTTP, DNS. Atua como intermediário.
- **WAF**: especializado em aplicações Web. Compara pedidos com padrões de ataque.
- **NGFW**: reúne estado, identificação de aplicações e prevenção de intrusão.

| | Sem estado | Com estado | Aplicação |
|---|---|---|---|
| Camadas | 3–4 | 3–4 + conexões | até 7 |
| Custo | Baixo | Médio | Alto |
| Vê o conteúdo | Não | Não | Sim, se puder abrir o TLS |

---

## 19.2 Escrevendo regras

- As regras costumam ser lidas **de cima para baixo**; vale a primeira que combina.
- Termine com **negar tudo**: é o princípio do padrão seguro.

| # | Origem | Destino | Porta | Ação |
|---|---|---|---|---|
| 1 | Qualquer | Conexões já estabelecidas | — | Permitir |
| 2 | Internet | Servidor Web | TCP 443 | Permitir |
| 3 | Rede interna | Internet | TCP 443 | Permitir |
| 4 | Rede de administração | Servidores | TCP 22 | Permitir |
| 5 | Qualquer | Qualquer | Qualquer | **Negar e registrar** |

### Exemplo com nftables (Linux)

```
table inet filtro {
  chain entrada {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    ip saddr 192.168.0.0/24 tcp dport 22 accept
    tcp dport 443 accept
  }
}
```

- `inet` cobre IPv4 **e** IPv6, evitando o erro comentado no capítulo 6.
- **Cuidado:** em um servidor remoto, uma regra errada pode trancar você do lado de fora. Tenha um acesso alternativo.

### Filtre também a saída

- Um programa malicioso precisa "ligar para casa". Restringir a saída dificulta o roubo de dados e **revela** a infecção.

---

## 19.3 Segmentação

### DMZ

```
Internet ── [firewall] ── DMZ: servidor Web, e-mail
                 │
            [firewall] ── rede interna: banco, arquivos
```

- Quem é acessado de fora fica em uma zona separada. Se for invadido, o atacante ainda não chegou ao banco.

### Dentro da rede

- Use VLANs (capítulo 4) com regras **entre** elas.
- Em casa: câmeras e TVs na rede de visitantes.
- Objetivo: impedir o **movimento lateral**.

### Confiança zero (*zero trust*)

- Modelo antigo: "dentro é confiável". Uma máquina invadida abre tudo.
- **Zero trust**: verifique cada acesso por identidade, aparelho e contexto, venha de onde vier. É a mediação completa aplicada à rede.

---

## 19.4 Limites dos firewalls

- Não veem dentro do tráfego cifrado, a menos que o abram, o que traz riscos próprios.
- Não impedem ataques por portas permitidas: uma injeção de SQL passa pela 443.
- Não protegem de quem já está dentro.
- Um pendrive, um notebook ou um celular contornam o perímetro.

---

## 19.5 Detecção e prevenção de intrusão

- **IDS**: detecta e **avisa**.
- **IPS**: fica no caminho e **bloqueia**.
- **De rede** (NIDS): Snort, Suricata, Zeek. **De host** (HIDS/EDR): observa arquivos e processos.

### Dois métodos

| | Assinatura | Anomalia |
|---|---|---|
| Como | Compara com ataques conhecidos | Compara com o comportamento normal |
| Força | Preciso | Pode achar o inédito |
| Fraqueza | Não vê o que é novo | Muitos alarmes falsos |

### A armadilha da taxa-base

- 1.000.000 de eventos por dia, 10 deles ataques.
- Detector com 99% de acerto e 1% de falso positivo:
  - ataques detectados: cerca de 10;
  - alarmes falsos: cerca de **10.000**.
- Só 1 em cada 1.000 alarmes é real. A equipe para de olhar.
- **Lição:** ajustar e priorizar alertas vale mais do que ter muitos.

### Honeypot

- Sistema-isca sem uso legítimo. Qualquer acesso a ele é suspeito, então o alerta é muito confiável.

---

## 19.6 Registros e monitoramento

**O que registrar:**

- logins, falhas e trocas de senha;
- mudanças de permissão;
- bloqueios do firewall;
- erros da aplicação.

**Como:**

- horário sincronizado por **NTP**, para comparar máquinas;
- cópia em servidor **separado**, pois o invasor apaga registros locais;
- nunca grave senhas, tokens ou cartões;
- um **SIEM** reúne e correlaciona tudo.

### Exemplo de correlação

```
02:10  200 falhas de login de 198.51.100.9
02:14  login com sucesso, mesma origem
02:15  novo administrador criado
02:20  2 GB enviados para fora
```

Separados, parecem detalhes. Juntos, contam uma invasão.

---

## 19.7 Resposta a incidentes

1. **Preparação**: contatos, backups, papéis definidos.
2. **Identificação**: é mesmo um incidente? Qual a extensão?
3. **Contenção**: isolar a máquina da rede. Evite desligá-la de imediato, pois a memória guarda evidências.
4. **Erradicação**: remover a **causa**, não só o sintoma.
5. **Recuperação**: restaurar e vigiar de perto.
6. **Lições**: o que mudar, sem caça às bruxas.

- A LGPD exige comunicar à **ANPD** e aos titulares os incidentes com risco ou dano relevante.

### Backups: regra 3-2-1

- **3** cópias, em **2** mídias, **1** fora do local e desconectada.
- **Teste a restauração.** Ransomware procura e cifra backups acessíveis.

---

## Resumo

- Firewall aplica política: negar por padrão, permitir o necessário, entrada **e** saída.
- Segmentação limita o alcance de uma invasão.
- IDS avisa, IPS bloqueia, e ambos exigem ajuste.
- Registros, backups testados e um plano fazem a diferença no pior dia.

## Exercícios

1. Por que a regra "negar tudo" fica no fim?
2. O banco de dados deve ficar na DMZ?
3. Um IPS bloqueia por engano um cliente importante. Qual é o nome do problema, e como reduzi-lo?

<details><summary>Respostas</summary>

1. Porque vale a primeira regra que combina. No início, bloquearia tudo.
2. Não. Na rede interna, aceitando conexões apenas da aplicação.
3. Falso positivo. Comece em modo de alerta, ajuste as regras e só depois bloqueie.
</details>

**Fontes:** Kurose & Ross, §4.5 e §8.9; Tanenbaum, §8.3; McDonald, caps. 5 e 17. Zero trust, resposta a incidentes e LGPD foram complementados.

---

**Navegação:** ← [18. TLS, VPN e Wi-Fi seguro](18-tls-vpn-e-wifi-seguro.md) · [Índice](00-indice.md) · [20. Segurança Web: fundamentos](20-seguranca-web-fundamentos.md) →
