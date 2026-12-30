# 15. Captura de tráfego

**O que você vai aprender:** a ver os pacotes de verdade, a escolher onde observá-los e a entender por que interceptar HTTPS exige permissão do próprio aparelho.
**Antes de começar:** a história completa do [capítulo 14](14-a-vida-de-uma-requisicao.md); o papel do switch ([capítulo 4](04-camada-fisica-enlace-e-ethernet.md)).

> **Regra de ouro.** Capture apenas em redes e aparelhos seus ou com **autorização por escrito**. Interceptar comunicações de terceiros é crime no Brasil (Lei 9.296/1996), e invadir dispositivos também (art. 154-A do Código Penal).

---

## 15.1 "Aqui funciona"

Carla escreve à loja: "às vezes a página trava antes de abrir". Bob testa no computador dele, e abre na hora. Os dois têm razão, e a conversa não sai do lugar, porque cada um relata uma impressão. Uma captura de pacotes a encerra: ela mostra o que de fato passou, em que ordem e com que intervalo.

Há duas maneiras de obtê-la. Na **captura passiva**, você recebe uma cópia dos pacotes e só observa, como quem assiste à gravação de uma conversa. Na **captura ativa**, você se coloca **no meio**: os dados passam pelo seu programa, que pode mostrá-los, pausá-los e alterá-los.

| | Passiva | Ativa |
|---|---|---|
| Interfere na conversa? | Não | Sim |
| Lê conteúdo cifrado? | Em geral, não | Sim, se o cliente confiar nela |
| Ferramentas | Wireshark, tcpdump | mitmproxy, Burp, ZAP |
| Melhor para | Diagnóstico e estudo | Testar como um programa reage |

---

## 15.2 O lugar decide o que se vê

Ana instala o Wireshark no notebook, curiosa para ver o que a TV anda enviando. Aparecem os pacotes do notebook, alguns broadcasts e nada da TV. A ferramenta está certa. O **switch** é que entrega cada quadro apenas à porta de destino, e os da TV nunca chegam à placa do notebook.

Muita gente tenta resolver ativando o **modo promíscuo**, que faz a placa aceitar quadros endereçados a outros. Mas ele muda o que a placa **faz com o que recebe**; não faz chegar o que o switch não mandou. É preciso escolher outro ponto:

- **No próprio aparelho.** O mais simples. Vê tudo o que ele envia e recebe.
- **No switch.** Modelos gerenciáveis copiam o tráfego de uma porta para outra, recurso chamado de *port mirroring* ou **SPAN**.
- **No roteador.** Vê o que atravessa redes, mas não conversas internas.
- **No ar.** Uma placa em **modo monitor** capta quadros Wi-Fi alheios. Em redes protegidas, os cabeçalhos aparecem, e o conteúdo vem cifrado.

Observar dos **dois lados** ao mesmo tempo é ainda melhor. Se a loja enviou um segmento e Carla não o recebeu, ele se perdeu no caminho. Nenhuma captura isolada consegue afirmar isso.

---

## 15.3 tcpdump: capturar em um servidor

O servidor da loja não tem tela gráfica. O **tcpdump** funciona no terminal:

```bash
sudo tcpdump -i any -n port 53            # consultas DNS, em qualquer interface
sudo tcpdump -i wlan0 -n arp              # pedidos e respostas ARP
sudo tcpdump -i wlan0 -w captura.pcap     # grava para abrir no Wireshark
```

O `-i` escolhe a interface, e o `sudo` é necessário porque ler o tráfego da máquina inteira é um privilégio (capítulo 9). O `-n` evita que IPs sejam traduzidos em nomes. Sem ele, a própria ferramenta faria consultas DNS e apareceria na captura.

Bob grava no servidor e copia o arquivo para analisá-lo com calma no computador.

---

## 15.4 Wireshark: ler com calma

O **Wireshark** divide a tela em três: a **lista** de pacotes, os **detalhes** do pacote selecionado e os **bytes** brutos. O painel de detalhes é o encapsulamento do capítulo 3 em forma de árvore: Ethernet, dentro dela IP, dentro TCP, dentro HTTP. Clique em um campo, e os bytes correspondentes se destacam abaixo.

Em segundos, há milhares de linhas. A habilidade principal é filtrar, e há dois filtros com sintaxes diferentes:

| Tipo | Quando age | Exemplo |
|---|---|---|
| **Captura** | Antes; o que não combina **não é gravado** | `host 192.0.2.80 and port 443` |
| **Exibição** | Depois; o que não combina só fica escondido | `ip.addr == 192.0.2.80 && tcp` |

Na dúvida, grave mais e filtre a exibição. O que não foi gravado não volta. Alguns filtros úteis:

| Filtro de exibição | Mostra |
|---|---|
| `dns` ou `arp` | O protocolo |
| `http.request` | Pedidos HTTP |
| `tls.handshake.type == 1` | Início de conexões TLS |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Tentativas de conexão |
| `tcp.analysis.retransmission` | Retransmissões, sinal de perda |

Três recursos poupam muito trabalho. **Seguir fluxo TCP** remonta uma conversa inteira. **Estatísticas → Conversas** diz quem falou com quem e quanto. **Estatísticas → Hierarquia de protocolos** dá a visão geral, bom ponto de partida para uma captura desconhecida.

### O caso de Carla

Bob capturou no servidor durante uma das travadas. Filtrou pelo IP de Carla e viu isto (tempos em segundos):

```
0,000  Carla → Loja  SYN
0,000  Loja → Carla  SYN+ACK
1,010  Loja → Carla  SYN+ACK   [retransmissão]
1,055  Carla → Loja  ACK
1,056  Carla → Loja  dados
```

O servidor respondeu na hora. Um segundo depois, sem confirmação, reenviou. Então Carla respondeu em 45 ms. A travada foi a **perda de um pacote** na abertura da conexão, momento em que o TCP ainda não mediu o RTT e usa um prazo inicial de cerca de 1 segundo. O programa da loja é inocente.

O que a captura **não** diz é se o que se perdeu foi o SYN+ACK ou o ACK de Carla. Para saber, seria preciso capturar também do lado dela. Uma boa análise distingue o que foi visto do que foi deduzido.

---

## 15.5 Laboratório: a história do capítulo 14, ao vivo

1. Inicie uma captura no seu notebook, com o filtro de exibição `dns || tcp || arp`.
2. Em um terminal, execute `curl http://example.com/`.
3. Pare e encontre, em ordem: a consulta DNS e a resposta; `SYN`, `SYN+ACK`, `ACK`; `GET / HTTP/1.1`, legível; `200 OK` com o HTML.
4. Repita com `curl https://example.com/`.

Na segunda vez, o DNS e o TCP continuam visíveis, mas o pedido sumiu dentro de `Application Data`. Abra o primeiro pacote TLS, o *Client Hello*, e procure *server name*: é provável que `example.com` esteja lá, em texto claro. É a melhor demonstração do que o TLS protege e do que **não** protege.

(Se não aparecer DNS ou ARP, a resposta provavelmente estava em cache.)

---

## 15.6 Perguntar ao programa

Uma captura mostra pacotes, mas não diz **qual programa** os enviou. Para isso, olhe do lado do sistema:

```bash
ss -tunp                                              # conexões e seus processos
strace -f -e trace=network curl http://example.com/   # chamadas de rede do programa
```

O `strace` mostra os pedidos ao kernel do capítulo 9: `socket`, `connect`, `sendto`, `recvfrom`. É útil quando um programa desconhecido fala com um endereço estranho. E, como ele observa o que o programa **entrega ao kernel**, se o programa cifra os dados antes, você também os verá cifrados.

---

## 15.7 Captura ativa: os proxies

Bob quer examinar o que o aplicativo de celular da loja envia, mas está tudo em HTTPS. Precisa entrar na conversa, com um **proxy** que ele controla. Há vários tipos, que diferem na forma como o proxy descobre o destino:

- **Redirecionamento de porta.** Escuta em uma porta e repassa a um destino fixo.
- **SOCKS.** O cliente diz ao proxy com quem quer falar. Serve a muitos protocolos.
- **Proxy HTTP.** O cliente lhe envia os pedidos. Para HTTPS, envia `CONNECT loja.exemplo:443`, e o proxy abre um túnel que ele próprio, em princípio, não lê.
- **Proxy reverso.** Finge ser o servidor.

### Por que o HTTPS atrapalha, e deve atrapalhar

O TLS existe para impedir alguém no meio. O servidor apresenta um **certificado**, assinado por uma autoridade em que o aparelho confia (capítulo 21). O proxy não tem um certificado válido para `loja.exemplo`. Para que a interceptação funcione, é preciso que o **dono do aparelho** mude no que ele confia:

1. O proxy cria uma autoridade certificadora própria.
2. Bob instala essa autoridade **no aparelho de teste dele**.
3. Quando o aplicativo se conecta, o proxy fabrica um certificado para `loja.exemplo` e abre outra conexão com o servidor real.

```
aplicativo ==TLS 1== proxy ==TLS 2== servidor
                      ^ aqui, texto claro
```

Sem o passo 2, o aplicativo recusa a conexão. Aquele aviso de "conexão não segura" é a defesa trabalhando, e ensina por que ele nunca deve ser ignorado em uma rede alheia. Alguns aplicativos vão além e só aceitam **um** certificado específico, técnica chamada de ***pinning***; esses recusam o proxy mesmo com a autoridade instalada.

**Remova a autoridade ao terminar.** Enquanto ela estiver ali, quem tiver a chave do proxy poderá se passar por qualquer site diante daquele aparelho.

Se um programa não oferece a opção de usar proxy, ainda dá para levar o tráfego até ele, no próprio laboratório: apontar o nome para a sua máquina no arquivo `hosts` ou usar sua máquina como gateway e redirecionar com **DNAT** (capítulo 7).

---

## 15.8 O arquivo de captura é um segredo

Uma captura de dez minutos no servidor pode conter senhas, cookies de sessão, endereços e pedidos de clientes. Quem a tiver tem tudo isso. Capture só o necessário, com filtro e por pouco tempo; guarde o arquivo com acesso restrito; retire os dados pessoais antes de compartilhar; apague quando terminar. Nunca anexe um `.pcap` real a um fórum para pedir ajuda.

---

## Resumo

- Captura passiva observa; ativa fica no meio e pode modificar.
- O ponto de observação define o que se vê. Com switch, cada aparelho vê principalmente o próprio tráfego.
- Filtros de captura descartam; filtros de exibição escondem.
- `ss` e `strace` ligam o tráfego ao programa.
- Interceptar HTTPS exige que o próprio cliente passe a confiar no proxy.

## Exercícios

1. Ana ativou o modo promíscuo e continua sem ver o tráfego da TV. Explique e proponha uma alternativa.
2. Escreva um filtro de exibição para as tentativas de conexão a `192.0.2.80`.
3. Uma captura no servidor mostra muitos SYN chegando, cada um respondido com SYN+ACK, mas nenhum ACK final. Dê duas hipóteses.
4. Em um hotel, o navegador avisa que o certificado do banco é inválido. O que pode estar acontecendo, e o que fazer?

<details><summary>Respostas</summary>

1. O switch não envia à porta dela os quadros da TV, e o modo promíscuo não muda isso. Pode-se capturar no roteador ou espelhar a porta, se o switch permitir.
2. `ip.dst == 192.0.2.80 && tcp.flags.syn == 1 && tcp.flags.ack == 0`
3. As respostas se perdem no caminho de volta (rota ou firewall), ou os IPs de origem são falsos, como em um *SYN flood* (capítulo 20).
4. Alguém, ou o próprio portal do hotel, está respondendo no lugar do banco. Não prossiga. Use outra rede.
</details>

## A seguir

Reconhecemos DNS, TCP e HTTP porque o Wireshark os conhece. E quando o programa usa um protocolo que ninguém documentou, e a tela mostra apenas bytes? No capítulo 16, o detetive é você.

**Fontes:** Forshaw, caps. 2, 4 e 5 e apêndice; Stuttard & Pinto, cap. 20. O caso de Carla foi construído para este livro; o prazo inicial de 1 segundo vem da RFC 6298.

---

**Navegação:** ← [14. A vida de uma requisição](14-a-vida-de-uma-requisicao.md) · [Índice](00-indice.md) · [16. Análise de protocolos](16-analise-de-protocolos.md) →
