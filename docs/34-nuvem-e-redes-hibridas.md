# 34. Nuvem e redes híbridas

**O que você vai aprender:** como os conceitos de rede reaparecem em infraestrutura alugada, o que continua sendo sua responsabilidade e por que, na nuvem, uma permissão vale mais que uma porta.
**Antes de começar:** sub-redes e rotas ([capítulo 6](06-ip-e-enderecamento.md)), NAT e MTU ([capítulo 7](07-dhcp-arp-nat-e-icmp.md)), firewall com estado e DMZ ([capítulo 22](22-firewalls-e-deteccao.md)), VPN ([capítulo 21](21-tls-vpn-e-wifi-seguro.md)) e SSRF ([capítulo 28](28-injecao.md)).

---

## 34.1 O computador de outra pessoa

Bob cria um servidor em trinta segundos, com um clique. Ana pergunta onde ele está. A resposta honesta é: em um galpão, em um rack, com cabos. **Nuvem** é o centro de dados de outra empresa, controlado por uma API. Vale espiar por dentro, porque as limitações físicas não desapareceram.

```
Internet → roteador de borda → balanceador → camadas de switches → racks de servidores
```

Cada rack tem um switch no topo, ligado a **vários** switches acima dele. Entre dois servidores quaisquer há muitos caminhos, o que dá capacidade e tolerância a falhas. Boa parte do tráfego nem sai do prédio: é conversa **entre servidores**.

O servidor de Bob, porém, não é uma dessas máquinas. É uma **máquina virtual**, um computador simulado por software, que divide o equipamento com as de outros clientes e pode ser movido para outro rack. A rede precisa acompanhá-lo. Não dá para trocar cabos a cada mudança, e por isso ela também é definida por software, com um controlador que programa os equipamentos. É a SDN do capítulo 8, agora em uso.

O **balanceador de carga** recebe as conexões em um endereço público e as distribui entre servidores internos, trocando endereços de um modo parecido com o NAT. Se um servidor para de responder, deixa de receber pedidos.

### Regiões e zonas

Uma **zona de disponibilidade** é um ou mais prédios com energia e rede próprias. Uma **região** reúne zonas próximas, normalmente separadas por poucos quilômetros a algumas dezenas. A distância é um compromisso: longe o bastante para que um incêndio não atinja duas, perto o bastante para que a propagação (capítulo 2) permita manter cópias dos dados sincronizadas. Se Bob puser dois servidores na **mesma** zona, uma única falta de energia derruba ambos.

---

## 34.2 Quem cuida do quê

"A segurança já vem pronta" é meia verdade. O provedor protege muito bem uma parte. Qual parte depende do que se contrata:

| | IaaS: você aluga máquinas | PaaS: você envia só o código | SaaS: você usa um programa pronto |
|---|---|---|---|
| Prédio e hardware | Provedor | Provedor | Provedor |
| Sistema operacional | **Você** | Provedor | Provedor |
| Aplicação | **Você** | **Você** | Provedor |
| Contas, permissões e dados | **Você** | **Você** | **Você** |

É a **responsabilidade compartilhada**. Olhe a última linha: ela nunca muda. Nenhum provedor sabe se a lista de clientes deveria mesmo estar em um repositório público. Quando uma notícia diz que "dados vazaram da nuvem", quase sempre o que falhou foi essa linha.

O que se ganha em comodidade paga-se em controle e visibilidade. Antes de contratar, pergunte que registros o provedor oferece e como você **sairia** dele.

---

## 34.3 Uma rede desenhada em um arquivo

Uma **VPC** (*Virtual Private Cloud*) é uma rede privada só sua, definida por software. O vocabulário é novo apenas na aparência:

| Você conhece como | Na nuvem |
|---|---|
| Rede local | VPC |
| Sub-rede ou VLAN | Sub-rede |
| Tabela de rotas | Tabela de rotas |
| Roteador de saída | *Internet gateway* |
| NAT | *NAT gateway* |
| Firewall com estado | Grupo de segurança |
| Filtro sem estado | ACL de rede, em alguns provedores |

Bob desenha a loja aplicando o capítulo 22:

```
VPC 10.20.0.0/16
 ├─ pública  10.20.1.0/24   balanceador           rota padrão → internet gateway
 ├─ privada  10.20.10.0/24  aplicação             rota padrão → NAT gateway
 └─ dados    10.20.20.0/24  banco                 sem rota para a Internet
     (tudo repetido em uma segunda zona)
```

Os nomes são só rótulos. O que torna uma sub-rede pública é a **rota** para o *internet gateway*. Siga as três. A aplicação consegue sair para baixar atualizações, pelo NAT, mas ninguém de fora inicia uma conversa com ela, pela mesma razão que protege o notebook da Ana. O banco não alcança a Internet nem é alcançado, porque **não há caminho**.

A segunda barreira são os **grupos de segurança**, firewalls com estado ao redor de cada servidor:

| Grupo | Aceita |
|---|---|
| `balanceador` | TCP 443 da Internet |
| `aplicacao` | TCP 8080 vindo do grupo `balanceador` |
| `banco` | TCP 5432 vindo do grupo `aplicacao` |

Note que as regras citam **grupos**, não IPs. Na nuvem, servidores nascem e morrem o tempo todo, e uma regra por IP ficaria obsoleta em uma hora. "Quem for da aplicação fala com o banco" continua verdadeira.

---

## 34.4 A chave mestra

Todo esse desenho pode ser desfeito por uma chamada de API: abrir uma porta, copiar um disco, apagar a VPC. Em um centro de dados próprio, isso exigiria entrar no prédio. Na nuvem, exige uma **credencial**. Quem controla as permissões controla tudo, e por isso a gestão de identidade e acesso (**IAM**, *Identity and Access Management*) é o controle mais importante do ambiente. Vale tudo do capítulo 23, com alguns nomes novos:

- A **conta raiz**, criada no cadastro, pode tudo. Proteja-a com MFA forte e guarde-a para emergências.
- **Pessoas** entram por SSO e assumem papéis temporários. Ninguém tem chave permanente no notebook.
- **Programas** usam a identidade do servidor em que rodam, com credenciais que se renovam sozinhas. Não há senha para vazar.
- **Teste e produção** ficam em contas separadas.

Uma permissão se escreve assim:

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::loja-imagens/*"
}
```

Leia em voz alta: permitir **somente** ler objetos, **somente** do repositório de imagens. (O formato é da AWS; os demais provedores têm equivalentes.) A loja lê fotos; não lista, não apaga, não vê outros repositórios. Desconfie sempre que aparecer `"*"` sozinho em `Action` ou `Resource`: quer dizer "tudo", e costuma ter nascido da pressa de fazer algo funcionar.

### Como um campo de URL entrega a conta

De onde vêm as credenciais que "se renovam sozinhas"? Cada máquina as busca em um endereço especial, `169.254.169.254`, o **serviço de metadados**, acessível só de dentro dela. Junte isso ao SSRF do capítulo 28:

1. A loja aceita uma URL de foto. O atacante informa `http://169.254.169.254/...`.
2. O servidor, obediente, busca o endereço e devolve o conteúdo: as credenciais da máquina.
3. O atacante as usa **do computador dele**, pela API do provedor. Nenhum firewall da VPC participa.
4. Se a política da máquina for `"*"`, a conta inteira é dele.

Cada passo tem uma defesa: corrigir o SSRF (1), exigir a versão do serviço que pede antes um token de sessão, chamada IMDSv2 na AWS, que um SSRF simples não consegue obter (2), alertar sobre credenciais usadas fora da VPC (3) e dar pouco privilégio à máquina (4). A quarta transforma um desastre em um aborrecimento.

---

## 34.5 Como as coisas ficam expostas

Quase nunca é um ataque engenhoso. É uma conveniência esquecida:

| Exposição | Como acontece | Prevenção |
|---|---|---|
| Armazenamento público | "Só para testar o link" | Bloqueio geral de acesso público |
| Banco na Internet | Porta liberada para `0.0.0.0/0`, isto é, todos | Sub-rede sem rota; regra por grupo |
| SSH aberto | Facilidade no início do projeto | VPN, bastion ou acesso pelo provedor |
| Chave no repositório | Copiada para o código | Credenciais temporárias, verificador |
| Imagem ou disco compartilhado | Marcado como público | Inventário |
| Subdomínio abandonado | O recurso foi apagado, e o DNS não | Remover os dois juntos |

Há também um efeito curioso da clonagem. Copiar uma máquina pronta copia tudo, inclusive chaves de SSH e, em certos casos, o estado do gerador de números aleatórios. Dois servidores "diferentes" passam a compartilhar segredos. Gere-os de novo na primeira inicialização.

---

## 34.6 Infraestrutura como código

Bob montou a rede clicando no painel. Seis meses depois, ninguém sabe por que a porta 8081 está aberta. Com **infraestrutura como código** (IaC), redes, regras e servidores são descritos em arquivos, em ferramentas como o Terraform. Tudo o que o capítulo 31 ensinou sobre código passa a valer para a rede: histórico, quatro olhos, retorno à versão anterior e verificação automática **antes** de publicar, como "nenhum banco com `0.0.0.0/0`". Depois de um desastre, recria-se o ambiente em outra região executando os mesmos arquivos. Os **contêineres** fazem algo parecido com o servidor: a imagem lista sistema, bibliotecas e aplicação.

O outro lado: um erro se replica em todo lugar em segundos, e o arquivo em que a ferramenta guarda o **estado** pode conter segredos. Trate-o como tal.

---

## 34.7 Ver o que acontece

Sem acesso ao prédio nem aos cabos, os registros são os seus olhos:

| Registro | Responde |
|---|---|
| **Auditoria da API** | Quem criou, abriu ou apagou o quê |
| **Fluxos de rede** | Quem falou com quem, e se foi aceito |
| **Balanceador e aplicação** | Que pedidos chegaram |
| **Acesso ao armazenamento** | Quem leu cada objeto (muitas vezes desligado por padrão) |
| **Custos** | Um salto inexplicado pode ser mineração de moedas ou vazamento de dados |

O primeiro é o mais valioso, porque tudo na nuvem é uma chamada de API. Alguns alertas têm quase nenhuma explicação inocente: uso da conta raiz, registro de auditoria **desligado**, nova chave permanente, recurso tornado público, atividade em uma região que a loja não usa. Guarde os registros em uma **conta separada**, para que quem tomar a principal não os apague.

---

## 34.8 Metade aqui, metade lá

O sistema contábil fica no escritório, por enquanto. A loja, na nuvem, precisa consultá-lo. Uma rede **híbrida** liga os dois:

```
escritório 10.10.0.0/16 ══ VPN IPsec ou enlace dedicado ══ VPC 10.20.0.0/16
```

A VPN é rápida de montar e usa a Internet, com latência variável. O enlace dedicado é estável, leva semanas para instalar e, surpresa para muitos, **não é necessariamente cifrado**: privado não quer dizer secreto. Confirme.

Os cuidados são velhos conhecidos reunidos:

- **Endereços sem sobreposição.** Se os dois lados usassem `192.168.0.0/24`, cada máquina acharia que o destino é local (capítulo 6) e faria um ARP sem resposta. Renumerar depois é penoso; planeje antes.
- **Rota de volta** nos dois lados. Sem ela, o pacote vai, e a resposta se perde.
- **MTU.** O túnel ocupa parte do pacote. O `ping` passa, e dados grandes travam (capítulo 7).
- **DNS.** Cada lado precisa resolver os nomes internos do outro.
- **Dois túneis**, em equipamentos diferentes.
- **Desconfiança mútua.** A ligação transforma a invasão de um lado em ameaça ao outro. Libere só os fluxos necessários.

### A loja não alcança o contábil

Bob aplica o método do capítulo 17, seguindo o pacote:

1. O nome resolve para o IP **interno**?
2. A sub-rede tem rota para `10.10.0.0/16`?
3. O grupo de segurança permite a **saída**?
4. O túnel está ativo?
5. O firewall do escritório permite a **entrada**, e há rota de volta?
6. O serviço escuta no endereço certo?

O `nc` dá "tempo esgotado", não "recusada". Isso aponta para o caminho, não para o serviço. O registro de fluxos mostra os pacotes saindo aceitos; o firewall do escritório os recebe e permite. Falta a rota de volta: o servidor contábil responde pelo gateway de Internet, que não conhece `10.20.0.0/16`. Uma linha resolve. Mudaram os nomes; o raciocínio é o mesmo.

---

## Resumo

- Nuvem é um centro de dados com API. Os fundamentos de rede continuam valendo.
- Contas, permissões e dados são sempre responsabilidade sua.
- A rota define o que é público; os grupos definem quem fala com quem.
- Uma credencial substitui a chave do prédio: dê a cada identidade o mínimo.
- Em redes híbridas, planeje os endereços e verifique a volta.

## Exercícios

1. Uma sub-rede se chama "privada", mas tem rota padrão para o *internet gateway*. Ela é privada? O que mais seria preciso para que uma máquina nela fosse acessada de fora?
2. O provedor tem todas as certificações de segurança. Dê dois exemplos de vazamento que ele não impediria.
3. Escritório e nuvem usam `10.0.0.0/16`. Descreva o que acontece quando `10.0.5.9`, na nuvem, tenta falar com `10.0.7.7`, no escritório.
4. Na cadeia do SSRF de 34.4, você só pode aplicar **uma** defesa hoje. Qual escolhe e por quê?

<details><summary>Respostas</summary>

1. Não. Com um IP público e uma regra permissiva no grupo de segurança, ela fica acessível.
2. Um repositório marcado como público por engano; uma chave de acesso publicada no código. Também um IDOR na aplicação.
3. A origem conclui que o destino está na própria rede virtual e o procura ali. O pacote nunca chega ao túnel. É preciso renumerar ou usar NAT entre os lados.
4. Há mais de uma boa resposta. Reduzir o privilégio limita o dano de **qualquer** vazamento da credencial, inclusive por falhas ainda desconhecidas. Exigir o token de sessão costuma ser a mais rápida. Corrigir o SSRF elimina a causa e não pode ser adiado por muito tempo.
</details>

## A seguir

Bob tem agora uma lista de melhorias que custaria três anos de faturamento. Ana faz a pergunta que faltava no livro inteiro: "o que é suficiente?".

**Fontes:** Kurose & Ross, §6.6 (redes de centros de dados, balanceamento, virtualização e zonas); Tanenbaum, §1.2.3 (nuvem) e §5.6 (SDN); Stuttard & Pinto, cap. 17 (nuvem, perda de controle, clones e ambientes compartilhados); McDonald, cap. 5 (IaaS, PaaS, contêineres e automação). VPC, políticas de acesso, metadados e redes híbridas foram complementados a partir de conhecimento geral dos provedores; confira os detalhes na documentação do seu.

---

**Navegação:** ← [33. Gestão de vulnerabilidades e resposta a incidentes](33-gestao-de-vulnerabilidades.md) · [Índice](00-indice.md) · [35. Arquitetura e risco](35-arquitetura-e-risco.md) →
