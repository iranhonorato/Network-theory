# 22. Firewalls, detecção e arquitetura de defesa

**Neste capítulo:** controlar o que passa e perceber o que escapou.
**Pré-requisito:** [capítulo 21](21-tls-vpn-e-wifi-seguro.md). A criptografia protege as conversas legítimas. Falta decidir **quais conversas podem existir**.

---

## 22.1 Tipos de firewall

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

## 22.2 Escrevendo regras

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

## 22.3 Segmentação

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
- **Zero trust**: verifique cada acesso por identidade, aparelho e contexto, venha de onde vier. É a mediação completa aplicada à rede. A identidade vira o novo perímetro (capítulo 23).

---

## 22.4 Limites dos firewalls

- Não veem dentro do tráfego cifrado, a menos que o abram, o que traz riscos próprios.
- Não impedem ataques por portas permitidas: uma injeção de SQL passa pela 443.
- Não protegem de quem já está dentro.
- Um pendrive, um notebook ou um celular contornam o perímetro.

---

## 22.5 Detecção e prevenção de intrusão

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

## Resumo

- Firewall aplica política: negar por padrão, permitir o necessário, entrada **e** saída.
- Segmentação limita o alcance de uma invasão.
- IDS avisa, IPS bloqueia, e ambos exigem ajuste.
- Um alerta só tem valor se alguém investigar. É o tema do capítulo 24.

## Exercícios

1. Por que a regra "negar tudo" fica no fim?
2. O banco de dados deve ficar na DMZ?
3. Um IPS bloqueia por engano um cliente importante. Qual é o nome do problema, e como reduzi-lo?

<details><summary>Respostas</summary>

1. Porque vale a primeira regra que combina. No início, bloquearia tudo.
2. Não. Na rede interna, aceitando conexões apenas da aplicação.
3. Falso positivo. Comece em modo de alerta, ajuste as regras e só depois bloqueie.
</details>

**Fontes:** Kurose & Ross, §4.5 e §8.9; Tanenbaum, §8.3; McDonald, caps. 5 e 17. Zero trust foi complementado.

---

**Navegação:** ← [21. TLS, VPN e Wi-Fi seguro](21-tls-vpn-e-wifi-seguro.md) · [Índice](00-indice.md) · [23. Identidade e endpoints](23-identidade-e-endpoints.md) →
