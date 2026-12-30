# 32. Operação segura de aplicações

**O que você vai aprender:** a manter protegida uma aplicação no ar, a organizá-la para que uma falha não entregue tudo e a perceber quando algo saiu do lugar.
**Antes de começar:** segmentação ([capítulo 22](22-firewalls-e-deteccao.md)), privilégios por camada ([capítulo 23](23-identidade-e-endpoints.md)) e publicação ([capítulo 31](31-engenharia-de-seguranca.md)).

---

## 32.1 A pasta que ninguém fechou

Um cliente avisa: em `loja.exemplo/backup/` aparece uma lista de arquivos, entre eles `banco-2026-11.sql`. O servidor Web tem um recurso que, na falta de uma página inicial, mostra o conteúdo da pasta. Vinha ligado de fábrica. O código da loja, revisado com cuidado, não tem nada a ver com isso.

Uma aplicação é tão segura quanto a **configuração** ao redor dela, e robôs passam o dia procurando as que ficaram no padrão. O que verificar:

- [ ] Senhas de fábrica trocadas
- [ ] Listagem de diretórios desligada
- [ ] Modo de depuração desligado em produção
- [ ] Páginas de exemplo e funções sem uso removidas
- [ ] Painéis administrativos fora da Internet, ou atrás de VPN e MFA
- [ ] Bancos e caches sem acesso público
- [ ] `.git`, `.env` e cópias de segurança fora da pasta pública
- [ ] Ambientes de teste protegidos e **sem dados reais**
- [ ] Armazenamento em nuvem privado por padrão

O modo de depuração merece destaque. Em alguns frameworks, um erro abre no navegador um console que **executa código**. É ótimo na máquina de Bob; em produção, é um acesso remoto oferecido a todos.

Fazer a lista uma vez não basta. Em uma emergência, às 3h, alguém libera uma porta "só por hoje". A configuração se afasta aos poucos do que se pensa que ela é, fenômeno chamado de **desvio** (*drift*). A saída é descrevê-la em **arquivos versionados**, aplicá-la por automação e comparar periodicamente o que **está** no ar com o que **deveria** estar.

---

## 32.2 O que o servidor conta aos outros

Um erro da loja mostrava esta página: o caminho completo dos arquivos, a versão do framework, a consulta SQL que falhou. Para Bob, era útil. Para um atacante, era um mapa.

| Fonte | Revela | Correção |
|---|---|---|
| `Server`, `X-Powered-By` | Tecnologia e versão | Remover |
| Detalhes de erro | Código, caminhos, consultas | Mensagem genérica com um código de referência |
| Comentários no HTML, *source maps* | Lógica interna | Remover na publicação |
| Mensagens diferentes | Contas existentes | Unificar (capítulo 26) |

O código de referência concilia as duas necessidades:

```
Cliente vê:    "Algo deu errado. Código: 7F3A."
Registro tem:  7F3A → erro completo, usuário, horário
```

Esconder detalhes **atrasa** o atacante; não corrige nada. Mas os próprios erros têm outro valor: um erro inesperado muitas vezes é alguém **testando** a aplicação. Quem os lê com atenção ganha um detector de graça.

---

## 32.3 Camadas que desconfiam umas das outras

A loja é formada por peças em sequência:

```
Internet → CDN/WAF → proxy reverso → aplicação → banco
                                              ↘ cache, filas
```

Desenhada assim, ela **parece** protegida em profundidade. Pode não ser. Suponha que a aplicação se conecte ao banco com uma conta que pode tudo, que o banco aceite conexões de qualquer máquina e que todos os servidores usem a mesma senha de administração. Há cinco caixas no desenho, e uma única barreira. O que transforma camadas em defesa são três regras.

**Minimizar a confiança.** O banco não deve supor que a aplicação está sempre certa. Dê a ela contas diferentes para tarefas diferentes: leitura de produtos para visitantes, escrita só onde for preciso. Uma injeção na busca encontrará uma conta que só lê produtos.

**Separar.** O banco aceita conexões **só** da aplicação, na porta dele. Uma camada não lê os arquivos da outra. Se um sistema atende várias empresas, o identificador do cliente entra em **toda** consulta, pois o vizinho pode ser justamente quem ataca.

**Proteger também o que está atrás.** Atualize todas as máquinas, não só a exposta. E restrinja a **saída**: logo após invadir um servidor, é comum o atacante abrir uma conexão para fora. Se a loja só pode falar com o banco e o serviço de pagamento, ele fica preso, e a tentativa dispara um alarme.

### Duas proteções mal compreendidas

**"O banco está cifrado."** A cifra em disco protege contra quem leva o **disco**, ou a cópia de segurança. Quando Davi explora um IDOR, a aplicação pede os dados ao banco, que os decifra, e os entrega. Para o banco, foi um pedido legítimo. Pergunte sempre: cifrado **contra quem**?

**"Temos um WAF."** Ele compara pedidos com padrões de ataque e bloqueia os conhecidos. É valioso nas horas entre a descoberta de uma falha e a correção. Mas é genérico: não sabe que o pedido 1001 não é de Davi, e o texto de um ataque pode ser reescrito de muitas formas. Ele **compra tempo**. O erro é gastar esse tempo em outra coisa.

---

## 32.4 Observar a aplicação

O capítulo 17 apresentou logs e métricas, e o 24, seu uso em investigações. Na aplicação, três instrumentos se complementam. Os **registros** dizem o que aconteceu com cada pedido. As **métricas** dizem se o conjunto está normal. O **relato de erros** agrupa exceções iguais e conta: "este erro ocorreu 412 vezes desde a publicação das 15h", o que costuma apontar a causa sozinho.

Além da saúde, procure sinais de **abuso**, que um monitoramento comum ignora porque o site continua rápido:

- muitos 403 e 404 seguidos na mesma sessão: alguém percorre números de pedidos;
- falhas de validação em campos que o cliente não altera pela tela;
- exportações ou consultas muito acima do normal para aquela conta.

Envie esses eventos ao sistema central, onde podem ser cruzados com os da rede.

---

## 32.5 Continuar de pé

Uma loja divulga a peça da Ana, e o acesso cresce vinte vezes em dez minutos. Não é ataque; é sucesso. O servidor não sabe a diferença, e as defesas são as mesmas.

Primeiro, **limites** em tudo: taxa, tamanho, tempo, quantidade. Um sistema sem limites não atende mais gente; atende mal a todos até parar. Depois, **absorver**: a CDN entrega as imagens, o cache evita refazer a mesma consulta mil vezes, e uma **fila** recebe tarefas demoradas, como enviar e-mails, para execução posterior.

Por fim, **degradar com elegância**. O serviço que sugere "peças parecidas" caiu? A página do vaso deve abrir sem as sugestões. Decidir com antecedência o que é **essencial** (ver e comprar) e o que é acessório (sugerir, avaliar) define se um problema pequeno derruba a loja inteira. O capítulo 35 aprofunda a ideia.

---

## 32.6 Uma rotina possível

| Quando | O quê |
|---|---|
| **Sempre, automático** | Alertas, renovação de certificados, cópias de segurança |
| **A cada publicação** | Teste rápido por fora; comparar erros antes e depois |
| **Toda semana** | Novos avisos de vulnerabilidade |
| **Todo mês** | Atualizações; contas e acessos sem uso; desvio de configuração |
| **Todo semestre** | Restauração completa, exercício de incidente, troca de segredos |

As frequências são um ponto de partida para uma equipe pequena; ajuste-as ao seu risco. O critério é que caibam na semana real das pessoas. Uma rotina modesta e cumprida protege mais que uma perfeita e abandonada em março.

---

## Resumo

- Configurações de fábrica são um convite. Descreva a sua em arquivos e verifique se ela se mantém.
- Camadas só protegem se tiverem credenciais e regras próprias.
- Cifra em disco protege o disco, não o pedido que a aplicação aceita.
- O WAF compra tempo; a correção resolve.
- Limites e degradação planejada mantêm o essencial funcionando.

## Exercícios

1. O WAF bloqueou um ataque de injeção de SQL. A falha está corrigida? O que o bloqueio lhe informa de útil?
2. Aplicação e banco rodam na mesma máquina, com o mesmo usuário. Que barreiras deixam de existir?
3. Para cada situação, diga se a cifra do banco em disco ajuda: (a) uma cópia de segurança é furtada; (b) um IDOR; (c) o disco velho é vendido; (d) uma injeção de SQL.
4. Classifique como essencial ou acessório na loja: busca, pagamento, avaliações, login, "vistos recentemente". O que a página deve fazer quando cada acessório falha?

<details><summary>Respostas</summary>

1. Não. Outra variação pode passar. Mas ele mostra que alguém está tentando e em qual parâmetro: comece a correção por ali.
2. As permissões de arquivo entre os dois, a separação de rede e a chance de o banco recusar algo. Uma falha na aplicação alcança os arquivos do banco diretamente.
3. (a) Sim, se a cópia também estiver cifrada e a chave não estiver junto. (b) Não. (c) Sim. (d) Não.
4. Essenciais: pagamento e login; a busca, quase sempre. Acessórios: avaliações e "vistos recentemente", cujo espaço deve ser omitido ou trocado por um aviso discreto, com um tempo limite curto.
</details>

## A seguir

Mesmo com tudo isso, novas falhas aparecerão, no código de Bob ou no dos outros. Segunda-feira, um verificador automático entrega um relatório com quatrocentos itens "críticos". Por onde se começa?

**Fontes:** Stuttard & Pinto, cap. 15 (vazamento de informação), cap. 17 (arquitetura em camadas) e cap. 18 (configuração do servidor); McDonald, cap. 5 (observação após a publicação), cap. 12 (vazamento), cap. 14 (configuração) e cap. 17 (picos de tráfego). A rotina, o desvio de configuração e a degradação foram complementados.

---

**Navegação:** ← [31. Engenharia de segurança](31-engenharia-de-seguranca.md) · [Índice](00-indice.md) · [33. Gestão de vulnerabilidades e resposta a incidentes](33-gestao-de-vulnerabilidades.md) →
