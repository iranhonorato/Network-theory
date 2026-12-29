# 15. Captura de tráfego

**Neste capítulo:** ver com os próprios olhos o que o capítulo 14 contou.
**Pré-requisito:** [capítulo 14](14-a-vida-de-uma-requisicao.md). Você vai reconhecer cada quadro daquela história.

> **Regra de ouro.** Capture apenas em redes e aparelhos seus ou com **autorização por escrito**. Interceptar comunicações de terceiros é crime no Brasil (Lei 9.296/1996), e invadir dispositivos também (art. 154-A do Código Penal).

---

## 15.1 Captura passiva e ativa

| | Passiva | Ativa |
|---|---|---|
| Como | Observa cópias dos pacotes | Fica **no meio** da conversa |
| Altera o tráfego? | Não | Pode alterar |
| Ferramentas | Wireshark, tcpdump | Burp, mitmproxy, ZAP |
| Boa para | Diagnóstico, estudo | Testar como um programa reage |

---

## 15.2 Onde capturar

- **Na própria máquina**: o mais simples. Vê o tráfego dela.
- **No switch**: por padrão, um computador **não** vê o tráfego dos outros (capítulo 4). Um switch gerenciável pode copiar uma porta para outra (*port mirroring*, ou SPAN).
- **No roteador**: vê o que passa entre as redes.
- **No Wi-Fi**: o modo monitor capta quadros do ar, mas o conteúdo aparece cifrado em redes protegidas.

**Modo promíscuo**: a placa aceita quadros que não são endereçados a ela. Só ajuda se eles chegarem até a placa.

---

## 15.3 tcpdump

```bash
sudo tcpdump -i any -n port 53            # consultas DNS
sudo tcpdump -i wlan0 -n arp              # pedidos e respostas ARP
sudo tcpdump -i wlan0 -w captura.pcap     # salva para abrir no Wireshark
```

- `-n` evita traduzir IPs em nomes, o que geraria mais tráfego DNS.

---

## 15.4 Wireshark

A tela tem três painéis: **lista** de pacotes, **detalhes** por camada e **bytes** brutos. O painel de detalhes mostra o encapsulamento do capítulo 3.

### Dois tipos de filtro

| Tipo | Quando | Exemplo |
|---|---|---|
| **Captura** | Antes; descarta o resto | `host 192.0.2.80 and port 443` |
| **Exibição** | Depois; só esconde | `ip.addr == 192.0.2.80 && tcp` |

### Filtros de exibição úteis

| Filtro | Mostra |
|---|---|
| `dns` | Consultas e respostas |
| `arp` | ARP |
| `http.request` | Pedidos HTTP |
| `tls.handshake.type == 1` | Início de conexões TLS |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Tentativas de conexão |
| `tcp.analysis.retransmission` | Retransmissões (perda) |

### Recursos importantes

- **Seguir fluxo TCP**: remonta a conversa inteira.
- **Estatísticas → Conversas**: quem falou com quem e quanto.
- **Estatísticas → Hierarquia de protocolos**: visão geral.

---

## 15.5 Laboratório: a requisição na prática

1. Inicie a captura com o filtro de exibição `dns || tcp || arp`.
2. Em um terminal: `curl http://example.com/`
3. Pare e procure, em ordem:
   - a consulta DNS e a resposta;
   - `SYN`, `SYN+ACK`, `ACK`;
   - `GET / HTTP/1.1`, legível;
   - `200 OK` com o HTML.
4. Repita com `curl https://example.com/`. O DNS e o TCP continuam visíveis, mas o HTTP sumiu dentro de `Application Data`.

É a melhor demonstração do que o TLS protege e do que **não** protege.

---

## 15.6 Ver pelo lado do programa

Às vezes é mais fácil observar o **programa** do que a rede:

```bash
ss -tunp                                   # conexões e processos
strace -f -e trace=network curl http://example.com/
```

- `strace` mostra as chamadas ao sistema: `socket`, `connect`, `sendto`, `recvfrom`.
- Vantagem: você sabe exatamente **qual programa** gerou o tráfego.

---

## 15.7 Proxies: captura ativa

### Tipos

- **Redirecionamento de porta**: escuta em uma porta e repassa a um destino fixo.
- **SOCKS**: o cliente diz ao proxy com quem quer falar. Serve para vários protocolos.
- **Proxy HTTP**: o cliente envia pedidos completos ao proxy. Para HTTPS, usa `CONNECT`, que abre um túnel.
- **Proxy reverso**: finge ser o servidor.

### Interceptando o próprio HTTPS

1. O proxy cria uma **autoridade certificadora** própria.
2. Você a instala **no seu aparelho de teste**.
3. O proxy apresenta ao navegador um certificado gerado na hora e abre outra conexão com o servidor.

```
navegador ==TLS 1== proxy ==TLS 2== servidor
                      ^ texto claro aqui
```

- Isso só funciona porque **você** decidiu confiar no proxy. Sem isso, o navegador acusa erro. É a defesa funcionando.
- **Remova o certificado** ao terminar.
- Alguns aplicativos fixam o certificado esperado (*pinning*) e recusam o proxy.

### Desviar o tráfego de um programa sem opção de proxy

- editar o arquivo `hosts` para apontar o nome à sua máquina;
- configurar sua máquina como gateway e usar **DNAT** no firewall;
- em laboratório isolado, técnicas de redirecionamento como ARP spoofing, vistas no capítulo 20.

---

## 15.8 Cuidados com capturas

- Um arquivo `.pcap` pode conter senhas, cookies e dados pessoais. Trate-o como **segredo**.
- Filtre e anonimize antes de compartilhar.
- Capture só o necessário e apague depois.

---

## Resumo

- Passiva observa; ativa fica no meio e pode modificar.
- Em redes com switch, você vê principalmente o próprio tráfego.
- Wireshark mostra cada camada; `strace` e `ss` mostram o programa responsável.
- Interceptar HTTPS exige que o cliente confie no proxy.

## Exercícios

1. Você capturou no seu notebook e não vê o tráfego da TV. Por quê?
2. Escreva um filtro de exibição para tentativas de conexão a `192.0.2.80`.
3. Em uma captura há muitos `SYN` sem resposta. Cite duas hipóteses.

<details><summary>Respostas</summary>

1. O switch envia os quadros da TV somente à porta dela.
2. `ip.dst == 192.0.2.80 && tcp.flags.syn == 1 && tcp.flags.ack == 0`
3. Firewall descartando em silêncio, ou host fora do ar.
</details>

**Fontes:** Forshaw, caps. 2, 4 e 5 e apêndice; Stuttard & Pinto, cap. 20.

---

**Navegação:** ← [14. A vida de uma requisição](14-a-vida-de-uma-requisicao.md) · [Índice](00-indice.md) · [16. Análise de protocolos](16-analise-de-protocolos.md) →
