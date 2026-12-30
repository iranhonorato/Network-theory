# 21. TLS, VPN e Wi-Fi seguro

**O que você vai aprender:** como as peças da criptografia se encaixam em protocolos reais e até onde vai a proteção de cada um.
**Antes de começar:** Diffie–Hellman, assinatura, certificado e criptografia autenticada ([capítulo 19](19-criptografia.md)); os ataques do [capítulo 20](20-ataques-a-rede.md).

---

## 21.1 Quantos cadeados há nessa mesa?

Ana volta ao café. O Wi-Fi pede senha, ela liga a VPN do escritório e abre a loja em HTTPS. São três proteções. Alguma sobra?

Cada uma termina em um lugar diferente:

```
notebook ═══ Wi-Fi do café ═══ provedor ═══ escritório ═══ loja
   |--WPA--|
   |------------------- VPN --------------------|
   |------------------------ TLS ------------------------|
```

| Camada | Protocolo | Protege |
|---|---|---|
| Aplicação | PGP, Signal | A mensagem, de uma pessoa a outra |
| Transporte | **TLS**, QUIC | Uma conexão entre dois programas |
| Rede | **IPsec**, WireGuard | Todo o tráfego entre duas máquinas ou redes |
| Enlace | **WPA2, WPA3** | O trecho de rádio |

Quanto mais alta a camada, mais **longe** vai a proteção. Quanto mais baixa, mais **coisas** ela cobre de uma vez. A VPN esconde do café até os nomes que Ana consulta; o TLS protege o último trecho, que a VPN já não cobre. Elas se somam.

---

## 21.2 TLS: montando as peças

O **TLS** (*Transport Layer Security*) é o "S" de HTTPS. O nome antigo, SSL, ainda aparece por aí. Ele oferece sigilo, integridade e autenticação do servidor. Em vez de decorar suas mensagens, vamos projetá-lo a partir dos ataques.

**Todos escutam.** Os dois lados trocam valores de Diffie–Hellman, sorteados na hora, e obtêm uma chave comum. Só que com quem?

**Alguém pode estar no meio.** O servidor envia seu certificado, que liga o nome `loja.exemplo` a uma chave pública. Mas o certificado é público, e qualquer um o copia.

**Ele tem mesmo a chave privada?** O servidor **assina a conversa até ali**, incluindo os valores de Diffie–Hellman. Um intermediário teria trocado esses valores, e a assinatura não conferiria. É essa etapa que solda o acordo de chaves à identidade.

**Alguém alterou a negociação?** Um atacante poderia retirar da lista do cliente os algoritmos fortes, forçando os dois a um fraco. Por isso cada lado envia no fim um código, o *Finished*, calculado sobre tudo o que foi dito. Se as versões divergirem, a conexão cai.

O resultado é o **handshake do TLS 1.3**:

```
Notebook                                         Loja
  | -- ClientHello: algoritmos, valor DH ------->  |
  | <- ServerHello: escolha, valor DH -----------  |
  |    [daqui em diante, cifrado]                  |
  | <- Certificado, assinatura, Finished --------  |
  | -- Finished, e já o pedido HTTP ------------>  |
```

O notebook envia seu valor de Diffie–Hellman já na primeira mensagem, apostando que a loja aceitará o grupo escolhido. Por isso basta **1 RTT** antes do pedido; no TLS 1.2, eram 2. Dali em diante, os dados usam AES-GCM ou ChaCha20-Poly1305.

| Versão | Situação |
|---|---|
| SSL 2 e 3, TLS 1.0 e 1.1 | Obsoletas; desative |
| TLS 1.2 | Aceitável, com boas opções |
| **TLS 1.3** | Recomendada; retirou as opções perigosas |

Os livros-base detalham versões anteriores, em que o cliente cifrava a chave com o RSA do servidor. Esse método foi removido no TLS 1.3 porque não tem sigilo futuro: quem roubasse a chave privada decifraria todas as conversas gravadas.

### Onde o TLS termina

Quem observa ainda vê IPs, horários e volumes. Vê, em geral, o **nome do site**, que viaja no primeiro pacote em um campo chamado **SNI** (*Server Name Indication*): o servidor precisa saber qual certificado apresentar antes de haver cifra. Uma extensão mais nova, o ECH, o esconde quando os dois lados a suportam.

E o TLS entrega os dados **ao servidor**. Se a loja os guarda sem cuidado ou tem uma falha de programação, ele não ajuda. Um ataque de injeção viaja perfeitamente cifrado.

---

## 21.3 HTTPS sem brechas

Bob obtém um certificado gratuito e automatizado, no **Let's Encrypt**. O protocolo ACME verifica que ele controla o domínio e emite o certificado sem intervenção humana. O cadeado aparece. Falta uma coisa.

Carla digita `loja.exemplo`, sem `https://`. O navegador pode começar em HTTP, e a loja a redireciona. Aquele **primeiro** pedido vai em claro. Um intermediário no café pode interceptá-lo, conversar com a loja em HTTPS e continuar falando HTTP com Carla. Ela vê a loja verdadeira, sem cadeado, e talvez não repare. É o ***SSL stripping***.

A resposta é o **HSTS** (*HTTP Strict Transport Security*):

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Ao receber esse cabeçalho, o navegador grava: "durante um ano, com este site, só HTTPS", e nem tenta de outro jeito. Resta a primeiríssima visita, que pode ser coberta por uma lista embutida nos navegadores. Teste com `max-age` curto antes: se algum subdomínio ainda não tiver HTTPS, ele ficará inacessível.

O conjunto completo: certificado, redirecionamento, HSTS, cookies com `Secure` e **renovação automática monitorada**. Esta última deixou de ser opcional. A validade máxima dos certificados públicos caiu para 200 dias em março de 2026 e está programada para cair a 100 em 2027 e a 47 em 2029. Quem renova à mão vai esquecer.

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

> **Um erro grave no código.** Um programa da loja falha ao verificar um certificado, e alguém acrescenta `verify=False` "para funcionar". A conexão segue cifrada, talvez com o atacante. Corrija o certificado, não a verificação.

---

## 21.4 VPN: um cabo imaginário

O escritório tem uma impressora e um servidor de arquivos que não devem ficar expostos à Internet. Ana quer usá-los de casa. Uma **VPN** (*Virtual Private Network*) cria um **túnel**: pacotes inteiros viajam cifrados dentro de outros.

```
[ IP externo | cifrado: [ IP interno | TCP | dados ] ]
```

O IP externo leva o pacote até o escritório. Lá, o servidor de VPN o abre, encontra dentro um pacote destinado à rede interna e o entrega. Para o servidor de arquivos, Ana está na sala. É o encapsulamento do capítulo 3, com criptografia. O túnel também pode ligar permanentemente duas redes, como matriz e filial.

O **IPsec** é o conjunto de padrões mais tradicional. O protocolo **IKE** negocia as chaves, e o **ESP** cifra e autentica os pacotes. (Existe o AH, que só autentica e é raro.) No **modo túnel**, protege o pacote inteiro, como na figura; no **modo transporte**, só a carga, entre dois hosts. Cada sentido tem seu acordo de chaves e algoritmos, a **SA** (*Security Association*). O **WireGuard** é mais novo e muito menor: algoritmos fixos e um par de chaves por aparelho. O **OpenVPN** se apoia no TLS e funciona quase em toda parte.

Dois efeitos colaterais: o cabeçalho extra diminui o MTU útil (capítulo 7), e, se todo o tráfego passa pelo túnel, a navegação de Ana dá a volta pelo escritório. O principal risco, porém, é outro: **quem entra na VPN está dentro da rede**. Uma senha de VPN roubada vale mais que a de um site. O capítulo 23 trata disso.

### A VPN dos anúncios

Serviços comerciais usam a mesma tecnologia com outro propósito: o túnel termina no servidor da empresa contratada, e dali o tráfego segue para a Internet.

| Faz | Não faz |
|---|---|
| Esconde o tráfego do Wi-Fi e do provedor | Tornar você anônimo: cookies e login continuam |
| Mostra outro IP aos sites | Bloquear phishing |
| | Eliminar a confiança: ela passa ao dono da VPN |

---

## 21.5 SSH: a chave do servidor

Bob administra a loja por **SSH** (*Secure Shell*), um terminal remoto cifrado, na porta 22. Na primeira conexão aparece uma pergunta que quase todos respondem sem ler:

```
The authenticity of host 'loja.exemplo' can't be established.
ED25519 key fingerprint is SHA256:...
```

O SSH não usa autoridades certificadoras por padrão. Ele mostra a **impressão digital** da chave do servidor e pede que **você** a confirme. A partir daí a memoriza e avisa se mudar. O modelo se chama *confiança no primeiro uso*, e seu ponto fraco é justamente esse primeiro uso. Confira a impressão por outro canal, como o painel do provedor. Se ela mudar sem explicação, pare.

Para entrar, prefira **chaves** a senhas. O servidor guarda só a chave pública, e o computador de Bob prova que tem a privada, assinando um desafio. Não há senha para adivinhar, e as tentativas noturnas do capítulo 18 perdem o sentido.

```bash
ssh-keygen -t ed25519          # cria o par; proteja-o com uma frase secreta
ssh-copy-id bob@servidor       # instala a pública no servidor
```

Depois de testar o acesso com a chave em **outra** janela, desative o login por senha e o login direto do `root`.

---

## 21.6 Wi-Fi seguro: aprender com os erros

O rádio atravessa paredes, então o Wi-Fi precisa de cifra própria. Sua história é uma aula sobre o tema do capítulo 19, de que o **uso** falha mais que o algoritmo.

O **WEP**, de 1999, usava a cifra RC4 com um número de apenas 24 bits para variar a chave a cada quadro. São 16,7 milhões de valores. Em uma rede ativa, eles se repetem em horas, e a repetição é o erro fatal do XOR. Outros defeitos reduziram o ataque a minutos. O **WPA** foi um remendo para o equipamento antigo. O **WPA2** trocou a cifra por AES e continua aceitável, com uma ressalva importante.

No WPA2 doméstico, a chave deriva da senha da rede. Para se conectar, aparelho e AP trocam números aleatórios em um **handshake de quatro vias** e calculam chaves de sessão, sem transmitir a senha. Mas quem **grava** essa troca leva para casa tudo o que precisa para conferir palpites: tenta uma senha, refaz a conta, compara. Pode testar milhões por segundo, sem que a rede perceba. Uma senha como `ceramica123` cai em instantes; uma frase longa e aleatória, não.

O **WPA3** corrige isso na raiz, com um acordo de chaves chamado **SAE**, em que a gravação não permite conferir palpites. Cada tentativa exige interagir com a rede, que pode limitá-las. E oferece sigilo futuro.

| Padrão | Situação |
|---|---|
| Aberto | Sem cifra no rádio (salvo a variante OWE) |
| WEP e WPA | Quebrado e obsoleto; não use |
| WPA2 (AES) | Aceitável com senha longa |
| **WPA3** | Recomendado |

### Pessoal ou empresarial

No modo **pessoal**, todos usam a mesma senha. No escritório, isso significa trocá-la em todos os aparelhos sempre que alguém sai. No modo ***Enterprise***, baseado no padrão **802.1X**, cada pessoa tem a própria credencial, conferida por um servidor central (**RADIUS**). Revogar uma não afeta as outras. O aparelho deve verificar o **certificado** da rede antes de enviar a credencial; sem isso, um gêmeo malvado a recolhe. O 802.1X também funciona em portas de switch, e barra quem apenas pluga um cabo.

### O roteador da casa

- [ ] WPA3, ou modo misto WPA2/WPA3
- [ ] Senha do Wi-Fi com 16 caracteres ou mais
- [ ] Senha de **administração** trocada (é outra senha)
- [ ] Programa interno (*firmware*) atualizado
- [ ] **WPS** desligado: o PIN dele pode ser adivinhado em partes
- [ ] Administração pela Internet desligada
- [ ] Rede de visitantes para câmeras, TVs e convidados

Esconder o SSID e filtrar MACs quase não ajudam. Os dois podem ser observados no ar por quem quiser copiá-los.

---

## 21.7 E-mail: cifrado em cada trecho

Servidores de e-mail costumam usar TLS entre si. Mas uma mensagem passa por vários, e **cada um a lê por inteiro** antes de repassar. São vários túneis curtos, não um longo.

Para proteger de uma ponta à outra, existem o **PGP** e o **S/MIME**, que aplicam o modelo híbrido: uma chave simétrica cifra a mensagem, e a chave pública do destinatário cifra essa chave. Funcionam, e quase ninguém usa, porque obter e verificar a chave de cada contato dá trabalho. É a aceitação psicológica do capítulo 18: a melhor criptografia é a que as pessoas não precisam perceber. Aplicativos como o Signal levaram a ideia a milhões justamente por escondê-la.

---

## Resumo

- Proteção em camadas altas vai mais longe; em camadas baixas, cobre mais coisas.
- O TLS une Diffie–Hellman, certificado, assinatura da conversa e criptografia autenticada.
- HTTPS completo inclui HSTS e renovação automática.
- Uma VPN protege até o fim do túnel e transfere a confiança a quem o opera.
- No WPA2, a senha longa importa porque os testes são offline; o WPA3 corrige isso.

## Exercícios

1. No projeto do TLS, retire a assinatura da conversa e mantenha o certificado. Descreva o ataque que passa a funcionar.
2. Ana usa HTTPS em um Wi-Fi aberto, sem VPN. O que um curioso vê e o que não vê?
3. Um funcionário acessa a loja por uma VPN comercial, e a loja só tem HTTP. Entre quais pontos o tráfego está desprotegido?
4. O WEP tinha 2²⁴ valores para variar a chave. Uma rede envia 1.000 quadros por segundo. Em quanto tempo, no máximo, um valor precisa se repetir? Por que na prática ocorre antes?

<details><summary>Respostas</summary>

1. Um intermediário envia seu próprio valor de Diffie–Hellman junto com uma cópia do certificado da loja. O cliente vê um certificado válido e combina a chave com o atacante.
2. Vê IPs, horários, volumes e provavelmente o nome do site. Não vê páginas, senhas nem cookies.
3. Do servidor da VPN até a loja. O operador da VPN e qualquer ponto depois dele podem ler e alterar.
4. 16.777.216 ÷ 1.000 ≈ 16.777 s, cerca de 4,7 horas. Se os valores forem sorteados, o paradoxo do aniversário provoca repetições após alguns milhares de quadros, isto é, em segundos.
</details>

## A seguir

As conversas legítimas estão protegidas. Falta decidir **quais conversas podem existir**. Por que o Wi-Fi de visitas conseguiria sequer enviar um pacote ao banco de dados?

**Fontes:** Kurose & Ross, §8.5–8.8; Tanenbaum, §8.10–8.12; Forshaw, cap. 7; McDonald, cap. 13. TLS 1.3 (RFC 8446), WPA3, WireGuard e HSTS (RFC 6797) foram complementados. O calendário de validade dos certificados é o do CA/Browser Forum (votação SC-081v3).

---

**Navegação:** ← [20. Ataques à rede](20-ataques-a-rede.md) · [Índice](00-indice.md) · [22. Firewalls, detecção e arquitetura de defesa](22-firewalls-e-deteccao.md) →
