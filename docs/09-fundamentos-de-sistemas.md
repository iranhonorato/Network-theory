# 9. Fundamentos de sistemas

**O que você vai aprender:** o mínimo de Linux para saber quem, dentro de uma máquina, envia e recebe pacotes, e para distinguir quatro erros que parecem iguais.
**Antes de começar:** camadas ([capítulo 3](03-camadas-e-encapsulamento.md)) e rotas ([capítulo 6](06-ip-e-enderecamento.md)). Se você usa Linux todo dia, vá direto às seções 9.5 a 9.7.

---

## 9.1 Bob abre a máquina da loja

O servidor da loja fica em outra cidade e não tem monitor. Bob o administra por uma janela de texto, o **terminal**. O programa que lê o que ele digita se chama **shell**: recebe um comando, executa e mostra o resultado.

Um comando tem três partes: o nome, as opções, que ajustam o comportamento, e os argumentos, que dizem sobre o que agir. Em `ls -l /etc`, o comando `ls` lista arquivos, a opção `-l` pede detalhes, e `/etc` é a pasta.

| Comando | Faz |
|---|---|
| `pwd`, `cd`, `ls -l` | Diz onde estou, muda de pasta, lista |
| `cat`, `less`, `tail -f` | Mostra um arquivo; mostra por páginas; acompanha o fim dele ao vivo |
| `grep texto arquivo` | Procura |
| `man comando` | Abre o manual |
| `sudo comando` | Executa como administrador |

A força do terminal está em **combinar** programas pequenos. O símbolo `|` (*pipe*) liga a saída de um à entrada do outro, e `>` grava a saída em um arquivo:

```bash
ss -tan | grep ESTAB                         # lista conexões e filtra as ativas
curl -s https://example.com > pagina.html    # baixa uma página e a guarda
```

`Ctrl+C` interrompe o programa atual. E um hábito que evita desastres: leia e entenda um comando **antes** de executá-lo com `sudo`, principalmente se ele veio da Internet.

---

## 9.2 Processos: programas em ação

O programa da loja é um arquivo no disco. Parado, não faz nada. Quando alguém o executa, o sistema cria um **processo**: o programa em funcionamento, com memória própria, um **dono** e um número, o **PID** (*Process ID*). O mesmo programa pode gerar vários processos, assim como uma receita pode render vários bolos.

Alguns processos não têm janela nem usuário à frente. Ficam em segundo plano, esperando pedidos. São os **serviços**, ou ***daemons***. O servidor Web da loja é um deles, e o sistema o inicia sozinho quando a máquina liga.

```bash
ps aux                         # todos os processos
systemctl status ssh           # estado de um serviço
journalctl -u ssh -n 20        # as últimas 20 mensagens que ele registrou
kill 1234                      # pede ao processo 1234 que termine
```

O nome do serviço varia: `ssh` no Debian e no Ubuntu, `sshd` no Fedora.

Essa distinção tem uso imediato. Se Ana ligar dizendo "o servidor caiu", ela pode estar descrevendo três situações bem diferentes:

- a **máquina** não responde: falta energia ou rede;
- a máquina responde, mas o **processo** morreu;
- o processo está vivo, mas o **serviço** devolve erros.

Cada uma pede uma ação própria. Reiniciar a máquina "resolve" as três e apaga as pistas de todas.

---

## 9.3 Quem pode o quê

Todo processo age **em nome de um usuário** e só pode o que ele pode. Um deles, o **root**, é o administrador, que quase nada impede. Cada arquivo tem um dono, um grupo e permissões separadas para dono, grupo e todos os outros:

```
-rw-r-----  1 bob  loja  520  config.ini
 │  │  │
 │  │  └─ outros: nada
 │  └──── grupo loja: lê
 └─────── dono, bob: lê e escreve
```

| Letra | Valor | Em arquivo | Em pasta |
|---|---|---|---|
| `r` | 4 | Ler | Listar os nomes |
| `w` | 2 | Alterar | Criar e apagar itens |
| `x` | 1 | Executar | Entrar |

Os valores se somam, o que dá a notação numérica. Para reproduzir a figura: dono com leitura e escrita (4 + 2 = 6), grupo com leitura (4), outros com nada (0).

```bash
chmod 640 config.ini           # permissões
chown bob:loja config.ini      # dono e grupo
```

O arquivo contém a senha do banco de dados. Um dia o programa da loja falha com "permissão negada", e um fórum recomenda `chmod 777`. Funciona, porque libera tudo a **todos**, inclusive a qualquer outro processo da máquina. A correção certa é perguntar: com qual usuário a loja roda, e ele pertence ao grupo `loja`?

### Por que isso é um assunto de rede

O servidor Web recebe dados de desconhecidos o dia todo. Se um deles explorar uma falha, passará a dar ordens **com as permissões daquele processo**. Rodando como um usuário limitado, o estrago fica contido nos arquivos dele. Rodando como `root`, a máquina inteira foi entregue.

Há uma complicação. No Linux, por padrão, só processos privilegiados podem usar portas abaixo de 1024, e a Web usa a 80 e a 443. Muitos servidores resolvem assim: começam com privilégio, abrem a porta e em seguida **abrem mão** dele, antes de atender o primeiro cliente.

---

## 9.4 O kernel: o intermediário obrigatório

Quando o navegador quer enviar dados, ele não fala com a placa de rede. Pede ao **kernel**, o núcleo do sistema operacional:

```
[ navegador ]  [ servidor Web ]     ← programas (espaço do usuário)
------------- chamadas de sistema -------------
[ TCP/UDP | IP | rotas | firewall ] ← kernel
[ driver ]                          ← kernel: conhece o modelo da placa
[ placa de rede ]
```

Por que essa barreira? Sem ela, qualquer programa poderia ler o tráfego dos outros ou travar a placa. O kernel roda com privilégio total e arbitra; os programas fazem pedidos, chamados **chamadas de sistema**: "conecte", "envie", "receba".

Aqui as camadas do capítulo 3 ganham endereço. A de aplicação vive nos programas. Transporte e rede vivem no kernel. Enlace e física, no driver e na placa. É por isso que todos os programas de uma máquina compartilham o mesmo TCP e que melhorá-lo exige atualizar o sistema operacional, detalhe que explicará a existência do QUIC no capítulo 11.

Como todo pedido passa por ali, dá para observá-los. O comando `strace` lista as chamadas de sistema de um programa, e mostra com quem ele fala sem que se capture um único pacote. Voltaremos a isso no capítulo 15.

---

## 9.5 Interfaces e rotas

Uma máquina se liga à rede por **interfaces**. Algumas são placas de verdade; outras existem só em software.

```bash
ip link          # interfaces e estado (UP ou DOWN)
ip addr          # endereços IP de cada uma
ip route         # tabela de rotas
```

| Interface | O que é |
|---|---|
| `lo` | *Loopback*: a máquina falando consigo mesma |
| `eth0`, `enp3s0` | Placa com cabo |
| `wlan0`, `wlp2s0` | Placa Wi-Fi |
| `tun0`, `wg0` | Túnel de VPN |
| `docker0`, `veth…` | Redes virtuais de contêineres |

Havendo várias, a tabela de rotas decide por qual sair, com a regra do prefixo mais longo. Ter duas interfaces **não** transforma a máquina em roteador. Se chegar por uma delas um pacote destinado a outra rede, o Linux por padrão o descarta. É uma proteção: um notebook ligado ao mesmo tempo à rede da empresa e ao Wi-Fi da rua não deve virar ponte entre as duas. Quem quiser esse comportamento precisa ativá-lo e lembrar que o **outro lado** também precisa de uma rota de volta.

### Contêineres

Um **contêiner** é um grupo de processos que o kernel isola dos demais, dando-lhes uma visão própria do sistema: seus arquivos, suas interfaces, suas rotas. Não é uma máquina completa, pois compartilha o kernel com as outras aplicações. Bob empacota a loja em um e o banco de dados em outro.

Isso gera um erro clássico. A loja tenta acessar o banco em `127.0.0.1`, "a própria máquina", e falha. Dentro do contêiner, esse endereço é o **próprio contêiner**, onde não há banco nenhum. É preciso usar o nome do contêiner do banco na rede que os liga.

---

## 9.6 Sockets: a tomada da rede

Falta a peça que liga programas e pacotes. Para o programa, uma conexão se parece com um arquivo: abre, lê, escreve, fecha. O objeto que permite isso é o **socket**. O sistema entrega ao programa um número para se referir a ele, o **descritor de arquivo**.

Um servidor começa pedindo ao kernel: "o que chegar a este **endereço** e a esta **porta**, entregue a mim". Isso é **escutar**. (A porta é o número que identifica um programa na máquina; o próximo capítulo a detalha.) A sequência completa:

| Ordem | Servidor | Cliente |
|---|---|---|
| 1 | `socket`: cria o ponto de comunicação | `socket` |
| 2 | `bind`: associa endereço e porta | |
| 3 | `listen`: passa a aceitar uma fila de conexões | |
| 4 | `accept`: espera alguém | `connect`: inicia a conexão |
| 5 | `send` e `recv` | `send` e `recv` |
| 6 | `close` | `close` |

O detalhe engenhoso está no passo 4. O `accept` devolve um **socket novo**, exclusivo daquele cliente, e o original continua escutando. É como uma recepcionista que encaminha cada visitante a um atendente e volta ao balcão. Assim um servidor conversa com milhares ao mesmo tempo. Só não se iluda com o número de atendentes: há um limite de descritores por processo. Um programa que esquece de fechar conexões funciona por dias e um dia para com `Too many open files`.

### Escutar onde?

O endereço escolhido no `bind` decide quem consegue chegar:

| Escuta em | Quem alcança |
|---|---|
| `127.0.0.1` | Só a própria máquina |
| `192.168.0.10` | Quem usa aquele endereço |
| `0.0.0.0` ou `[::]` | Quem chega por **qualquer** interface |

É uma das configurações mais importantes deste livro. O banco de dados da loja só precisa atender a própria loja. Se escutar em `0.0.0.0` e não houver firewall, estará oferecido à Internet inteira.

---

## 9.7 Laboratório: quatro falhas, quatro causas

Vamos juntar tudo. No **terminal 1**, crie uma pasta e ponha no ar um servidor Web mínimo:

```bash
mkdir -p /tmp/lab && cd /tmp/lab && echo "oi, rede" > ola.txt
python3 -m http.server 8000 --bind 127.0.0.1
```

No **terminal 2**, siga o caminho do processo ao pacote:

```bash
ss -tlnp | grep 8000                 # quem escuta na porta 8000, com nome e PID
curl http://127.0.0.1:8000/ola.txt   # oi, rede
ps -o user,pid,cmd -p PID            # troque PID pelo número visto acima
```

Você viu a porta, o processo dono dela e o usuário dono do processo. Agora quebre uma coisa de cada vez, tentando prever o erro antes de olhar:

| Faça | Observe | Causa |
|---|---|---|
| Inicie outro servidor na mesma porta | `Address already in use` | A combinação de endereço e porta já tem dono |
| Pare o servidor e repita o `curl` | `Connection refused` | A máquina responde, mas ninguém escuta |
| Com ele ativo, `chmod 000 ola.txt` | Erro 404 | O processo não tem permissão de leitura |
| Acesse de outro aparelho, pelo IP da rede | Recusado | Ele só escuta em `127.0.0.1` |

O terceiro caso só funciona se você não for `root`, e ensina algo extra: o servidor respondeu "não encontrado", mas o arquivo existe. **A mensagem de erro descreve o que o programa concluiu, não necessariamente o que aconteceu.** Um usuário diria "não abre" nos quatro casos. As causas eram porta, processo, endereço de escuta e permissão.

---

## Resumo

- Um processo é um programa em execução e herda os poderes do seu dono.
- O kernel implementa transporte e rede; os programas pedem por meio de chamadas de sistema.
- O socket liga um programa a um endereço e a uma porta. O endereço de escuta decide quem o alcança.
- `ps`, `ss`, `ip` e `journalctl` respondem às primeiras perguntas de quase todo diagnóstico.

## Exercícios

1. Que permissões `chmod 750` dá a uma pasta? Um usuário fora do grupo consegue listar seu conteúdo?
2. Um serviço funciona com `curl` na própria máquina, mas não a partir de outra. Dê duas hipóteses e o comando que verifica a primeira.
3. Bob muda o servidor Web para rodar como `root` "porque dava erro de permissão". Explique o risco e proponha uma alternativa.
4. Um servidor tem 1.024 descritores disponíveis e deixa de fechar uma conexão a cada 100 atendidas. Depois de quantos atendimentos, aproximadamente, ele para? Por que esse defeito dificilmente aparece em testes?

<details><summary>Respostas</summary>

1. Dono: tudo (7). Grupo: lista e entra (5). Outros: nada (0). Não consegue.
2. Escuta só em `127.0.0.1` (verifique com `ss -tlnp`), ou um firewall bloqueia o acesso externo.
3. Uma falha no servidor daria ao atacante a máquina toda. Descubra qual arquivo gerou o erro e dê ao usuário do serviço, ou ao seu grupo, apenas a permissão que falta.
4. Cerca de 100 mil, um pouco menos, porque alguns descritores já estão em uso. Testes raramente fazem tantos pedidos sem reiniciar o programa.
</details>

## A seguir

Sabemos que um programa escuta em uma porta. Falta o mais difícil: a rede entre os dois lados perde, repete e embaralha pacotes, e mesmo assim a foto do vaso chega intacta. O capítulo 10 constrói essa confiança, peça por peça.

**Fontes:** Tanenbaum, §6.1.3 (operações de socket); Kurose & Ross, §2.7; Forshaw, cap. 2 (kernel, chamadas de sistema e `strace`) e cap. 4 (rotas e encaminhamento); McDonald, cap. 18 (servidor sem `root`). Terminal, permissões, serviços e contêineres foram complementados; veja `ip(8)`, `ss(8)`, `chmod(1)` e `systemctl(1)`.

---

**Navegação:** ← [8. Roteamento](08-roteamento.md) · [Índice](00-indice.md) · [10. Transporte: UDP e TCP](10-transporte-udp-e-tcp.md) →
