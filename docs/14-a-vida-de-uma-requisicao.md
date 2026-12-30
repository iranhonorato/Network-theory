# 14. A vida de uma requisição

**O que você vai aprender:** nada de novo, e é esse o objetivo. Vamos reunir os capítulos 1 a 13 em uma só história e verificar se as peças se encaixam.
**Antes de começar:** todos os anteriores. Em cada etapa, tente prever o que vem antes de ler.

---

## 14.1 O segundo que faltava explicar

No capítulo 1, Ana digitou `loja.exemplo` e a foto de um vaso apareceu. Prometemos explicar o que aconteceu nesse segundo. O notebook acaba de ser ligado, com todos os caches vazios. Os personagens:

| Peça | IP | MAC |
|---|---|---|
| Notebook | nenhum, ainda | `N` |
| Roteador, lado de dentro | 192.168.0.1 | `R` |
| Roteador, lado de fora | 203.0.113.5 | — |
| Resolvedor DNS do provedor | 198.51.100.53 | — |
| Servidor da loja | 192.0.2.80 | — |

Para enxergar cada passo, começaremos com `http://`, sem criptografia. Ela entra em 14.6.

---

## 14.2 Entrar na rede

O notebook ouve os *beacons*, reconhece "Casa da Ana", prova que sabe a senha e se associa ao ponto de acesso (capítulo 5). Agora tem um enlace, mas nenhum endereço. Pergunta a todos (capítulo 7):

```
Quadro:  N → FF:FF:FF:FF:FF:FF
Pacote:  0.0.0.0 → 255.255.255.255
UDP:     68 → 67
Dados:   DHCP Discover
```

Quatro mensagens depois, tem o IP `192.168.0.10/24`, o gateway `192.168.0.1` e o servidor DNS `198.51.100.53`. Só recebeu números. Ainda não falou com ninguém fora de casa.

---

## 14.3 Descobrir onde fica a loja

O navegador precisa de um IP. O sistema prepara uma consulta DNS para `198.51.100.53`, e surge a pergunta que todo host faz: **está na minha rede?** Comparando os primeiros 24 bits, não. O pacote deve ir ao gateway.

Para isso, falta o MAC do gateway. O notebook interrompe tudo e faz um **ARP**: "quem tem 192.168.0.1?". A resposta é `R`. Só agora o primeiro pacote útil sai:

```
Quadro:  N → R                              (o próximo salto)
Pacote:  192.168.0.10 → 198.51.100.53       (o destino final)
UDP:     50500 → 53
Dados:   "registro A de loja.exemplo?"
```

> Pare nessas linhas. O **MAC** é do roteador, e o **IP** é do servidor DNS. Dois destinos diferentes no mesmo pacote, cada um certo em sua camada. Se isso já lhe parece natural, você entendeu a ideia central das redes.

O que ocorre em seguida:

1. O roteador recebe o quadro, retira o pacote, diminui o TTL e aplica o **NAT**: a origem passa a ser `203.0.113.5:40001`. Anota a troca.
2. Dentro do provedor, roteadores que aprenderam as rotas por **OSPF** o levam ao resolvedor.
3. O resolvedor, com o cache vazio, pergunta à raiz, a `.exemplo` e ao servidor autoritativo.
4. A resposta, `192.0.2.80`, volta a `203.0.113.5:40001`. O roteador consulta sua anotação e a entrega ao notebook.

---

## 14.4 Conectar

Com o IP em mãos, o navegador pede uma conexão TCP à porta 80:

```
192.168.0.10:51000 → 192.0.2.80:80   SYN
192.0.2.80:80 → 192.168.0.10:51000   SYN+ACK
192.168.0.10:51000 → 192.0.2.80:80   ACK
```

O ARP não se repete, pois o MAC do gateway está em cache. Os pacotes cruzam vários sistemas autônomos, por rotas anunciadas em **BGP** e escolhidas segundo contratos que Ana nunca verá. Em cada roteador, o quadro é descartado e refeito; os IPs seguem os mesmos desde a saída do NAT.

No servidor, o kernel reconhece a porta 80, encontra o processo que a escuta e lhe entrega um **socket novo**, só para Ana (capítulo 9).

---

## 14.5 Pedir e receber

```http
GET / HTTP/1.1
Host: loja.exemplo
```

O programa de Bob consulta o banco de dados, monta o HTML e o escreve no socket. O TCP o corta em segmentos e, por ser uma conexão nova, começa em **partida lenta**: cerca de dez, depois vinte.

O navegador lê o HTML à medida que chega, monta o DOM, encontra a imagem do vaso e faz um segundo pedido pela **mesma** conexão. Os bytes da foto atravessam a fila do provedor, o NAT e o Wi-Fi, talvez com uma ou duas retransmissões no rádio que ninguém percebe. A foto aparece.

---

## 14.6 Com HTTPS

Hoje a loja usa HTTPS, e entre conectar e pedir há mais uma etapa, o **TLS** (capítulo 21), na porta 443. Os dois lados combinam chaves, o servidor prova sua identidade com um certificado, e todo o HTTP passa a viajar cifrado.

O que quem observa ainda enxerga? IPs, portas, horários, volumes e, em geral, o nome do site. Não enxerga a página pedida, o conteúdo nem os cookies.

---

## 14.7 Fazendo as contas

RTT de 40 ms até a loja e de 10 ms até o resolvedor, que já tem o nome em cache:

| Etapa | Idas e voltas | Tempo |
|---|---|---|
| DNS | 1 até o resolvedor | 10 ms |
| TCP | 1 até a loja | 40 ms |
| TLS 1.3 | 1 até a loja | 40 ms |
| Pedido e primeiro byte | 1 até a loja | 40 ms, mais o tempo do servidor |
| **Total** | | **130 ms**, mais o servidor |

Três viagens até a loja antes do primeiro byte da página. A conta explica várias escolhas dos capítulos anteriores. Uma CDN encurta as três. Reaproveitar a conexão elimina duas. O QUIC junta TCP e TLS em uma. Dobrar a banda não muda nenhuma linha.

---

## 14.8 Quando algo falha

A mesma história, lida como perguntas, vira um método de diagnóstico:

| Pergunta | Comando | Se a resposta for não |
|---|---|---|
| Tenho enlace? | `ip link` | Cabo ou Wi-Fi |
| Tenho IP? | `ip addr` | DHCP |
| Alcanço o gateway? | `ping 192.168.0.1` | Rede local |
| Alcanço a Internet? | `ping 1.1.1.1` | Provedor ou rota |
| O nome resolve? | `dig loja.exemplo` | DNS |
| A porta responde? | `nc -vz loja.exemplo 443` | Firewall, ou serviço parado |
| A aplicação responde? | `curl -v https://loja.exemplo` | TLS ou servidor |

A ordem importa, porque cada etapa depende das anteriores. **O primeiro "não" aponta onde procurar.** É uma aproximação, já que alguns equipamentos ignoram o `ping` e mesmo assim funcionam. O capítulo 17 a transforma em um método completo.

---

## 14.9 A mesma viagem, com outros olhos

Releia a história perguntando, em cada passo: **como o notebook sabe que isso é verdade?** Quase sempre, não sabe.

| Etapa | No que se confiou sem conferir | Onde o livro trata |
|---|---|---|
| Wi-Fi | O nome da rede é de quem diz ser | 20 e 21 |
| DHCP | Quem respondeu é o servidor legítimo | 7 e 20 |
| ARP | Quem respondeu é o roteador | 7 e 20 |
| DNS | A resposta é autêntica | 12 e 20 |
| BGP | O vizinho anuncia a verdade | 8 e 20 |
| HTTP | Ninguém lê nem altera no caminho | 21 |
| Aplicação | O visitante só envia o esperado | 25 a 31 |

Cada linha foi uma decisão razoável de uma época em que todos se conheciam. Juntas, elas são o mapa da segunda metade deste livro.

---

## Resumo

- Abrir uma página envolve Wi-Fi, DHCP, ARP, DNS, TCP, TLS e HTTP, apoiados em IP, NAT e roteamento.
- O MAC indica o próximo salto; o IP, o destino.
- O tempo até o primeiro byte é, sobretudo, número de viagens vezes RTT.
- Percorrer as etapas em ordem é diagnosticar; questionar a confiança em cada uma é pensar em segurança.

## Exercícios

1. Feche o livro e conte a história em voz alta, do Wi-Fi à foto. Onde você travou? Releia aquele capítulo.
2. `ping 1.1.1.1` funciona, mas nenhum site abre. O que verificar primeiro?
3. Um segundo depois, Ana clica em outro produto da loja. Quais etapas são puladas, e quanto tempo se economiza na conta de 14.7?
4. Escreva os MACs e IPs do SYN em dois pontos: no Wi-Fi da casa e logo após o roteador doméstico.

<details><summary>Respostas</summary>

1. Pessoal. Travar é informação útil.
2. O DNS, com `dig`. O teste usou um IP e, por isso, não dependeu de nomes.
3. DHCP, ARP, DNS, TCP e TLS, se a conexão continuar aberta. Restam 40 ms mais o servidor: economia de 90 ms.
4. No Wi-Fi: MAC de N para R (passando pelo ponto de acesso), IP de 192.168.0.10 para 192.0.2.80. Depois: MACs do enlace com o provedor, IP de 203.0.113.5 para 192.0.2.80, por causa do NAT.
</details>

## A seguir

Contamos a história como ela **deveria** acontecer. A loja abriu, os clientes chegaram e, com eles, as primeiras reclamações. Está na hora de parar de imaginar os pacotes e começar a vê-los.

**Fontes:** estrutura inspirada em Kurose & Ross, §6.7 (*A Day in the Life of a Web Page Request*); McDonald, cap. 2.

---

**Navegação:** ← [13. HTTP e a Web](13-http-e-a-web.md) · [Índice](00-indice.md) · [15. Captura de tráfego](15-captura-de-trafego.md) →
