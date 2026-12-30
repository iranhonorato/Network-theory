# 20. Ataques à rede

**O que você vai aprender:** como a confiança dos protocolos é explorada, como perceber e o que de fato bloqueia cada ataque.
**Antes de começar:** ARP, DHCP e NDP ([capítulo 7](07-dhcp-arp-nat-e-icmp.md)), o handshake do TCP ([capítulo 10](10-transporte-udp-e-tcp.md)), DNS ([capítulo 12](12-dns.md)) e as ferramentas do [capítulo 19](19-criptografia.md).

> Pratique somente em laboratório próprio e isolado. Neste livro, ele usa a rede `192.168.56.0/24`, formada por máquinas virtuais sem acesso à rede real.

---

## 20.1 O café da esquina

Ana trabalha em um café, no Wi-Fi do lugar. Na mesa ao lado, alguém com um notebook está na mesma rede. O que essa pessoa consegue fazer? E alguém do outro lado do mundo, o que consegue?

A posição do atacante muda tudo, e o objetivo também. Por isso agrupamos os ataques pelo **mecanismo**, não pelo nome da ferramenta:

| Mecanismo | Pergunta que ele explora | Propriedade violada |
|---|---|---|
| Interceptação | Quem mais está ouvindo? | Confidencialidade, integridade |
| Falsificação | Quem fala é quem diz ser? | Autenticação |
| Abuso de rotas e nomes | O caminho e o endereço estão certos? | Autenticação, integridade |
| Negação de serviço | O serviço aguenta? | Disponibilidade |
| Credenciais roubadas | A senha ainda é só minha? | Autenticação, autorização |

Cada grupo termina com uma ficha: pré-condições, impacto, sinais e defesas. As **pré-condições** merecem atenção especial. Retirar uma delas costuma ser a defesa mais barata.

---

## 20.2 Antes de tudo, o reconhecimento

Ninguém ataca o que não sabe que existe. A primeira etapa é descobrir máquinas e serviços, e o TCP colabora por educação: ele responde a quem pergunta. Lembre a tabela do capítulo 10. Porta aberta devolve SYN+ACK, fechada devolve RST, filtrada fica em silêncio. Repetir a pergunta para muitas portas é uma **varredura**.

| Técnica | Envia | Porta aberta | Porta fechada |
|---|---|---|---|
| **Conexão** | Handshake completo | SYN+ACK | RST |
| **Semiaberta** | Só o SYN | SYN+ACK | RST |
| **FIN** | FIN sem conexão | Silêncio | RST |

A primeira conclui a conexão e, por isso, aparece no log do serviço. A segunda para antes, e o programa nem fica sabendo, embora um firewall possa registrar. A terceira explora filtros que só observam SYN; nem todo sistema responde como na tabela.

> **Correção.** Na edição brasileira do Tanenbaum (§8.2.1), a frase que comenta a Figura 8.2(c) diz que RST significa porta aberta. A legenda da figura e o parágrafo anterior estão certos: **RST indica porta fechada**.

Achada a porta, pequenas diferenças nas respostas revelam o programa e a versão. Bob faz isso contra a própria loja, no laboratório:

```bash
nmap -sV 192.168.56.10      # portas e versões da máquina virtual
```

Ele descobre um serviço de teste esquecido. Varrer a si mesmo antes dos outros é uma das defesas mais baratas que existem.

| Reconhecimento | |
|---|---|
| **Pré-condições** | Alcançar o alvo pela rede |
| **Impacto** | Nenhum dano direto; prepara os passos seguintes |
| **Sinais** | Uma origem tentando muitas portas ou muitas máquinas |
| **Defesas** | Desligar o que não se usa, negar por padrão no firewall, atualizar |

Esconder a versão do programa atrasa pouco. Corrigi-la resolve.

---

## 20.3 Interceptação: entrar no meio

Voltemos ao café. O capítulo 4 mostrou que um switch entrega cada quadro só ao destinatário, e em Wi-Fi protegido cada aparelho tem chaves próprias. A pessoa ao lado não vê o tráfego da Ana por padrão. Ela precisa **convencer alguém a entregá-lo**.

O jeito clássico é mentir no ARP:

```
Normal:  notebook ----------------> roteador
Ataque:  notebook --> [atacante] --> roteador
```

1. O atacante diz ao notebook: "192.168.0.1 está no **meu** MAC".
2. Diz ao roteador: "192.168.0.10 está no **meu** MAC".
3. Os dois atualizam suas tabelas e passam a lhe entregar os quadros.
4. Ele repassa tudo, para que nada pareça errado.

É o ***ARP spoofing***. Funciona porque muitas implementações aceitam respostas que ninguém pediu e porque o ARP nunca prova quem responde. O atacante virou um **intermediário** (*man-in-the-middle*, MITM). O sinal está na tabela do próprio notebook: dois IPs com o mesmo MAC.

```bash
ip neigh
```

A mesma ideia tem variantes, conforme em quem se confia:

| Ataque | A mentira | Defesa no switch |
|---|---|---|
| **Clonagem de MAC** | "Este MAC agora está na minha porta" | *Port security* |
| **Inundação de MAC** | Milhares de MACs falsos lotam a tabela, e o switch passa a inundar | Limite de MACs por porta |
| ***ARP spoofing*** | "Esse IP sou eu" | Inspeção dinâmica de ARP (DAI) |
| **DHCP falso** | "Seu gateway e seu DNS são estes" | *DHCP snooping* |
| **RA falso**, no IPv6 | "Sou o roteador" | *RA Guard* |

As duas do meio se completam: o *DHCP snooping* aceita ofertas só da porta do servidor legítimo e anota qual IP foi dado a quem, e a DAI usa essa lista para recusar respostas ARP que a contradigam. Cafés e casas raramente têm switches com esses recursos.

No Wi-Fi há um atalho. O nome da rede não prova nada (capítulo 5), então o atacante cria uma rede "Cafeteria" com sinal mais forte. É o **gêmeo malvado**. Aparelhos que já se conectaram a uma rede aberta com esse nome podem entrar sozinhos. Apagar redes antigas salvas ajuda.

### Então o café está perdido?

Não, e aqui o capítulo 19 paga o esforço. O intermediário recebe todos os pacotes da Ana. Se ela usa HTTPS:

- a **criptografia autenticada** o impede de ler e de alterar sem ser notado;
- o **certificado** e a assinatura o impedem de se passar pela loja. Se tentar, o navegador avisa.

Restam a ele os metadados (IPs, horários, volumes) e a possibilidade de derrubar a conexão. A proteção deixou de depender da rede. Por isso o aviso de certificado em uma rede pública é um alarme, não um incômodo.

| Interceptação | |
|---|---|
| **Pré-condições** | Estar na mesma rede ou controlar um ponto do caminho |
| **Impacto** | Ler e alterar o que não for cifrado; roubar sessões |
| **Sinais** | MAC do gateway mudou ou se repete; dois servidores DHCP; mesmo SSID com outro BSSID; avisos de certificado |
| **Defesas** | TLS em tudo; DAI, *DHCP snooping*, *RA Guard* e controle de acesso à rede (802.1X, capítulo 21) |

---

## 20.4 Falsificação: fingir ser outro

Escrever um endereço de origem falso em um pacote IP é trivial. O difícil é **manter uma conversa** assim, porque as respostas vão para o dono verdadeiro. Quanto mais o protocolo exige que se prove ter recebido algo, mais difícil é falsificá-lo:

| Protocolo | Falsificar a origem | Por quê |
|---|---|---|
| Ethernet, IP, UDP | Fácil | Basta escrever outro endereço |
| DNS clássico | Médio | É preciso adivinhar identificador e porta |
| TCP | Difícil | É preciso adivinhar o número de sequência |
| TLS | Inviável na prática | Exige a chave privada |

### O Natal de 1994

O caso que tornou isso famoso é atribuído a Kevin Mitnick e tinha como alvo o computador do pesquisador Tsutomu Shimomura. Uma máquina X aceitava comandos do servidor S sem senha, apenas por reconhecer o **IP** dele. O ataque encadeou quatro etapas:

1. **Reconhecimento.** Descobriu a relação de confiança entre X e S.
2. **Previsão.** Abriu conexões com X e notou que o número de sequência inicial seguia um padrão.
3. **Silenciamento.** Inundou S de pedidos, para que ele não respondesse. Sem isso, S receberia de X um SYN+ACK que não esperava e o cancelaria com um RST.
4. **Falsificação.** Enviou a X um SYN com o IP de S. A resposta foi para S, calado. Sem vê-la, o atacante **calculou** o número que ela continha e enviou o ACK correto. X acreditou estar falando com S e obedeceu a um comando que abriu o acesso.

Cada etapa sozinha era quase inofensiva. As lições continuam valendo: **IP não é identidade**, e números iniciais precisam ser imprevisíveis. Hoje são.

Quem está **no caminho** não precisa adivinhar nada, pois lê os números e pode injetar segmentos em uma conexão TCP aberta. O TLS e o SSH fazem com que dados injetados sejam rejeitados. Mas um **RST** falso age abaixo deles e ainda derruba a conexão. O QUIC resiste melhor, porque autentica também quase todo o controle da conversa.

| Falsificação | |
|---|---|
| **Pré-condições** | Sistema que confia em endereço ou protocolo sem autenticação |
| **Impacto** | Acesso indevido, dados injetados, conexões derrubadas |
| **Sinais** | Pacote vindo de fora com IP de origem interno; RST inesperados |
| **Defesas** | Autenticar com criptografia, nunca só por IP; filtrar origens falsas na saída das redes (BCP 38) |

---

## 20.5 Mudar o caminho ou o nome

Até aqui, o atacante precisava estar perto ou adivinhar muito. Há outra opção: fazer a vítima **vir até ele**.

**Pelas rotas.** Anunciar em BGP um prefixo alheio atrai o tráfego, como no caso do capítulo 8. Além de descartar ou observar, há um uso mais sutil. Autoridades certificadoras costumam verificar a posse de um domínio pedindo que se publique algo no site. Se a rota estiver desviada nesse momento, o atacante responde no lugar da loja e obtém um certificado **verdadeiro**. Para dificultar isso, as autoridades passaram a verificar a partir de vários pontos da Internet.

**Pelos nomes.** O capítulo 12 mostrou o envenenamento de cache e o truque de Kaminsky. O **paradoxo do aniversário** do capítulo 19 explica por que ele é mais viável do que parece: com muitas consultas abertas e muitas respostas falsas ao mesmo tempo, basta que **alguma** combine.

Na prática atual, porém, é mais comum contornar a criptografia do que vencê-la:

- **Invadir a conta** no registrador do domínio. A mudança é feita pelos canais oficiais, e o DNSSEC pode não ajudar, pois quem controla a conta também troca as chaves.
- **Tomar um subdomínio** esquecido, que aponta para um serviço cancelado.
- **Túnel DNS.** Aqui o DNS não é alvo, é transporte. Um programa malicioso esconde dados em consultas como `c2VuaGE.mal.exemplo`. Como quase toda rede permite DNS, eles saem sem alarde.

| Abuso de rotas e nomes | |
|---|---|
| **Pré-condições** | Rota sem validação, resolvedor vulnerável, conta de DNS fraca ou registro esquecido |
| **Impacto** | Desvio de muitos usuários de uma vez; phishing muito convincente |
| **Sinais** | Novo AS de origem para o seu prefixo; respostas diferentes entre resolvedores; certificado que você não pediu; muitas consultas longas a um só domínio |
| **Defesas** | RPKI e filtros; portas aleatórias e DNSSEC; dois fatores e trava no registrador; inventário de subdomínios. O TLS limita o dano |

---

## 20.6 Negação de serviço: vencer pelo cansaço

A promoção da loja começa às 10h. Às 10h05, o site para. Ninguém roubou nada; simplesmente não há como atender. A **negação de serviço** (DoS) explora uma **assimetria**: pedir é barato, atender é caro. Muda apenas qual recurso se esgota.

**A banda.** Se a loja tem 1 Gbps e chegam 50, não importa quão bom é o servidor: a fila enche antes dele. Para gerar esse volume, o atacante usa os outros:

```
atacante --(origem falsa = loja)--> servidor aberto --(resposta enorme)--> loja
```

Ele faz uma pergunta pequena em nome da loja a um serviço UDP aberto, e a resposta, muito maior, vai para ela. É **reflexão**, porque esconde o autor, e **amplificação**, porque multiplica o volume. Em 2018, o GitHub recebeu um pico de **1,35 terabit** por segundo refletido em servidores Memcached expostos.

> **Correção.** O livro de McDonald fala em 1,3 *terabytes* por segundo. O relatório do GitHub traz **terabits**, oito vezes menos.

**O estado.** Em um ***SYN flood***, chegam milhares de SYN sem o ACK final. Para cada um, o servidor reserva memória e espera, até a tabela lotar. A defesa é elegante: com **SYN cookies**, ele não guarda nada. Calcula o próprio número de sequência a partir dos endereços, portas, horário e um segredo. Se o ACK voltar com o valor certo, prova que o cliente existe, e só então se reserva memória.

**A aplicação.** Uma busca por "a" em todo o catálogo custa ao atacante cem bytes e ao banco, dois segundos. Bastam poucas por segundo. No ataque *Slowloris*, o cliente envia o pedido uma linha por minuto e mantém ocupadas todas as conexões. O tráfego é mínimo e parece legítimo, e nenhum medidor de banda reclama.

Quando milhares de máquinas participam, é um **DDoS** (distribuído). Em 2016, a botnet **Mirai**, formada por câmeras e roteadores com senha de fábrica, atacou o provedor de DNS Dyn e tirou do ar Twitter, Netflix e muitos outros que dependiam dele. O alvo não eram eles; era uma dependência comum.

### O que fazer

A defesa depende do recurso atacado. Contra volume, nada que Bob instale no servidor adianta, porque o congestionamento ocorre **antes** dele: é preciso alguém com mais banda, uma **CDN** ou serviço de mitigação. Contra estado, SYN cookies. Contra a aplicação, limites de taxa, cache, prazos curtos para conexões lentas e consultas eficientes.

Há também uma responsabilidade coletiva. O filtro **BCP 38**, em que cada provedor impede a saída de pacotes com origem falsa, acabaria com a reflexão se todos o adotassem. E ninguém deveria ser um refletor: não exponha DNS recursivo, NTP ou Memcached à Internet.

| Negação de serviço | |
|---|---|
| **Pré-condições** | Serviço exposto com algum recurso sem limite |
| **Impacto** | Indisponibilidade; às vezes, distração para outro ataque |
| **Sinais** | Tráfego muito acima da linha de base; muitas conexões em `SYN-RECV`; respostas UDP que ninguém pediu |
| **Defesas** | CDN ou mitigação; SYN cookies; limites; plano com telefones e com o que desligar primeiro |

---

## 20.7 Entrar com a senha certa

Muitas invasões não exploram protocolo algum: usam uma conta válida. As formas de obtê-la:

| Origem | Como |
|---|---|
| **Captura** | Protocolos sem cifra: Telnet, FTP, HTTP |
| **Senha de fábrica** | Câmeras, roteadores e impressoras nunca configurados |
| **Adivinhação** | Tentativas contra SSH, VPN e e-mail expostos |
| **Reuso** | Senhas vazadas de **outros** sites |
| **Teste offline** | Hashes ou handshakes capturados, testados sem limite (capítulo 21) |
| **Phishing** | A própria pessoa entrega a senha, e às vezes o código |

As 4.312 tentativas do capítulo 18 eram a terceira. O que as torna perigosas não é a sofisticação, e sim que **uma** baste. Com ela, o atacante parece um funcionário. O firewall o deixa passar, o tráfego é cifrado, nada está "quebrado". De cada máquina alcançada ele extrai mais credenciais, e assim se move.

| Credenciais | |
|---|---|
| **Pré-condições** | Login exposto, senha fraca ou repetida, falta de segundo fator |
| **Impacto** | Acesso com aparência legítima; movimento lateral |
| **Sinais** | Muitas falhas seguidas de um sucesso; uma origem tentando várias contas; login em local ou horário incomum |
| **Defesas** | Segundo fator resistente a phishing; chaves no lugar de senhas no SSH; limite de tentativas; administração só por VPN; senhas de fábrica trocadas |

O capítulo 23 cuida das contas da empresa, e o 26, das dos clientes.

---

## 20.8 O mapa

| Camada | Ataque | A criptografia resolve? | Defesa principal |
|---|---|---|---|
| Enlace | ARP, DHCP e RA falsos | Protege os dados | DAI, *DHCP snooping*, *RA Guard* |
| Wi-Fi | Gêmeo malvado | Protege os dados | TLS; WPA-Enterprise com certificado |
| Rede | Sequestro de BGP | Protege os dados, não a disponibilidade | RPKI, filtros |
| Transporte | Injeção em conexão | Sim, exceto o RST | TLS, SSH |
| Transporte | *SYN flood* | **Não** | SYN cookies |
| Aplicação | DNS falso | Sim, com DNSSEC e TLS | Portas aleatórias, DNSSEC |
| Aplicação | Senha roubada | **Não** | Segundo fator, chaves |

A terceira coluna resume o capítulo. A criptografia transforma boa parte dos ataques em simples incômodo. Contra excesso de pedidos e contra quem tem a senha certa, ela não faz nada.

---

## Resumo

- Mecanismos importam mais que nomes: interceptar, falsificar, desviar, esgotar, usar credenciais.
- Na rede local, os ataques exploram ARP, DHCP e NDP, que não verificam quem responde.
- Falsificar é fácil sem estado e inviável contra criptografia bem usada.
- Contra negação de serviço por volume, é preciso ajuda de fora da sua rede.
- Uma credencial roubada atravessa quase todas as defesas de rede.

## Exercícios

1. Por que não se faz amplificação com TCP da mesma forma que com UDP?
2. No ataque de 1994, o que teria ocorrido se o servidor S não tivesse sido silenciado?
3. `ip neigh` mostra o mesmo MAC para o gateway e para outro notebook. Qual é a suspeita, e como confirmá-la?
4. Ana libera o painel da loja "só para o IP do escritório" e retira a senha. Quais suposições ela fez?
5. Preencha a ficha de um servidor DHCP falso: pré-condições, impacto, sinais e defesas.

<details><summary>Respostas</summary>

1. O TCP exige o handshake. Com a origem falsa, o SYN+ACK vai para a vítima, o atacante não completa a abertura, e o servidor não envia a resposta grande.
2. S receberia um SYN+ACK de uma conexão que não abriu e responderia com RST. X encerraria a conexão antes do comando.
3. *ARP spoofing*. Compare com o MAC verdadeiro, na etiqueta ou no painel do roteador, e descubra em que porta o MAC suspeito está.
4. Que todos no escritório são confiáveis, que nenhuma máquina dali está comprometida, e que ninguém mais usa aquele IP. A restrição por IP é uma boa camada **extra**, não um substituto da autenticação.
5. Pré-condição: estar na rede local. Impacto: gateway ou DNS do atacante e, daí, interceptação. Sinais: duas ofertas DHCP, gateway inesperado. Defesas: *DHCP snooping*, 802.1X e TLS.
</details>

## A seguir

Repetimos que "o TLS resolve" sem mostrar como. É hora de montar as ferramentas do capítulo 19 em protocolos de verdade e ver onde a proteção começa e termina.

**Fontes:** Tanenbaum, §8.2 (varreduras, ataque de Mitnick, Kaminsky, DoS); Forshaw, cap. 4; Kurose & Ross, §1.6; McDonald, cap. 17; relatório de incidente do GitHub, 1º de março de 2018. As fichas, a validação de múltiplos pontos e os abusos atuais de DNS foram complementados.

---

**Navegação:** ← [19. Criptografia](19-criptografia.md) · [Índice](00-indice.md) · [21. TLS, VPN e Wi-Fi seguro](21-tls-vpn-e-wifi-seguro.md) →
