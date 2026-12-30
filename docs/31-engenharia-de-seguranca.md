# 31. Engenharia de segurança

**O que você vai aprender:** a montar um processo em que as falhas apareçam cedo, e a cuidar do que você usa mas não escreveu: bibliotecas, segredos e APIs.
**Antes de começar:** as falhas dos [capítulos 27](27-autorizacao-e-logica.md) a [30](30-vulnerabilidades-de-software.md) e a modelagem de ameaças do [capítulo 18](18-fundamentos-de-seguranca.md).

---

## 31.1 Sexta-feira, 18h

A promoção começa no sábado. Bob, que **conhece** injeção de SQL e sabe evitá-la, escreve às pressas um filtro de busca colando texto na consulta. "Segunda eu arrumo." Copia os arquivos para o servidor à mão, esquece um, e o site cai. Volta à versão anterior, mas não à configuração anterior.

Nenhum desses erros veio de ignorância. Vieram de **pressa, cansaço e passos manuais**. Mais conhecimento não resolveria; um processo que impeça o erro de chegar aos clientes, sim.

| Fase | Pergunta | Prática |
|---|---|---|
| **Projeto** | O que pode dar errado? | Modelagem de ameaças |
| **Código** | Mais alguém leu? | Controle de versão, revisão |
| **Teste** | Como sabemos que funciona, e que **nega**? | Testes automáticos, matriz de autorização, *fuzzing* |
| **Publicação** | Conseguimos repetir e desfazer? | Automação |
| **Operação** | O que está acontecendo agora? | Registros, métricas (capítulo 32) |

A ordem importa pelo custo. A ausência de um limite, percebida no desenho, custa uma frase. Percebida no código, uma hora. Depois da publicação, um incidente.

Boa parte pode ser verificada por máquinas a cada mudança, em uma **esteira**:

```
commit → testes → análise estática → dependências → segredos → revisão → publicação
```

Uma decisão define se ela será respeitada: **o que bloqueia**. Se cada aviso duvidoso impede a publicação, a equipe aprende a contornar a esteira. Bloqueie só o que é grave e confiável. O resto vira tarefa.

---

## 31.2 Um segundo par de olhos

A busca com SQL colado teria sido vista por qualquer pessoa que lesse o código com calma. É o princípio dos **quatro olhos**: ninguém publica sozinho. Não porque o autor seja incompetente, mas porque ele lê o que **quis** escrever, e o revisor lê o que está lá. Aprovar sem ler é pior do que não revisar, pois cria uma confiança falsa.

Como procurar falhas em mil linhas? Há três estratégias, e elas se completam:

1. **Seguir o dado.** Comece onde ele entra e acompanhe até onde é usado. Em cada passagem, pergunte quem o interpreta.
2. **Buscar assinaturas.** Certos trechos costumam indicar problema:

```bash
grep -rnE 'innerHTML|dangerouslySetInnerHTML|\|safe' src/       # XSS
grep -rnE 'execute\(.*(\+|%|f")' --include='*.py' src/          # SQL montado com texto
grep -rnE 'shell=True|os\.system|verify=False' --include='*.py' src/
```

Cada resultado é uma **suspeita**, não uma falha. Confirme lendo o contexto.

3. **Ler linha a linha** o que é crítico: login, sessão, permissões, pagamento.

Ler o código (**caixa-branca**) e testar por fora (**caixa-preta**) enxergam coisas diferentes. O código revela uma senha embutida que nenhum teste externo acharia. O teste revela que uma proteção existente no código não está ativa no servidor. Achou de um lado, confirme do outro.

Um roteiro curto para o revisor:

- [ ] Quem pode chamar isto, e **onde** a permissão é conferida?
- [ ] De onde vem cada dado, e quem o interpreta?
- [ ] O que acontece em caso de **erro**?
- [ ] Há limite de tamanho, quantidade e tempo?
- [ ] O registro ajuda sem expor segredos?
- [ ] Existe teste para o caso **negado**?

---

## 31.3 Testar o que não deve acontecer

Quando uma falha for encontrada, escreva o teste **antes** da correção. Ele falha, provando que reproduz o problema; você corrige, e ele passa. Dali em diante, a falha não volta sem ser notada. Regras de segurança também são testáveis: "Davi recebe 404 no pedido da Carla".

Uma ferramenta que informa "100% de cobertura" diz que cada linha foi **executada**, não que cada situação foi testada. A linha do limite de transferência do capítulo 27 era executada em todos os testes. Só que nunca com um número negativo.

O **ambiente de teste** deve ser parecido com o real, ou os testes não valem; **isolado** dele, para não servir de ponte; e **sem dados reais**. Copiar o banco de produção para testar é cômodo, e espalha os dados dos clientes pelo lugar menos protegido da empresa.

---

## 31.4 Publicar sem suspense

O desastre da sexta tinha três causas, e uma boa publicação responde a cada uma:

- **Confiável.** Você sabe exatamente qual código, quais bibliotecas e qual configuração foram ao ar.
- **Reproduzível.** Um script executa os passos. Vinte e quatro passos manuais, um dia, serão vinte e três.
- **Reversível.** Voltar atrás é rápido e **completo**. Voltar o código e não a configuração cria uma combinação que ninguém testou.

Isso também é segurança. Quando sair a correção de uma falha grave em uma biblioteca, a diferença entre publicar em vinte minutos ou em três dias será a diferença entre um susto e um incidente.

A contrapartida: a esteira tem acesso à produção. Quem a controla publica o que quiser. Trate-a como uma conta de **administrador**, com MFA, poucos privilégios e registro.

---

## 31.5 O código que você não escreveu

Bob escreveu dez mil linhas. As bibliotecas que ele usa, e as que elas usam, somam milhões. Para os clientes, não há diferença: se uma falhar, foi a loja que falhou.

Em dezembro de 2021, descobriu-se que a biblioteca de registros **Log4j**, usada em incontáveis sistemas Java, interpretava certos textos **ao gravá-los no log**, e isso permitia executar código remoto. Bastava enviar um nome de usuário malicioso a um sistema que registrasse tentativas de login. O **Log4Shell** era uma injeção em um lugar em que ninguém pensava. Para a maioria das empresas, o mais difícil não foi corrigir. Foi responder: **nós usamos isso? Onde?**

Há também os casos em que a biblioteca é a própria ameaça: um pacote com nome quase igual ao verdadeiro (*typosquatting*) ou a conta de um mantenedor invadida. As práticas atacam cada problema:

- **Saber o que usa.** Uma lista de tudo, inclusive das dependências indiretas: a **SBOM** (*Software Bill of Materials*).
- **Travar versões** em um arquivo de *lock*, para que a versão publicada seja a testada, e não a lançada há cinco minutos.
- **Receber alertas**: `npm audit`, `pip-audit`, Dependabot.
- **Conseguir atualizar rápido.** A correção publicada também avisa os atacantes de onde está a falha.
- **Usar menos.** Cada dependência é um desconhecido com acesso à sua aplicação.

Para scripts carregados de outro domínio, a **SRI** (*Subresource Integrity*) confere o hash do arquivo; se ele mudar, o navegador não o executa:

```bash
openssl dgst -sha384 -binary lib.js | openssl base64 -A
```

```html
<script src="https://cdn.exemplo/lib.js"
        integrity="sha384-..." crossorigin="anonymous"></script>
```

Você receberá muitos alertas, e nem todos têm a mesma urgência. O capítulo 33 ensina a ordená-los.

---

## 31.6 Segredos

A senha do banco e a chave do serviço de pagamento precisam estar em algum lugar. O pior é o **código**: todos os que o leem as têm, e o histórico do Git **guarda** o que foi apagado. Separe configuração de código. Um **gerenciador de segredos** é o ideal; variáveis de ambiente com acesso restrito são o mínimo, com o cuidado de que relatórios de erro às vezes as incluem.

Use um segredo para cada aplicação e cada ambiente, de modo que um vazamento não abra tudo. Prefira credenciais **temporárias**, que expiram antes de serem úteis a alguém. E **ensaie a troca**. Um segredo que ninguém sabe trocar sem derrubar o site vira refém: no dia do vazamento, a equipe hesita.

**Vazou. O que fazer primeiro?** O impulso é apagar o commit. Mas robôs vigiam repositórios públicos e copiam chaves em minutos. A ordem certa:

1. **Revogue e troque** a chave.
2. Procure uso indevido nos registros.
3. Só então limpe o histórico.

---

## 31.7 APIs: a loja sem vitrine

O aplicativo de celular da loja é uma tela sobre uma API. O atacante dispensa a tela e fala direto com ela. Como as telas não impedem nada, os erros dos capítulos anteriores ficam mais expostos, e alguns ganham forma própria:

| Risco | Exemplo | Defesa |
|---|---|---|
| **Objeto alheio** (BOLA, o IDOR das APIs) | `GET /api/pedidos/1002` | Conferir o dono em cada objeto |
| **Função alheia** | Cliente chama `DELETE /api/produtos/7` | Conferir o papel em cada operação |
| **Dados demais** | A resposta traz o CPF, e a tela só não o mostra | Devolver só os campos necessários |
| **Atribuição em massa** | `"admin": true` no JSON | Lista de campos permitidos |
| **Consumo sem limite** | `?limite=1000000` | Teto de paginação, limite de taxa, tempo máximo |
| **Versões esquecidas** | `/api/v1`, sem as correções da v2 | Inventário e desativação |
| **Confiança em parceiros** | Gravar sem validar o que um parceiro enviou | Tratar como entrada externa |

O caso dos dados demais merece atenção porque passa em qualquer teste visual: a tela está correta. Só quem olha a aba Rede do navegador vê o CPF.

Uma boa defesa é um **contrato explícito**, que diz o que é aceito e recusa todo o resto:

```python
PERMITIDOS = {"nome": str, "telefone": str}

def validar(dados):
    if not isinstance(dados, dict):
        raise ValueError("esperado um objeto")
    extras = dados.keys() - PERMITIDOS.keys()
    if extras:
        raise ValueError(f"campos não aceitos: {sorted(extras)}")
    for campo, valor in dados.items():
        if not isinstance(valor, PERMITIDOS[campo]) or len(valor) > 100:
            raise ValueError(f"valor inválido em {campo}")
    return dados

print(validar({"nome": "Carla"}))         # {'nome': 'Carla'}
try:
    validar({"nome": "Carla", "admin": True})
except ValueError as erro:
    print(erro)                           # campos não aceitos: ['admin']
```

### Webhooks: quando o parceiro chama você

O serviço de pagamento avisa a loja, chamando uma URL dela: "pedido 7 pago". Esse aviso se chama **webhook**. A URL é pública, e qualquer pessoa pode chamá-la com a mesma mensagem e receber um vaso de graça.

O serviço assina cada aviso com um **HMAC** (capítulo 19), usando um segredo combinado. A loja recalcula sobre o corpo **exatamente como chegou** e compara. Confere também o horário, para recusar uma cópia antiga reenviada. E precisa tolerar repetições legítimas: se a loja demorar a responder, o serviço reenvia, e o pedido 7 não pode ser despachado duas vezes. Guarde o identificador de cada aviso já processado.

---

## Resumo

- A maioria das falhas vem da pressa. Um processo compensa o que a atenção não alcança.
- Revisar é seguir o dado, buscar assinaturas e ler devagar o que é crítico.
- Teste o que deve ser **negado** e transforme cada falha em um teste.
- Publicação confiável, reproduzível e reversível permite corrigir rápido.
- Dependências e segredos exigem inventário e troca ensaiada.
- Em APIs, confira a permissão por **objeto** e por **função**.

## Exercícios

1. Uma chave foi enviada ao repositório por engano e o commit foi apagado dois minutos depois. Está resolvido? O que fazer, e em que ordem?
2. A revisão achou SQL montado com texto. O autor argumenta que "o valor é validado antes". O que você responde?
3. Um webhook chega com assinatura correta, mas é uma cópia de um aviso de ontem. Que verificações o detectam?
4. Sua esteira bloqueia a publicação por qualquer aviso da análise estática, e a equipe passou a marcar tudo como "ignorar". O que mudar?

<details><summary>Respostas</summary>

1. Não. Pode ter sido copiada. Revogar e trocar; verificar o uso nos registros; limpar o histórico.
2. A validação pode mudar sem que ninguém se lembre desta linha. Com a consulta parametrizada, a proteção não depende de outro trecho, e custa o mesmo.
3. O horário assinado, fora da janela aceita, e o identificador, já processado.
4. Bloquear só achados graves e confiáveis, transformar os demais em tarefas com dono e ajustar as regras que erram muito. É a taxa-base do capítulo 22 outra vez.
</details>

## A seguir

O código foi revisado, testado e publicado por um script. Na semana seguinte, alguém descobre que o servidor mostra a lista completa de arquivos da pasta de cópias de segurança. O código era impecável.

**Fontes:** McDonald, cap. 5 (ciclo de desenvolvimento, quatro olhos, testes, publicação) e cap. 14 (dependências, SRI, configuração); Stuttard & Pinto, cap. 19 (revisão de código) e caps. 3 e 10 (serviços Web). Log4Shell (CVE-2021-44228), SBOM, gestão moderna de segredos, webhooks e a tabela de APIs, baseada no OWASP API Security Top 10, foram complementados.

---

**Navegação:** ← [30. Vulnerabilidades de software](30-vulnerabilidades-de-software.md) · [Índice](00-indice.md) · [32. Operação segura de aplicações](32-operacao-segura-de-aplicacoes.md) →
