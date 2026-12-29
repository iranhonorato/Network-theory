# 21. TLS, VPN e Wi-Fi seguro

**Neste capítulo:** as ferramentas de criptografia montadas em protocolos reais.
**Pré-requisito:** [capítulo 19](19-criptografia.md). Você precisa de: AEAD, Diffie–Hellman, assinatura e certificado. O [capítulo 20](20-ataques-a-rede.md) mostrou os ataques que estes protocolos precisam barrar.

---

## 21.1 Em qual camada proteger?

| Camada | Protocolo | Protege |
|---|---|---|
| Aplicação | PGP, Signal | A mensagem, de ponta a ponta |
| Transporte | **TLS**, QUIC | Uma conexão entre programas |
| Rede | **IPsec**, WireGuard | Todo o tráfego entre máquinas ou redes |
| Enlace | **WPA2/WPA3** | Só o trecho de rádio |

- Quanto mais alta, mais longe vai a proteção.
- Quanto mais baixa, mais coisas ela cobre de uma vez.
- Elas se **somam**: um site HTTPS acessado por VPN em um Wi-Fi WPA3 usa três.

---

## 21.2 TLS: a base do HTTPS

Oferece **sigilo**, **integridade** e **autenticação do servidor**. "SSL" é o nome antigo.

### Handshake do TLS 1.3 (simplificado)

```
Cliente                                          Servidor
  | -- ClientHello: algoritmos, chave DH ------->  |
  | <- ServerHello: escolha, chave DH -----------  |
  |    [daqui em diante, cifrado]                  |
  | <- Certificado, assinatura, Finished --------  |
  | -- Finished, e já o pedido HTTP ------------>  |
```

| Passo | Ferramenta | Resposta a |
|---|---|---|
| Trocar chaves DH | Diffie–Hellman temporário | "Todos escutam" |
| Certificado | PKI | "De quem é esta chave?" |
| Assinatura do handshake | Chave privada do servidor | "Ele tem mesmo a chave?" |
| Finished | MAC de toda a conversa | "Alguém alterou a negociação?" |
| Dados | AEAD | Ler e alterar |

O handshake custa **1 RTT**. No TLS 1.2, eram 2.

### Versões

| Versão | Situação |
|---|---|
| SSL 2 e 3, TLS 1.0 e 1.1 | Obsoletas; desative |
| TLS 1.2 | Aceitável com boas opções |
| **TLS 1.3** | Recomendada |

Os livros-base detalham versões anteriores, com troca de chaves por RSA. Ela foi removida do TLS 1.3 por não oferecer sigilo futuro.

### O que o TLS não esconde

- IPs, portas, volume e horários.
- O nome do site no **SNI**, salvo com a extensão ECH.

### O que o TLS não faz

- Não protege contra falhas **da aplicação**. Um ataque de injeção viaja perfeitamente cifrado.
- Não protege os dados depois que chegam ao servidor.

---

## 21.3 HTTPS na prática

1. Obtenha um certificado. O **Let's Encrypt** é gratuito e automatizado (protocolo ACME).
2. **Redirecione** HTTP para HTTPS.
3. Envie **HSTS**: o navegador passa a exigir HTTPS.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

4. Marque os cookies como `Secure`.
5. **Automatize a renovação** e monitore a validade.

### Por que HSTS?

- **SSL stripping**: um intermediário mantém a vítima em HTTP e fala HTTPS com o servidor. O HSTS evita isso após a primeira visita, e a lista pré-carregada dos navegadores cobre até a primeira.

### Verificando

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null | openssl x509 -noout -subject -issuer -dates
```

> **Erro grave em código:** desativar a verificação de certificados (`verify=False`) "para funcionar". A conexão segue cifrada, mas talvez com o atacante.

---

## 21.4 VPN

Cria um **túnel** cifrado sobre uma rede não confiável.

```
[ IP externo | cifrado: [ IP interno | TCP | dados ] ]
```

### Usos

- **Rede a rede**: liga filial e matriz.
- **Acesso remoto**: funcionário em casa.

### Tecnologias

- **IPsec**:
  - **ESP**: cifra e autentica. **AH**: só autentica; raro.
  - **Modo túnel**: protege o pacote inteiro. **Modo transporte**: só a carga.
  - **IKE**: negocia chaves. **SA**: o acordo de segurança em cada sentido.
- **WireGuard**: moderno, pequeno e simples de configurar.
- **OpenVPN**: baseado em TLS, muito compatível.

### O que uma VPN comercial faz e não faz

| Faz | Não faz |
|---|---|
| Esconde o tráfego do Wi-Fi e do provedor | Tornar você anônimo |
| Mostra outro IP aos sites | Bloquear phishing ou vírus |
| | Eliminar a confiança: ela passa ao dono da VPN |

---

## 21.5 SSH

- Acesso remoto cifrado, porta 22.
- Na primeira conexão, mostra a **impressão digital** do servidor. Confira por outro canal. Se ela mudar sem motivo, investigue.
- Prefira **chaves** a senhas:

```bash
ssh-keygen -t ed25519
ssh-copy-id ana@servidor
```

Depois, desative o login por senha e o login direto do `root`.

---

## 21.6 Wi-Fi seguro

| Padrão | Situação | Motivo |
|---|---|---|
| Aberto | Inseguro | Sem cifra no rádio (salvo OWE) |
| **WEP** | Quebrado | Nonce curto e repetido, RC4 mal usado |
| **WPA** (TKIP) | Obsoleto | Remendo do WEP |
| **WPA2** (AES-CCMP) | Aceitável | Senha fraca pode ser testada **offline** |
| **WPA3** (SAE) | Recomendado | Resiste a testes offline; tem sigilo futuro |

O WEP é a lição do capítulo 19 em ação: o algoritmo nem sempre falha, mas o **uso** dele sim.

### Handshake de quatro vias (WPA2)

- Aparelho e AP já compartilham uma chave derivada da senha.
- Trocam dois números aleatórios e derivam chaves de sessão, **sem transmitir a senha**.
- Quem captura essa troca pode testar senhas em casa, sem limite. Uma senha longa torna isso inviável.

### Pessoal e Enterprise

- **Pessoal**: uma senha para todos.
- **Enterprise (802.1X)**: cada pessoa com sua credencial, verificada por um servidor RADIUS. Remover alguém não exige trocar a senha de todos.

### Checklist do roteador doméstico

- [ ] WPA3, ou WPA2/WPA3 misto
- [ ] Senha do Wi-Fi com 16 caracteres ou mais
- [ ] Senha de **administração** trocada
- [ ] Programa interno (*firmware*) atualizado
- [ ] **WPS** desligado
- [ ] Administração pela Internet desligada
- [ ] Rede de visitantes para câmeras, TVs e convidados

Esconder o SSID e filtrar MACs quase não ajudam: ambos podem ser observados no ar.

---

## 21.7 E-mail seguro

- **TLS entre servidores**: protege cada trecho, mas cada servidor lê a mensagem.
- **PGP** e **S/MIME**: ponta a ponta. A mensagem é cifrada com uma chave simétrica, e esta com a chave pública do destinatário (modelo híbrido).
- Pouco usados por serem difíceis: o princípio da aceitação psicológica na prática (capítulo 18).

---

## Resumo

- TLS une DH, certificado, assinatura e AEAD.
- HTTPS bem feito inclui redirecionamento, HSTS e renovação automática.
- VPN protege o caminho até a ponta do túnel, não o destino.
- WPA3 melhora o Wi-Fi, mas protege só o trecho de rádio.

## Exercícios

1. A Ana usa HTTPS em um Wi-Fi aberto. O que um curioso ainda consegue ver?
2. O certificado é válido, então o site é confiável?
3. Por que uma senha longa importa mais no WPA2 do que no WPA3?

<details><summary>Respostas</summary>

1. IPs, volumes, horários e provavelmente o nome do site. Não vê páginas, senhas nem cookies.
2. Não. Prova apenas o controle do domínio.
3. No WPA2, a captura do handshake permite testes offline ilimitados. No WPA3, cada tentativa exige interagir com a rede.
</details>

**Fontes:** Kurose & Ross, §8.5–8.8; Tanenbaum, §8.10–8.12; Forshaw, cap. 7; McDonald, cap. 13. TLS 1.3, WPA3 e WireGuard foram atualizados ou complementados.

---

**Navegação:** ← [20. Ataques à rede](20-ataques-a-rede.md) · [Índice](00-indice.md) · [22. Firewalls, detecção e arquitetura de defesa](22-firewalls-e-deteccao.md) →
