# 34. Nuvem e redes híbridas

**Neste capítulo:** os mesmos conceitos de rede e segurança, agora em infraestrutura alugada e programável.
**Pré-requisito:** [capítulo 33](33-gestao-de-vulnerabilidades.md). Reveja também sub-redes ([capítulo 6](06-ip-e-enderecamento.md)), NAT ([capítulo 7](07-dhcp-arp-nat-e-icmp.md)) e firewalls ([capítulo 22](22-firewalls-e-deteccao.md)).

---

## 34.1 O que há por baixo

A nuvem é o centro de dados de outra empresa, oferecido por uma API. Fisicamente:

```
Internet → roteador de borda → balanceador → switches (camadas) → racks de servidores
```

- Cada rack tem um switch no topo (**ToR**), ligado a **vários** switches acima. Há muitos caminhos entre dois servidores: mais capacidade e tolerância a falhas.
- Há dois tipos de tráfego: **externo** (cliente–servidor) e **interno** (servidor–servidor).
- **Virtualização**: máquinas virtuais se separam do hardware e podem mudar de rack. A rede precisa acompanhá-las, e por isso é controlada por **software**, como na SDN do capítulo 8.
- **Balanceador de carga**: recebe no IP público e distribui entre servidores internos, com uma troca de endereços parecida com o NAT. De quebra, os clientes não falam diretamente com os servidores.

### Regiões e zonas

- **Zona de disponibilidade**: um ou mais prédios com energia e rede próprias.
- **Região**: conjunto de zonas próximas, em geral de alguns a dezenas de quilômetros entre si. A distância curta permite manter cópias dos dados sincronizadas.
- Duas máquinas na **mesma** zona caem juntas se ela falhar.

---

## 34.2 Quem cuida do quê

| | IaaS (servidor virtual) | PaaS (plataforma) | SaaS (programa pronto) |
|---|---|---|---|
| Exemplo | Máquina virtual | Você envia só o código | E-mail na Web |
| Prédio e hardware | Provedor | Provedor | Provedor |
| Sistema operacional | **Você** | Provedor | Provedor |
| Aplicação | **Você** | **Você** | Provedor |
| Contas, permissões e dados | **Você** | **Você** | **Você** |

É o modelo de **responsabilidade compartilhada**. A última linha nunca muda.

- Em troca da comodidade, você perde parte do **controle** e da visibilidade. Avalie o provedor antes: certificações, registros oferecidos, como sair dele.

---

## 34.3 A rede virtual

Uma **VPC** (ou VNet) é uma rede privada sua, definida por software. O vocabulário é quase o que você já conhece:

| Em casa ou na empresa | Na nuvem |
|---|---|
| Rede local | VPC |
| Sub-rede, VLAN | Sub-rede |
| Tabela de rotas | Tabela de rotas |
| Roteador de saída | *Internet gateway* |
| NAT | *NAT gateway* |
| Firewall com estado | Grupo de segurança |
| Filtro sem estado | ACL de rede, em alguns provedores |

### A loja da Ana na nuvem

```
VPC 10.20.0.0/16
 ├─ pública  10.20.1.0/24   balanceador           rota padrão → internet gateway
 ├─ privada  10.20.10.0/24  aplicação             rota padrão → NAT gateway
 └─ dados    10.20.20.0/24  banco                 sem rota para a Internet
     (repetidas em uma segunda zona)
```

- "Pública" significa apenas que há rota para o *internet gateway*. É a **rota**, não o nome, que decide.
- A aplicação sai para buscar atualizações pelo NAT, mas ninguém de fora inicia conexão com ela.

### Regras por grupo

| Grupo | Entrada permitida |
|---|---|
| `balanceador` | TCP 443 da Internet |
| `aplicacao` | TCP 8080 vindo do grupo `balanceador` |
| `banco` | TCP 5432 vindo do grupo `aplicacao` |

- Citar o **grupo** em vez do IP é uma vantagem: servidores nascem e somem, e a regra continua valendo.
- É a DMZ do capítulo 22, com um filtro em volta de cada servidor.

---

## 34.4 Controle de acesso

Na nuvem, **quem pode chamar a API pode tudo**: criar servidores, abrir portas, copiar discos. O painel de administração é o coração do sistema.

- Conta raiz: MFA forte e uso só em emergência.
- Pessoas entram por **SSO** com papéis temporários, sem chaves permanentes.
- Programas usam a **identidade da máquina** ou do serviço, sem senha gravada.
- Contas ou projetos separados para teste e produção.

### Uma política de menor privilégio

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::loja-imagens/*"
}
```

Leia assim: permitir **somente** ler objetos **somente** desse repositório. Desconfie de `"*"` em `Action` ou `Resource`.

### O serviço de metadados

- Cada máquina virtual consulta em `169.254.169.254` suas informações, inclusive **credenciais temporárias**.
- Um **SSRF** (capítulo 28) pode induzir o servidor a buscá-las para o atacante.
- Defesas: exigir a versão com token de sessão (na AWS, IMDSv2), corrigir o SSRF e dar pouco privilégio à identidade da máquina.

---

## 34.5 Serviços expostos

| Exposição | Como acontece | Prevenção |
|---|---|---|
| Armazenamento público | Permissão "temporária" esquecida | Bloqueio geral de acesso público |
| Banco na Internet | Porta liberada para `0.0.0.0/0` | Sub-rede sem rota, regra por grupo |
| SSH ou RDP abertos | Facilidade no início do projeto | VPN, bastion ou acesso pelo provedor |
| Chave no repositório | Copiada para o código | Credenciais temporárias, verificador |
| Imagem ou disco compartilhado | Marcado como público | Inventário e auditoria |
| Subdomínio abandonado | DNS aponta para recurso apagado | Remover o registro junto |

- Máquinas **clonadas** podem compartilhar chaves de SSH e até o estado do gerador de números aleatórios. Gere-os de novo na primeira inicialização.
- Tokens de sincronização guardados em aparelhos valem como senha. Saiba revogá-los por aparelho.

---

## 34.6 Infraestrutura como código

- **IaC**: redes, regras e servidores descritos em arquivos (Terraform, CloudFormation), com revisão e histórico.
- **Contêineres** fazem o mesmo pelo servidor: a imagem lista sistema, bibliotecas e aplicação.
- Benefícios: quatro olhos também na rede, recriação rápida após um desastre e verificação automática **antes** de publicar ("nenhum banco com `0.0.0.0/0`").
- Riscos: um erro se replica em todo lugar, e o arquivo de estado pode conter segredos.

---

## 34.7 Observabilidade

| Registro | Responde |
|---|---|
| **Auditoria da API** | Quem criou, abriu ou apagou o quê |
| **Fluxos de rede** | Quem falou com quem; aceito ou recusado |
| **Balanceador e aplicação** | Quais pedidos chegaram |
| **Armazenamento** | Quem leu cada objeto (muitas vezes desligado por padrão) |
| **Custos** | Um salto pode ser mineração de moedas ou vazamento de dados |

Alertas que valem a pena:

- uso da conta raiz;
- registro de auditoria **desligado**;
- nova chave permanente;
- recurso tornado público;
- atividade em uma região que você não usa.

Guarde os registros em uma **conta separada**, para que o invasor não os apague.

---

## 34.8 Redes híbridas

Parte no escritório, parte na nuvem:

```
escritório 10.10.0.0/16 ══ VPN IPsec ou enlace dedicado ══ VPC 10.20.0.0/16
```

| | VPN pela Internet | Enlace dedicado |
|---|---|---|
| Implantação | Rápida | Semanas ou mais |
| Latência | Varia | Estável |
| Cifrado? | Sim | **Não necessariamente**; confirme |

### Cuidados

- **Endereços sem sobreposição.** Se os dois lados usam `192.168.0.0/24`, o roteamento falha. Planeje **antes**.
- **Rota de volta** nos dois lados. Sem ela, o pacote vai e a resposta se perde.
- **MTU**: o túnel ocupa parte do pacote. `ping` passa e dados grandes travam (capítulo 17).
- **DNS**: cada lado precisa resolver os nomes internos do outro.
- **Dois túneis**, em equipamentos diferentes.
- **Não confie na ligação.** Uma rede invadida alcança a outra. Libere só os fluxos necessários.

### Diagnóstico: a aplicação não alcança o banco no escritório

1. O nome resolve para o IP **interno**?
2. A sub-rede tem rota para `10.10.0.0/16`?
3. O grupo de segurança permite a **saída**?
4. O túnel está ativo?
5. O firewall do escritório permite a **entrada** e tem rota de volta?
6. O banco escuta na interface certa?

É o método do capítulo 17. Só mudaram os nomes.

---

## Resumo

- Nuvem é centro de dados com API: os fundamentos de rede continuam valendo.
- Contas, permissões e dados são sempre sua responsabilidade.
- A rota define o que é público; grupos definem quem fala com quem.
- Identidade é o controle mais crítico, e a auditoria da API, o registro mais valioso.
- Em redes híbridas, planeje endereços e desconfie dos dois lados.

## Exercícios

1. Uma sub-rede chama-se "privada", mas tem rota padrão para o *internet gateway*. Ela é privada?
2. O provedor é certificado em segurança. Seus dados estão seguros?
3. Escritório e nuvem usam `10.0.0.0/16`. O que acontece ao ligá-los?
4. Um servidor Web com permissão `"*"` sofre um SSRF. Qual é o pior caso, e quais duas mudanças o reduziriam?

<details><summary>Respostas</summary>

1. Não. A rota a torna pública; basta uma máquina ter IP público e regra permissiva.
2. Não necessariamente. O provedor cuida da infraestrutura; permissões e exposição são suas.
3. Os endereços se confundem: cada lado acha que o destino é local. É preciso renumerar ou usar NAT entre eles.
4. O atacante obtém a credencial da máquina e controla a conta inteira. Reduziriam o dano: política de menor privilégio e metadados com token de sessão. A causa se resolve corrigindo o SSRF.
</details>

**Fontes:** Kurose & Ross, §6.6 (redes de centros de dados, balanceamento, virtualização e zonas); Tanenbaum, §1.2.3 (provedores de conteúdo e nuvem) e §5.6 (SDN); Stuttard & Pinto, cap. 17 (nuvem, perda de controle, clones, tokens e ambientes compartilhados); McDonald, cap. 5 (IaaS, PaaS, contêineres e automação). VPC, políticas de acesso, metadados e redes híbridas foram complementados com a documentação pública dos provedores.

---

**Navegação:** ← [33. Gestão de vulnerabilidades e resposta a incidentes](33-gestao-de-vulnerabilidades.md) · [Índice](00-indice.md) · [35. Arquitetura e risco](35-arquitetura-e-risco.md) →
