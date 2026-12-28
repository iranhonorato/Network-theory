# 16. Ataques à rede

**Neste capítulo:** como a confiança cega dos protocolos é explorada, e como se defender.
**Pré-requisito:** [capítulo 15](15-fundamentos-de-seguranca.md). Vamos detalhar os quatro ingredientes: reconhecimento, escuta, falsificação e interrupção.

> Pratique somente em laboratório próprio e isolado.

---

## 16.1 Reconhecimento

### Varredura de portas

Baseia-se nas respostas do TCP vistas no capítulo 8:

| Técnica | Envia | Porta aberta | Porta fechada |
|---|---|---|---|
| **Conexão** | Handshake completo | SYN+ACK | RST |
| **Semiaberta** | Só SYN | SYN+ACK | RST |
| **FIN** | FIN | Silêncio | RST |

- A varredura por conexão é simples, mas aparece nos registros do serviço.
- A semiaberta não conclui a conexão e exige privilégio de administrador.
- A FIN tenta passar por filtros que só olham SYN. Nem todos os sistemas respondem como na tabela.

> **Correção.** Na edição brasileira do Tanenbaum (§8.2.1), a frase que comenta a Figura 8.2(c) diz que RST significa porta aberta. A legenda da figura e o parágrafo anterior estão certos: **RST indica porta fechada**.

### Impressão digital

- Depois de achar a porta, descobre-se programa, versão e sistema pelas diferenças nas respostas.

```bash
nmap -sV 192.168.56.10      # laboratório: portas e versões
```

### Defesas

- Desligue o que não é usado: `ss -tulpn` mostra o que está exposto.
- Firewall com bloqueio por padrão.
- Atualizações. Esconder a versão ajuda pouco; corrigi-la resolve.
- **Varra a si mesmo** com regularidade, antes que outros o façam.

---

## 16.2 Escuta na rede local

O switch entrega quadros só ao destinatário. O atacante **na mesma rede** precisa enganar alguém.

| Ataque | Como funciona | Defesa |
|---|---|---|
| **Clonagem de MAC** | Usa o MAC da vítima; o switch reaprende a porta | *Port security* |
| **Inundação de MAC** | Enche a tabela do switch; ele passa a enviar tudo a todos | Limite de MACs por porta |
| **ARP spoofing** | Respostas ARP falsas | Inspeção dinâmica de ARP (DAI) |
| **DHCP falso** | Entrega gateway ou DNS do atacante | *DHCP snooping* |

### ARP spoofing em detalhe

```
Normal:  notebook ----------------> roteador
Ataque:  notebook --> [atacante] --> roteador
```

1. O atacante diz ao notebook: "192.168.0.1 está no **meu** MAC".
2. Diz ao roteador: "192.168.0.10 está no **meu** MAC".
3. Repassa os quadros para que ninguém perceba.

- Ele se torna um **intermediário** (*man-in-the-middle*, MITM).
- Funciona porque muitas implementações de ARP aceitam respostas que ninguém pediu.

**Como perceber:**

```bash
ip neigh     # dois IPs com o mesmo MAC é sinal de alerta
```

**O que realmente resolve:** TLS. O intermediário ainda recebe os pacotes, mas só vê dados cifrados e não consegue imitar o servidor.

### Wi-Fi: o gêmeo malvado

- O atacante cria uma rede com nome conhecido. Aparelhos podem se conectar sozinhos.
- Defesas: TLS em tudo, VPN em redes públicas, apagar redes antigas salvas, WPA-Enterprise com verificação de certificado nas empresas.

---

## 16.3 Falsificação

### Quanto mais estado, mais difícil

| Protocolo | Falsificar a origem | Motivo |
|---|---|---|
| Ethernet, IP, UDP | Fácil | Basta escrever outro endereço |
| DNS | Médio | Acertar identificador e porta |
| TCP | Difícil | Acertar os números de sequência |
| TLS | Inviável na prática | Exige a chave privada |

### Envenenamento de DNS

1. O atacante provoca uma consulta no resolvedor.
2. Envia respostas falsas antes da verdadeira, tentando acertar o identificador de 16 bits (1 em 65.536).
3. Se acertar, o resolvedor guarda a mentira e a serve a todos.

**Paradoxo do aniversário:** com 23 pessoas, a chance de duas fazerem aniversário no mesmo dia passa de 50%. Da mesma forma, **muitas** consultas e **muitas** respostas falsas ao mesmo tempo tornam provável **alguma** coincidência.

**Kaminsky (2008):** consultar subdomínios inexistentes (`aaa1.vitima`, `aaa2.vitima`…) permite tentar sem limite, pois nunca há resposta em cache. A resposta falsa indica **servidores de nomes** do atacante e toma o domínio inteiro.

**Defesas:** porta de origem aleatória, DNSSEC, resolvedores atualizados. TLS limita o dano.

### O caso Mitnick (1994)

Um ataque clássico que combinou os ingredientes:

1. **Reconhecimento**: descobriu que uma máquina confiava em um servidor **apenas pelo IP**.
2. **Previsão**: observou que os números iniciais do TCP eram previsíveis.
3. **Interrupção**: derrubou o servidor confiável para que ele não respondesse.
4. **Falsificação**: conectou-se fingindo ser o servidor, sem ver as respostas, e liberou o acesso.

**Lições:** IP não é identidade, e números de sequência devem ser imprevisíveis. Hoje são.

### Sequestro de conexão TCP

- Quem **vê** o tráfego conhece os números de sequência e pode injetar dados ou um RST.
- Defesa: criptografia com autenticação (TLS, SSH).

---

## 16.4 Interrupção: negação de serviço

A ideia é explorar uma **assimetria**: pedir custa pouco, atender custa muito.

### Três alvos

| Tipo | Esgota | Exemplos |
|---|---|---|
| **Volume** | A banda | Inundação UDP, amplificação |
| **Protocolo** | Tabelas e estado | SYN flood |
| **Aplicação** | CPU, banco, conexões | Buscas pesadas, Slowloris |

### SYN flood

- Milhares de SYN sem o ACK final. O servidor guarda estado para cada um até lotar.
- **SYN cookies**: o servidor não guarda nada. Codifica o estado no próprio número de sequência e só aloca memória quando o ACK correto volta.

### Reflexão e amplificação

```
atacante --(origem falsa = vítima)--> servidor aberto --(resposta enorme)--> vítima
```

- **Reflexão** esconde o atacante. **Amplificação** multiplica o volume.
- Explora serviços UDP abertos: DNS, NTP, Memcached.
- Em 2018, o GitHub recebeu cerca de **1,35 terabits** por segundo por reflexão em Memcached.

> **Correção.** O livro de McDonald fala em 1,3 *terabytes* por segundo. O valor divulgado foi em **terabits**, oito vezes menor.

### DDoS

- Ataque distribuído a partir de uma **botnet**. A botnet **Mirai** (2016) usou câmeras e roteadores com senhas de fábrica e derrubou o provedor de DNS Dyn, levando junto Twitter, Netflix e outros.

### Defesas

- **CDN** ou serviço de mitigação: absorve volume que você não absorveria sozinho.
- **SYN cookies** e limites de taxa.
- **Tempos limite** curtos para conexões lentas.
- **Cache** e filas para tarefas pesadas.
- **Filtro de origem** nos provedores (BCP 38): impede a saída de pacotes com IP falso.
- **Não seja um refletor**: não exponha resolvedores DNS, NTP ou Memcached.
- Plano de resposta: a quem ligar, o que desligar primeiro.

---

## 16.5 Mapa de defesas por camada

| Camada | Ataque | Defesa principal |
|---|---|---|
| Enlace | ARP e DHCP falsos | DAI, DHCP snooping, 802.1X |
| Wi-Fi | Gêmeo malvado | WPA3, WPA-Enterprise |
| Rede | IP falso, sequestro BGP | BCP 38, RPKI |
| Transporte | SYN flood, sequestro | SYN cookies, TLS |
| DNS | Envenenamento | DNSSEC, porta aleatória |
| Aplicação | Escuta, alteração | TLS |

Repare quantas linhas melhoram com criptografia. É o assunto dos dois próximos capítulos.

---

## Resumo

- A varredura interpreta as respostas do TCP.
- Em redes locais, a escuta depende de enganar o switch, o ARP ou o DHCP.
- Falsificar é fácil em protocolos sem estado e difícil com criptografia.
- DoS explora assimetria. Volume grande exige ajuda externa.

## Exercícios

1. Por que não se faz amplificação com TCP da mesma forma que com UDP?
2. `ip neigh` mostra o mesmo MAC para o gateway e para outro notebook. O que pode ser?
3. Um administrador libera acesso ao painel "só para o IP do escritório". Isso basta?

<details><summary>Respostas</summary>

1. O TCP exige o handshake. Com IP falso, o atacante não o completa, e o servidor não envia dados.
2. Possível ARP spoofing. Confirme o MAC verdadeiro na etiqueta ou no painel do roteador.
3. Ajuda, como camada extra. Ainda é preciso autenticação: o escritório pode ter uma máquina comprometida.
</details>

**Fontes:** Tanenbaum, §8.2; Forshaw, cap. 4; Kurose & Ross, §1.6; McDonald, cap. 17.

---

**Navegação:** ← [15. Fundamentos de segurança](15-fundamentos-de-seguranca.md) · [Índice](00-indice.md) · [17. Criptografia](17-criptografia.md) →
