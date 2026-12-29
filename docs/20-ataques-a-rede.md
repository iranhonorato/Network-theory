# 20. Ataques à rede

**Neste capítulo:** como a confiança cega dos protocolos é explorada, e como perceber e se defender.
**Pré-requisito:** [capítulo 19](19-criptografia.md). Com hash, MAC, assinatura e certificados em mãos, dá para ver com clareza **por que** cada ataque funciona e **o que** o bloqueia.

> Pratique somente em laboratório próprio e isolado.

---

## 20.1 Como ler este capítulo

Os ataques estão agrupados por **mecanismo**. Dentro de cada grupo, indicamos a **camada**.

| Mecanismo | Pergunta | Propriedade violada |
|---|---|---|
| Interceptação | Quem mais está ouvindo? | Confidencialidade, integridade |
| Falsificação | Quem fala é quem diz ser? | Autenticação |
| Abuso de roteamento e DNS | O caminho e o nome estão certos? | Autenticação, integridade |
| Negação de serviço | O serviço aguenta? | Disponibilidade |
| Comprometimento de credenciais | A senha ainda é só minha? | Autenticação, autorização |

Cada grupo termina com a mesma ficha: **pré-condições, impacto, sinais e defesas**. Antes de todos eles, vem o reconhecimento.

---

## 20.2 Reconhecimento

### Varredura de portas

Baseia-se nas respostas do TCP vistas no capítulo 10:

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

### Ficha

| | |
|---|---|
| **Pré-condições** | Alcançar o alvo pela rede |
| **Impacto** | Nenhum dano direto; prepara os próximos passos |
| **Sinais** | Uma origem tentando muitas portas ou muitas máquinas; excesso de SYN sem conclusão |
| **Defesas** | Desligar o que não é usado (`ss -tulpn`), firewall negando por padrão, atualizações, **varrer a si mesmo** |

Esconder a versão ajuda pouco; corrigi-la resolve.

---

## 20.3 Interceptação

### Na rede local (camada de enlace)

O switch entrega quadros só ao destinatário. O atacante **na mesma rede** precisa enganar alguém.

| Ataque | Como funciona | Defesa específica |
|---|---|---|
| **Clonagem de MAC** | Usa o MAC da vítima; o switch reaprende a porta | *Port security* |
| **Inundação de MAC** | Enche a tabela do switch; ele passa a enviar tudo a todos | Limite de MACs por porta |
| **ARP spoofing** | Respostas ARP falsas | Inspeção dinâmica de ARP (DAI) |
| **DHCP falso** | Entrega gateway ou DNS do atacante | *DHCP snooping* |
| **RA falso** (IPv6) | Anuncia-se como roteador | *RA Guard* |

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

```bash
ip neigh     # dois IPs com o mesmo MAC é sinal de alerta
```

### No Wi-Fi: o gêmeo malvado

- O atacante cria uma rede com nome conhecido. Aparelhos podem se conectar sozinhos.
- Defesas: apagar redes antigas salvas, VPN em redes públicas e, nas empresas, WPA-Enterprise com verificação de certificado.

### Por que a criptografia resolve

O intermediário ainda recebe os pacotes, mas o TLS usa as ferramentas do capítulo 19:

- **AEAD**: ele não lê nem altera sem ser percebido;
- **certificado e assinatura**: ele não consegue imitar o servidor.

### Ficha

| | |
|---|---|
| **Pré-condições** | Estar na mesma rede, ou controlar um ponto do caminho |
| **Impacto** | Ler e alterar tráfego sem cifra; roubar sessões |
| **Sinais** | MAC do gateway mudou ou se repete, dois servidores DHCP, SSID igual com outro BSSID, avisos de certificado |
| **Defesas** | TLS em tudo; DAI, DHCP snooping, RA Guard e 802.1X no enlace |

---

## 20.4 Falsificação

### Quanto mais estado, mais difícil

| Protocolo | Falsificar a origem | Motivo |
|---|---|---|
| Ethernet, IP, UDP | Fácil | Basta escrever outro endereço |
| DNS | Médio | Acertar identificador e porta |
| TCP | Difícil | Acertar os números de sequência |
| TLS | Inviável na prática | Exige a chave privada |

### O caso Mitnick (1994)

Um ataque clássico que combinou os ingredientes:

1. **Reconhecimento**: descobriu que uma máquina confiava em um servidor **apenas pelo IP**.
2. **Previsão**: observou que os números iniciais do TCP eram previsíveis.
3. **Interrupção**: derrubou o servidor confiável para que ele não respondesse.
4. **Falsificação**: conectou-se fingindo ser o servidor, sem ver as respostas, e liberou o acesso.

**Lições:** IP não é identidade, e números de sequência devem ser imprevisíveis. Hoje são.

### Sequestro de conexão TCP

- Quem **vê** o tráfego conhece os números de sequência e pode injetar dados ou um RST.
- Criptografia com autenticação (TLS, SSH) impede injetar **dados** válidos. O RST, que atua abaixo do TLS, ainda pode **derrubar** a conexão. O QUIC resiste melhor, porque protege também quase todo o controle da conexão.

### Ficha

| | |
|---|---|
| **Pré-condições** | Sistema que confia em endereço, ou protocolo sem autenticação |
| **Impacto** | Acesso indevido, dados injetados, conexões derrubadas |
| **Sinais** | Pacote externo com IP de origem interno, RST inesperados, sequências fora da janela |
| **Defesas** | Autenticar com criptografia, nunca só por IP; filtro de origem (BCP 38) |

---

## 20.5 Abuso de roteamento e DNS

Aqui o atacante não precisa estar perto. Ele muda **para onde** a vítima vai.

### Sequestro de BGP

- Um AS anuncia um prefixo alheio e atrai o tráfego (capítulo 8).
- Com o tráfego em mãos, pode descartá-lo, espioná-lo ou até obter um certificado, se a AC validar o domínio pelo caminho desviado.

### Envenenamento de DNS

1. O atacante provoca uma consulta no resolvedor.
2. Envia respostas falsas antes da verdadeira, tentando acertar o identificador de 16 bits (1 em 65.536).
3. Se acertar, o resolvedor guarda a mentira e a serve a todos.

- O **paradoxo do aniversário** (capítulo 19) ajuda o atacante: **muitas** consultas e **muitas** respostas falsas ao mesmo tempo tornam provável **alguma** coincidência.
- **Kaminsky (2008):** consultar subdomínios inexistentes (`aaa1.vitima`, `aaa2.vitima`…) permite tentar sem limite, pois nunca há resposta em cache. A resposta falsa indica **servidores de nomes** do atacante e toma o domínio inteiro.

### Outros abusos do DNS

- **Conta do registrador invadida**: o atacante muda o registro **verdadeiro**. O DNSSEC pode não ajudar, pois a mudança parece legítima.
- **Subdomínio abandonado**: `promo.loja.exemplo` aponta para um serviço de nuvem já cancelado. Outra pessoa o recria e passa a responder pelo nome.
- **Túnel DNS**: dados roubados saem escondidos em consultas, como `c2VuaGE.mal.exemplo`.

### Ficha

| | |
|---|---|
| **Pré-condições** | Rota sem validação, resolvedor vulnerável, conta de DNS fraca ou registro esquecido |
| **Impacto** | Desvio de muitos usuários de uma vez, phishing convincente, queda do serviço |
| **Sinais** | Mudança de AS de origem, resposta DNS diferente entre resolvedores, certificado novo não solicitado, consultas longas e numerosas a um só domínio |
| **Defesas** | RPKI e filtros; porta de origem aleatória, DNSSEC; MFA e trava no registrador; inventário de subdomínios. TLS limita o dano |

---

## 20.6 Negação de serviço

A ideia é explorar uma **assimetria**: pedir custa pouco, atender custa muito.

### Três alvos

| Tipo | Camada | Esgota | Exemplos |
|---|---|---|---|
| **Volume** | Rede | A banda | Inundação UDP, amplificação |
| **Protocolo** | Transporte | Tabelas e estado | SYN flood |
| **Aplicação** | Aplicação | CPU, banco, conexões | Buscas pesadas, Slowloris |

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

### Ficha

| | |
|---|---|
| **Pré-condições** | Serviço exposto e recurso sem limite; para reflexão, redes que deixam sair IP falso |
| **Impacto** | Indisponibilidade; às vezes, distração para outro ataque |
| **Sinais** | Tráfego muito acima da linha de base, muitas conexões em `SYN-RECV`, respostas UDP que ninguém pediu, latência e erros subindo juntos |
| **Defesas** | Lista a seguir |

- **CDN** ou serviço de mitigação: absorve volume que você não absorveria sozinho.
- **SYN cookies** e limites de taxa.
- **Tempos limite** curtos para conexões lentas.
- **Cache** e filas para tarefas pesadas.
- **Filtro de origem** nos provedores (BCP 38): impede a saída de pacotes com IP falso.
- **Não seja um refletor**: não exponha resolvedores DNS, NTP ou Memcached.
- Plano de resposta: a quem ligar, o que desligar primeiro.

---

## 20.7 Comprometimento de credenciais

Muitas invasões não quebram nada: **entram com a senha certa**.

| Ataque | Como funciona |
|---|---|
| **Captura em trânsito** | Protocolos sem cifra: Telnet, FTP, HTTP |
| **Senha de fábrica** | Roteadores, câmeras e impressoras nunca configurados |
| **Força bruta e pulverização** | Tentativas contra SSH, VPN e e-mail expostos |
| **Reuso de vazamentos** | Senhas de outros sites testadas nos seus serviços |
| **Teste offline** | Handshake do WPA2 ou hashes capturados, testados sem limite |
| **Phishing** | A própria pessoa entrega a senha, e às vezes o código |

- Com uma conta válida, o atacante faz **movimento lateral**: usa cada máquina para obter mais credenciais.
- O capítulo 23 trata de proteger contas e máquinas; o 26, do login em aplicações.

### Ficha

| | |
|---|---|
| **Pré-condições** | Login exposto, senha fraca ou repetida, falta de MFA |
| **Impacto** | Acesso com aparência legítima; movimento lateral |
| **Sinais** | Muitas falhas seguidas de um sucesso, uma origem tentando várias contas, login em local ou horário incomum |
| **Defesas** | MFA resistente a phishing, chaves em vez de senhas no SSH, limite de tentativas, administração só por VPN ou *bastion*, senhas de fábrica trocadas |

---

## 20.8 Mapa por camada

| Camada | Ataque | Mecanismo | Defesa principal |
|---|---|---|---|
| Enlace | ARP, DHCP e RA falsos | Interceptação | DAI, DHCP snooping, RA Guard, 802.1X |
| Wi-Fi | Gêmeo malvado | Interceptação | WPA-Enterprise com certificado, TLS |
| Rede | IP falso | Falsificação | BCP 38 |
| Rede | Sequestro de BGP | Roteamento | RPKI, filtros |
| Transporte | SYN flood | Negação de serviço | SYN cookies |
| Transporte | Sequestro de conexão | Falsificação | TLS, SSH |
| Aplicação | Envenenamento de DNS | DNS | DNSSEC, porta aleatória |
| Aplicação | Senhas roubadas | Credenciais | MFA, chaves |

Repare quantas linhas melhoram com criptografia. O próximo capítulo mostra como ela é montada em protocolos reais: TLS, VPN e Wi-Fi seguro. Note também onde ela **não** basta: negação de serviço e credenciais roubadas.

---

## Resumo

- Agrupar por mecanismo ajuda a reconhecer ataques novos: mudam os nomes, não a ideia.
- Interceptar na rede local depende de enganar o switch, o ARP, o DHCP ou o NDP.
- Falsificar é fácil em protocolos sem estado e difícil com criptografia.
- DoS explora assimetria. Volume grande exige ajuda externa.
- Credencial roubada passa por quase todas as defesas de rede.

## Exercícios

1. Por que não se faz amplificação com TCP da mesma forma que com UDP?
2. `ip neigh` mostra o mesmo MAC para o gateway e para outro notebook. O que pode ser?
3. Um administrador libera acesso ao painel "só para o IP do escritório". Isso basta?
4. Preencha a ficha (pré-condições, impacto, sinais, defesas) de um servidor DHCP falso.

<details><summary>Respostas</summary>

1. O TCP exige o handshake. Com IP falso, o atacante não o completa, e o servidor não envia dados.
2. Possível ARP spoofing. Confirme o MAC verdadeiro na etiqueta ou no painel do roteador.
3. Ajuda, como camada extra. Ainda é preciso autenticação: o escritório pode ter uma máquina comprometida.
4. Pré-condição: estar na rede local. Impacto: gateway ou DNS do atacante, com interceptação. Sinais: duas ofertas DHCP, gateway inesperado. Defesas: DHCP snooping, 802.1X e TLS.
</details>

**Fontes:** Tanenbaum, §8.2; Forshaw, cap. 4; Kurose & Ross, §1.6; McDonald, cap. 17. A organização em fichas, os sinais de detecção e os abusos modernos de DNS foram complementados.

---

**Navegação:** ← [19. Criptografia](19-criptografia.md) · [Índice](00-indice.md) · [21. TLS, VPN e Wi-Fi seguro](21-tls-vpn-e-wifi-seguro.md) →
