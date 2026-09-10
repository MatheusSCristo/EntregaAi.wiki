# Backlog — EntregaAí · Sprint 0

**10 histórias de usuário** e **4 itens de infraestrutura** (`chore`). Todas priorizadas e estimadas
em Fibonacci (1, 2, 3, 5, 8), onde **1 ponto ≈ meio dia de trabalho efetivo**.

Cada bloco abaixo está pronto para virar uma issue no GitHub: o **título** vai no campo de título e o
resto no corpo. Os critérios de aceitação usam caixas de seleção — no GitHub eles renderizam como
lista de tarefas e servem de evidência de "pronto".

**Premissas de escopo que atravessam todo o backlog:**

- **Não há login**, autenticação, autorização nem perfil de usuário. O app abre direto na operação.
- **O porteiro é o único usuário.** O morador existe apenas como nome e telefone: não acessa nada,
  só recebe a mensagem no WhatsApp.
- **Condomínio, unidades e moradores vêm pré-cadastrados** por script de seed versionado.

---

## Resumo

| ID | Épico | Resumo | Prio | Pontos | Sprint |
|---|---|---|---|---|---|
| H01 | E1 | Registro da encomenda + lista de pendentes | P1 | 3 | 1 |
| S01 | — | Seed do condomínio piloto | P1 | 3 | 1 |
| S02 | — | CI com gate + agente de revisão de PR | P1 | 2 | 1 |
| S03 | — | Docker Compose + `.env.example` | P1 | 2 | 1 |
| H02 | E1 | Foto da etiqueta → campos preenchidos | P1 | 8 | 2 |
| S04 | — | Ambiente publicado para as reviews | P1 | 3 | 2 |
| H03 | E2 | Notificação de chegada no WhatsApp | P1 | 8 | 3 |
| H04 | E3 | Retirada validada por telefone | P1 | 5 | 3 |
| | | **MVP comprometido (P1)** | | **34** | **1–3** |
| H05 | E4 | Histórico auditável | P2 | 5 | 4 |
| H06 | E1 | Candidatos quando a leitura é ambígua | P2 | 3 | 4 |
| H07 | E1 | Busca em pendentes | P2 | 3 | 4 |
| H08 | E2 | Mensagem consolidada | P2 | 5 | 4 |
| H09 | E3 | Retirada em lote | P2 | 3 | 4 |
| | | **Escopo estendido (P2), nesta ordem** | | **19** | **4** |
| H10 | E2 | Aviso quando outra pessoa retira | P3 | 3 | — |
| | | **Total** | | **56** | |

**Épicos:** E1 Recebimento com IA · E2 Notificação · E3 Retirada validada · E4 Histórico.

**Prioridades:** **P1** é o MVP — sem isso não há produto. **P2** é escopo estendido: entra na ordem
declarada se a capacidade real superar a suposta. **P3** não é promessa.

---

# P1 — MVP

## H01 · Registro da encomenda e lista de pendentes

**Épico** E1 Recebimento · **Prioridade** P1 · **Pontos** 3 · **Sprint** 1

> **Como** porteiro, **quero** registrar a encomenda e vê-la na lista de pendentes **para que** eu
> saiba o que está guardado na portaria e onde.

**Critérios de aceitação**

- [ ] Ao abrir o app, caio direto na operação — **não há tela de login**
- [ ] Consigo escolher a unidade e o morador a partir do cadastro carregado pelo seed
- [ ] Consigo informar remetente/transportadora, local de armazenamento e observação
- [ ] Após confirmar, a encomenda aparece em "Pendentes" com unidade, destinatário e horário
- [ ] Uma encomenda já entregue não pode ser editada
- [ ] A lista mostra primeiro as mais recentes e é paginada

**Notas.** É o incremento da Sprint 1: o ciclo funcionando **sem IA**, com preenchimento manual.
Serve de base para H02 substituir o formulário pela câmera. É também a **âncora de estimativa** do
projeto: 3 pontos.

---

## H02 · Foto da etiqueta com campos preenchidos

**Épico** E1 Recebimento · **Prioridade** P1 · **Pontos** 8 · **Sprint** 2

> **Como** porteiro, **quero** fotografar a etiqueta e receber bloco, unidade e destinatário já
> preenchidos **para que** eu não precise digitar nada em horário de fila.

**Critérios de aceitação**

- [ ] Ao tocar em "Receber" e tirar a foto, a câmera traseira é usada e a imagem é enviada sem eu
      precisar salvar arquivo
- [ ] Com etiqueta legível, bloco, unidade e destinatário aparecem preenchidos e **editáveis**
- [ ] A mediana do tempo entre a foto e o registro salvo é **≤ 5 s**
- [ ] Se a leitura falhar ou estourar o tempo limite, o formulário abre em branco para digitação
      manual, com aviso — **o fluxo nunca fica travado**
- [ ] A imagem é reduzida no servidor antes de ir para o modelo (custo e latência)
- [ ] Unidade lida que **não existe** no cadastro vem vazia — o sistema não inventa unidade
- [ ] O resultado bruto da leitura é gravado junto à encomenda, para auditoria e para medir a meta de
      **≥ 90 % de registros aceitos sem edição**

**Notas.** O timeout da chamada ao modelo deve ficar **abaixo de 5 s**, para o fallback manual
disparar antes de a meta estourar.

---

## H03 · Notificação de chegada no WhatsApp

**Épico** E2 Notificação · **Prioridade** P1 · **Pontos** 8 · **Sprint** 3

> **Como** morador, **quero** receber uma mensagem no WhatsApp quando minha encomenda chegar **para
> que** ninguém precise me ligar — nem eu precise perguntar na portaria.

**Critérios de aceitação**

- [ ] Encomenda registrada para morador com telefone → mensagem com condomínio, unidade, data e hora
- [ ] Destinatário lido que **não está no cadastro** → a mensagem vai para o morador principal da
      unidade, citando o nome lido e orientando a procurar a portaria caso não reconheça
- [ ] Provedor fora do ar → a encomenda continua registrada e o envio é retentado automaticamente
- [ ] **O registro nunca falha por causa da notificação, e a tela do porteiro não espera o envio**
- [ ] Uma encomenda notificada não é notificada de novo
- [ ] Morador sem telefone não gera envio nem erro na tela
- [ ] **≥ 95 %** das encomendas notificadas em até 5 min do registro

---

## H04 · Retirada validada por telefone

**Épico** E3 Retirada · **Prioridade** P1 · **Pontos** 5 · **Sprint** 3

> **Como** porteiro, **quero** validar a retirada com os 4 últimos dígitos do telefone do morador
> **para que** eu tenha prova de que entreguei para a pessoa certa.

**Critérios de aceitação**

- [ ] Telefone terminando em 4321 + porteiro digita "4321" → retirada registrada com método
      "telefone"
- [ ] Código errado → retirada recusada
- [ ] Morador sem telefone cadastrado → é possível registrar com método "manual" **e observação
      obrigatória**
- [ ] Não é possível registrar duas retiradas para a mesma encomenda
- [ ] Não é possível registrar retirada de encomenda que não está pendente
- [ ] O morador escolhido precisa pertencer à unidade da encomenda
- [ ] A retirada grava morador, horário e método de validação
- [ ] **≥ 80 %** das retiradas validadas por telefone, não manualmente

---

# P2 — Escopo estendido (nesta ordem)

## H05 · Histórico auditável

**Épico** E4 Histórico · **Prioridade** P2 · **Pontos** 5 · **Sprint** 4

> **Como** porteiro, **quero** consultar o histórico do que foi recebido e entregue, com filtro por
> período e busca, **para que** eu me defenda de reclamação de extravio com fato, não com versão.

**Critérios de aceitação**

- [ ] O histórico mostra, por retirada: unidade, destinatário, quem retirou, horários de recebimento
      e de retirada, método de validação e observação
- [ ] Consigo filtrar por intervalo de datas e buscar por nome ou unidade
- [ ] Vejo o total do período, quantas foram validadas por telefone e quantas têm observação
- [ ] A listagem é paginada

**Notas.** Lidera a fila P2 porque fecha o terceiro problema da visão: os dados de auditoria já são
gravados desde H04, mas sem esta tela ninguém os consulta.

---

## H06 · Candidatos quando a leitura é ambígua

**Épico** E1 Recebimento · **Prioridade** P2 · **Pontos** 3 · **Sprint** 4

> **Como** porteiro, **quero** que o sistema me mostre os moradores candidatos quando não tiver
> certeza de quem é o destinatário **para que** eu resolva com um toque, em vez de digitar o nome
> inteiro.

**Critérios de aceitação**

- [ ] Etiqueta com nome abreviado ("Ma. Sarah S. Oliveira") e morador cadastrado como "Maria Sarah
      Silva Oliveira" na unidade lida → morador identificado automaticamente
- [ ] Dois moradores da mesma unidade com nome parecido → os dois aparecem como opção e **nenhum é
      escolhido sozinho**
- [ ] Nome que não corresponde a ninguém → encomenda registrada para a unidade com o nome lido
      guardado como destinatário não cadastrado
- [ ] Toda decisão registra a pontuação, o número de candidatos e o motivo da falha

**Escopo.** Apenas candidatos **dentro da unidade lida**. Estratégias de aproximação para bloco ou
número ilegíveis (busca por nome no condomínio inteiro) ficam **fora** — nesses casos o porteiro
digita, e o campo já é editável desde H02.

---

## H07 · Busca em pendentes

**Épico** E1 Recebimento · **Prioridade** P2 · **Pontos** 3 · **Sprint** 4

> **Como** porteiro, **quero** buscar as encomendas pendentes por nome, unidade ou bloco **para que**
> eu atenda rápido o morador que já está no balcão.

**Critérios de aceitação**

- [ ] Busco por nome do morador, número da unidade ou bloco e vejo só as pendentes correspondentes
- [ ] A busca ignora acentuação e diferença de maiúsculas
- [ ] Busca sem resultado mostra mensagem clara, não lista vazia sem explicação

---

## H08 · Mensagem consolidada

**Épico** E2 Notificação · **Prioridade** P2 · **Pontos** 5 · **Sprint** 4

> **Como** morador que recebeu três encomendas na mesma tarde, **quero** receber **uma** mensagem
> dizendo que tenho três encomendas **para que** meu WhatsApp não seja inundado.

**Critérios de aceitação**

- [ ] N encomendas para o mesmo morador dentro da janela de consolidação → uma única mensagem com a
      contagem
- [ ] Nova encomenda dentro da janela → a janela reinicia; nada é enviado pela metade
- [ ] A janela é configurável por variável de ambiente

---

## H09 · Retirada em lote

**Épico** E3 Retirada · **Prioridade** P2 · **Pontos** 3 · **Sprint** 4

> **Como** porteiro, **quero** entregar várias encomendas da mesma unidade em uma única operação
> **para que** o morador que vem buscar quatro caixas não me custe quatro validações.

**Critérios de aceitação**

- [ ] Consigo selecionar várias pendências da mesma unidade e validar uma vez só
- [ ] Se qualquer encomenda selecionada estiver inválida (já entregue, de outra unidade), **nada** é
      registrado e a mensagem diz o motivo

---

# P3 — Desejável

## H10 · Aviso quando outra pessoa retira

**Épico** E2 Notificação · **Prioridade** P3 · **Pontos** 3 · **Sprint** —

> **Como** morador, **quero** ser avisado quando outra pessoa retira uma encomenda minha **para que**
> eu tenha rastro do que saiu da portaria.

**Critérios de aceitação**

- [ ] Retirada feita por morador diferente do destinatário → o destinatário recebe WhatsApp com quem
      retirou, quando e a unidade
- [ ] Retirada feita pelo próprio destinatário → recebe apenas o comprovante, sem aviso duplicado

---

# Infraestrutura (`chore`)

Não são histórias de usuário — não entregam resultado ao usuário final — mas são pré-requisito da
Definição de Pronto e das rubricas das Sprints 2 e 3.

## S01 · Seed do condomínio piloto

**Prioridade** P1 · **Pontos** 3 · **Sprint** 1

- [ ] `prisma/seed.ts` versionado, **idempotente**, executável em base limpa
- [ ] 1 condomínio com nome, endereço completo e padrão de unidade (usa bloco? exemplo de unidade)
- [ ] ~40 unidades, cobrindo os dois formatos: com bloco/torre e sem bloco
- [ ] ~80 moradores — um principal por unidade + dependentes
- [ ] Nomes que exercitam o casamento: nome composto, sobrenome repetido na mesma unidade, homônimo em
      unidades diferentes
- [ ] Telefones: **apenas os meus** ou números de teste do provedor — nunca telefone real de terceiro
      sem consentimento

## S02 · CI com gate e agente de revisão de PR

**Prioridade** P1 · **Pontos** 2 · **Sprint** 1

- [ ] GitHub Actions rodando lint, build e testes em `push` e `pull_request`
- [ ] **Gate impedindo merge com CI vermelho** (`main` protegida, PR obrigatório)
- [ ] Workflow de **revisão por agente de IA** disparado em `pull_request`, comentando no PR
- [ ] Chave do provedor em *secret* do repositório, nunca no código
- [ ] Agente instruído com as convenções do projeto: Conventional Commits, camadas
      controller → service → repository, testes nas regras de domínio

## S03 · Docker Compose e `.env.example`

**Prioridade** P1 · **Pontos** 2 · **Sprint** 1

- [ ] `docker compose up -d` sobe Postgres, Redis e o provedor de WhatsApp
- [ ] `.env.example` documenta toda variável necessária, sem nenhum segredo real
- [ ] `README` com o passo a passo verificado em máquina limpa

## S04 · Ambiente publicado

**Prioridade** P1 · **Pontos** 3 · **Sprint** 2

- [ ] API, web e banco publicados e acessíveis pelo celular
- [ ] URL registrada no `README`
- [ ] Deploy reproduzível (script ou workflow), não feito à mão

**Por que é P1 e não P2:** a Definição de Pronto exige verificação manual no ambiente publicado — sem
S04 nenhum item fecha a partir da Sprint 2.

---

# Configuração do quadro

**Colunas e WIP** — declarar o limite no nome ou na descrição de cada coluna:

| Coluna | WIP | Entra quando | Sai quando |
|---|---|---|---|
| Backlog | — | Item escrito no formato de história | Selecionado no planejamento |
| Sprint Backlog | ≤ 5 | Estimado, priorizado, com critérios de aceitação | Comecei a codificar |
| Em progresso | **1** | Branch aberta | PR aberto |
| Em revisão | **2** | PR aberto, agente de IA acionado, CI rodando | Apontamentos resolvidos ou justificados |
| Pronto | — | Satisfaz a Definição de Pronto integralmente | — |

**Campos personalizados:** `Prioridade` (P1 · P2 · P3) · `Pontos` (1, 2, 3, 5, 8) · `Sprint` (0 a 4)
· `Épico` (E1 a E4).

**Labels sugeridas:** `historia`, `chore`, `bug`, `blocked`, `E1`…`E4`, `P1`…`P3`.

**Sprint 1 no Sprint Backlog:** H01, S01, S02, S03 — 10 pontos.
