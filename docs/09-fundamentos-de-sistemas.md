# 9. Fundamentos de sistemas

**Neste capítulo:** o mínimo de Linux para entender quem, dentro da máquina, envia e recebe pacotes.
**Pré-requisito:** [capítulo 8](08-roteamento.md). O pacote chegou à máquina certa. Agora vamos olhar **dentro** dela. Se você já usa Linux todo dia, leia só 9.5 a 9.7.

---

## 9.1 O terminal

- O **shell** lê um comando, executa e mostra o resultado.
- Formato: `comando opções argumentos`, como em `ls -l /etc`.

| Comando | Faz |
|---|---|
| `pwd`, `cd`, `ls -l` | Onde estou, mudar de pasta, listar |
| `cat`, `less`, `tail -f` | Ler um arquivo; acompanhar o fim dele |
| `grep texto arquivo` | Procurar |
| `man comando` | Manual |
| `sudo comando` | Executar como administrador |

### Juntando comandos

```bash
ss -tan | grep ESTAB           # saída de um vira entrada do outro
curl -s https://example.com > pagina.html    # grava em arquivo
```

- `Ctrl+C` interrompe o programa atual.
- Leia um comando **antes** de executá-lo com `sudo`, principalmente se veio da Internet.

---

## 9.2 Processos e serviços

- **Programa**: arquivo no disco. **Processo**: o programa em execução, com um número (**PID**), um dono e memória própria.
- **Serviço** (ou *daemon*): processo que roda em segundo plano, esperando pedidos. Um servidor Web é um serviço.

```bash
ps aux                         # todos os processos
systemctl status ssh           # estado de um serviço
journalctl -u ssh -n 20        # últimas mensagens dele
kill 1234                      # pede que o processo 1234 termine
```

- O nome do serviço varia: `ssh` no Debian e no Ubuntu, `sshd` no Fedora.

> "O servidor está no ar" pode significar três coisas: a **máquina** responde, o **processo** está rodando ou o **serviço** atende corretamente. O diagnóstico separa as três.

---

## 9.3 Usuários e permissões

- Todo processo roda **como um usuário** e só pode o que ele pode.
- **root** é o administrador: quase nada o impede.

```
-rw-r-----  1 ana  loja  520  config.ini
 │  │  │
 │  │  └─ outros: nada
 │  └──── grupo loja: lê
 └─────── dona, ana: lê e escreve
```

| Letra | Em arquivo | Em pasta |
|---|---|---|
| `r` | Ler | Listar |
| `w` | Alterar | Criar e apagar itens |
| `x` | Executar | Entrar |

```bash
chmod 640 config.ini           # 6=rw-, 4=r--, 0=---: o mesmo da figura
chown ana:loja config.ini      # dona e grupo
```

- `chmod 777` "resolve" o erro liberando tudo a todos. Quase sempre é a correção errada.

### Por que importa para a rede

- Se um servidor Web for invadido, o atacante herda as permissões **do usuário do processo**. Rodar como `root` entrega a máquina inteira.
- No Linux, abrir portas abaixo de 1024 exige, por padrão, privilégio. Muitos servidores abrem a porta e depois **reduzem** os próprios privilégios.

---

## 9.4 Quem faz o trabalho: o kernel

```
[ navegador ]  [ servidor Web ]     ← programas (espaço do usuário)
------------- chamadas de sistema -------------
[ TCP/UDP | IP | rotas | firewall ] ← kernel
[ driver ]
[ placa de rede ]
```

- O **kernel** implementa TCP, UDP e IP. O programa só pede: "conecte", "envie", "receba".
- O kernel roda com privilégio alto; os programas, com privilégio limitado. Eles não tocam a placa de rede diretamente.
- Esses pedidos são **chamadas de sistema**. Observá-las com `strace` revela a comunicação de um programa sem capturar pacotes (capítulo 15).
- Retome o capítulo 3: a camada de aplicação vive nos programas; transporte e rede, no kernel; enlace e física, no driver e na placa.

---

## 9.5 Interfaces e rotas

```bash
ip link          # interfaces e estado (UP/DOWN)
ip addr          # endereços IP de cada interface
ip route         # tabela de rotas
```

| Interface | O que é |
|---|---|
| `lo` | *Loopback*: a máquina falando consigo mesma |
| `eth0`, `enp3s0` | Cabo |
| `wlan0`, `wlp2s0` | Wi-Fi |
| `tun0`, `wg0` | Túnel de VPN |
| `docker0`, `veth…` | Redes virtuais de contêineres |

- Uma máquina pode ter várias interfaces, e a tabela de rotas escolhe por qual sair.
- Ter duas interfaces **não** a torna um roteador. Por padrão, o sistema descarta pacotes que precisariam passar de uma para a outra. É uma proteção: ativar o encaminhamento é uma decisão consciente.
- Ao ativá-lo, lembre que o **outro lado** também precisa de uma rota de volta.
- **Contêineres** têm interfaces, rotas e portas próprias. Por isso `127.0.0.1` dentro de um contêiner é o **contêiner**, não a máquina.

---

## 9.6 Sockets

- Para o programa, uma conexão se parece com um arquivo: ele abre, lê, escreve e fecha.
- Esse objeto é o **socket**. O sistema o identifica por um número, o **descritor de arquivo**.
- Um servidor pede ao kernel: "entregue a mim o que chegar neste **endereço** e nesta **porta**". Isso se chama **escutar**.

### As operações básicas

| Operação | Quem usa | Faz |
|---|---|---|
| `socket` | Os dois | Cria o ponto de comunicação |
| `bind` | Servidor | Associa um endereço e uma porta |
| `listen` | Servidor | Aceita formar fila de conexões |
| `accept` | Servidor | Espera e entrega **um novo socket** para cada cliente |
| `connect` | Cliente | Inicia a conexão |
| `send` / `recv` | Os dois | Enviam e recebem |
| `close` | Os dois | Encerra |

- O socket que escuta continua livre para o próximo cliente. É assim que um servidor atende muitos ao mesmo tempo.
- O capítulo 10 usa essas operações em Python.

### Em qual endereço escutar

| Endereço de escuta | Quem alcança |
|---|---|
| `127.0.0.1` | Só a própria máquina |
| `192.168.0.10` | Quem chega por aquela interface |
| `0.0.0.0` / `[::]` | Quem chega por **qualquer** interface |

- Só um processo, em geral, pode escutar em cada combinação de endereço e porta. O segundo recebe `Address already in use`.
- Há limite de descritores por processo. Um servidor que esquece de fechar conexões para com `Too many open files`.

---

## 9.7 Laboratório: do processo ao pacote

**Terminal 1**, um servidor em uma pasta vazia:

```bash
mkdir -p /tmp/lab && cd /tmp/lab && echo "oi, rede" > ola.txt
python3 -m http.server 8000 --bind 127.0.0.1
```

**Terminal 2:**

```bash
ss -tlnp | grep 8000                 # quem escuta, com nome e PID
curl http://127.0.0.1:8000/ola.txt   # oi, rede
ps -o user,pid,cmd -p PID            # troque PID pelo número visto acima
```

Agora provoque as falhas:

| Faça | Observe |
|---|---|
| Inicie um segundo servidor na mesma porta | `Address already in use` |
| Pare o servidor com `Ctrl+C` e repita o `curl` | `Connection refused` |
| `chmod 000 ola.txt`, com o servidor ativo e sem ser root | Erro 404: o processo não consegue ler |
| Acesse pelo IP da rede, de outro aparelho | Recusado: ele só escuta em `127.0.0.1` |

Cada erro tem uma causa **diferente**: porta, processo, permissão e endereço de escuta.

---

## Resumo

- Processos têm dono, e o dono define o que podem fazer.
- O kernel implementa a rede; os programas a usam por meio de sockets.
- Interfaces e rotas dizem por onde sair; endereço e porta dizem quem recebe.
- `ps`, `ss`, `ip` e `journalctl` respondem à maioria das perguntas iniciais.

## Exercícios

1. Um serviço funciona com `curl` na própria máquina, mas não a partir de outra. Cite duas hipóteses.
2. Por que não rodar o servidor Web como `root`?
3. Uma aplicação em contêiner tenta acessar o banco em `127.0.0.1` e falha, embora o banco rode na mesma máquina. Por quê?

<details><summary>Respostas</summary>

1. Ele escuta só em `127.0.0.1`, ou um firewall bloqueia o acesso externo.
2. Porque uma falha no servidor daria ao atacante o controle total da máquina.
3. Dentro do contêiner, `127.0.0.1` é o próprio contêiner. É preciso usar o nome ou o endereço do banco na rede dos contêineres.
</details>

**Fontes:** Tanenbaum, §6.1.3 (operações de socket); Kurose & Ross, §2.7; Forshaw, cap. 2 (kernel, chamadas de sistema e `strace`) e cap. 4 (tabela de rotas e encaminhamento); McDonald, cap. 18 (servidor sem `root`). Terminal, permissões, serviços e contêineres foram complementados; veja os manuais `ip(8)`, `ss(8)`, `chmod(1)` e `systemctl(1)`.

---

**Navegação:** ← [8. Roteamento](08-roteamento.md) · [Índice](00-indice.md) · [10. Transporte: UDP e TCP](10-transporte-udp-e-tcp.md) →
