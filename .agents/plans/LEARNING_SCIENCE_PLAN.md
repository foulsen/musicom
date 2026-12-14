# Plano — Ciência da aprendizagem aplicada ao app (memória, fluência e foco)

> Estado do desenvolvimento: [../state/WEB_STATE.md](../state/WEB_STATE.md).
> Relacionados: [FEATURE_ROADMAP.md](./FEATURE_ROADMAP.md), [LEARNING_TRACKS_PLAN.md](./LEARNING_TRACKS_PLAN.md).

- **Data:** 2026-12-13
- **Origem:** conversa sobre como treinar concentração e memória *dentro* dos estudos (teoria musical e
  leitura de partitura), em vez de treiná-las soltas. Este documento só registra o plano; a implementação
  fica para um agente do repositório, proposta por proposta.

## Tese

O que a pesquisa de aprendizagem mais sustenta, e que serve de critério para cada proposta:

1. **Recuperação espaçada** (Roediger & Karpicke; Dunlosky et al., 2013): tentar lembrar, em intervalos
   crescentes, fixa mais que reler. Rever só quando se erra esconde o esquecimento.
2. **Fluência = acerto + velocidade**: para ler partitura, nomear a nota precisa ser automático. Acerto lento
   ainda é item fraco.
3. **Blocos com significado (chunking)** (Chase & Simon, 1973): quem lê bem reconhece intervalos, trechos de
   escala e arpejos, não nota por nota. A teoria (escalas, tríades) é o que forma esses blocos.
4. **Transferência é próxima**: o ganho fica onde se treina. Na guitarra, ler é ligar pauta → braço; treinar
   as duas metades separadas não garante a ligação.
5. **Prática intercalada e foco**: sessões curtas, com duração definida, misturando tipos de item, treinam a
   atenção sustentada e a discriminação entre conceitos.
6. **Audiação** (Edwin Gordon): ouvir por dentro o que está escrito liga leitura, ouvido e teoria.

## O que o app já faz (não refazer)

- **Leitner** genérico de 5 caixas (0 / 1 / 3 / 7 / 14 dias) em `modules/drills/application/leitner.ts`, com
  notas `again` / `hard` / `good`; 4 baralhos em `flashcard-decks.ts` (`intervals`, `intervalNames`,
  `chordFormulas`, `chordSpelling`).
- **Sorteio adaptativo por erro** em `modules/shared/application/weighted-sampling.ts` (taxa de erro suavizada,
  piso 0,15), usado por leitura de notas, armaduras e ear training; Note ID tem o seu em `note-id-sampling.ts`.
- **Painel "Hoje"** (`modules/learn/application/use-today-panel.ts`, `today-summary.ts`): revisões vencidas
  (`use-due-reviews.ts`), pontos fracos de ouvido, corda mais fraca do Note ID, sequência de dias
  (`study-streak.ts`) e lições com status `review`.
- **Trilhas** `fundamentals` (9 lições) e `reading` (15 lições) em `curriculum.ts`, com checkpoint de 5
  perguntas geradas do domínio (`checkpoint-generators.ts`, `generateCheckpoint`) e critério de domínio de 70%
  (`checkpoint-mastery.ts`).

## Restrições transversais

- **Persistência sincronizada**: os stores Pinia são persistidos e sincronizados com a API pelos schemas zod
  de `packages/shared-types/src/*.ts` (`learnSnapshotSchema`, `drills.ts`, `reading.ts`...). Todo campo novo
  persistido entra no schema **com `.default(...)`**, para snapshots antigos continuarem válidos (mesmo padrão
  de `studyDays`), e ganha cobertura em `contracts.test.ts` / `sync.test.ts`.
- **Domínio primeiro**: lógica de agendamento e pontuação em funções puras com testes (padrão de `leitner.ts`
  e `study-streak.ts`); componentes só apresentam.
- **i18n**: todo texto novo em `en.ts` e `pt.ts`.
- **Deploy**: `vercel.json` indica deploy a partir do repositório; não fazer push sem combinar.

---

## Propostas (em ordem de prioridade)

### 1. Revisão espaçada das lições — `[M]`

**Problema.** Uma lição dominada nunca volta: o status `review` só aparece com checkpoint abaixo de 70%, e
`bestCheckpoint` guarda a **melhor** tentativa (`use-learn-view-model.ts`, comentário na linha ~203), o que
esconde o esquecimento.

**Proposta.**
- Dar a cada lição concluída um estado de agendamento reaproveitando `leitner.ts` (é genérico): checkpoint
  dominado avança a caixa; abaixo de 70% volta para a caixa 1.
- Considerar estender as caixas para incluir ~30 dias para lições (parâmetro do agendador ou tabela própria),
  sem mudar o comportamento dos flashcards.
- A revisão refaz o checkpoint com **perguntas novas** (`generateCheckpoint` já deriva do domínio).
- Guardar também a **última** tentativa ao lado da melhor; o status de revisão usa a última.
- Painel "Hoje": "Lições para revisar" passa a listar também as lições vencidas, com a contagem.

**Persistência.** `lessonProgressSchema` ganha `review: { box, dueAt }` e `lastCheckpoint`, ambos opcionais.

**Critério de pronto.** Lição dominada some da revisão e reaparece no vencimento; errar a revisão a traz de
volta no dia seguinte; snapshots antigos carregam sem erro; testes puros do agendamento de lições.

### 2. Fluência: tempo de resposta na leitura de notas — `[S–M]`

**Problema.** `use-note-reading.ts` registra só `correct/total` por item (`noteStats`). Acertar devagar conta
como dominado.

**Proposta.**
- Medir o tempo de cada resposta (do aparecimento da nota ao clique) e guardar por item uma média móvel ou
  mediana recente (limitar o histórico).
- No sorteio, tratar acerto acima de um limiar de tempo como "difícil": peso maior que o de um acerto rápido
  (estender `itemWeight` com um fator de lentidão, mantendo o piso).
- Mostrar o tempo médio por nível e destacar as notas mais lentas, como o Note ID faz com a corda mais fraca.
- Avaliar aplicar o mesmo ao Note ID e às armaduras, reaproveitando a função.

**Persistência.** `reading.ts` (`noteStats`): campo opcional de tempo por item, com default.

**Critério de pronto.** Notas lentas aparecem mais vezes até ficarem rápidas; o tempo médio aparece na UI;
testes da função de peso com tempo.

### 3. Tempo desde a última vez na prática adaptativa — `[S]`

**Problema.** Leitura de notas, armaduras e ear training ponderam só pelo erro acumulado. Um item dominado há
um mês pesa como um dominado hoje, e nada disso aparece como "revisão pendente".

**Proposta (escolher uma, ou as duas).**
- **a)** Guardar `lastSeenAt` por item e aumentar o peso conforme o tempo sem ver (decaimento simples), no
  `weighted-sampling.ts`, para todos os módulos que já o usam.
- **b)** Criar um baralho Leitner `keySignatures` em `flashcard-decks.ts` (armadura ↔ tom maior e relativo
  menor), que entra automaticamente na contagem de revisões do painel "Hoje".

**Critério de pronto.** Itens antigos voltam a aparecer mesmo sem erros recentes; armaduras entram nas
revisões pendentes (se **b**).

### 4. Leitura em blocos (chunking) — `[M]`

**Problema.** Cada pergunta de leitura mostra **uma** nota (`buildNoteReadingQuestion` cria uma passagem de
uma nota). Isso treina nomear notas, mas não ler.

**Proposta.** Novo exercício (aba em `READING_EXERCISES` ou níveis novos) com grupos de 3 a 5 notas:
- **Intervalos pela forma**: duas notas; responder o intervalo (linha-linha = 3ª, linha-espaço = 2ª/4ª...).
- **Trechos de escala e arpejos**: reconhecer qual tríade ou escala está escrita, usando os geradores do
  domínio (`Scale`, `createChord`, `spelledNotes`) e o renderizador de pauta já existente (`createPassage`).
- Opção de tocar o trecho depois de responder.
- Ligar o exercício às lições de tríades, escala maior e `reading-chords` pela prática sugerida
  (`practice.ts`).

**Critério de pronto.** Exercício com sorteio adaptativo, estatística por item e deep-link
(`reading-link.ts`); testes dos geradores.

### 5. Ponte pauta → braço — `[M]`

**Problema.** A leitura (pauta → nome) e o Note ID (braço → nome) existem separados; não encontrei exercício
que ligue a nota escrita ao lugar no braço, que é o que ler na guitarra exige.

**Proposta.**
- Mostrar uma nota (ou um trecho curto) na pauta e pedir que o usuário toque a posição no braço
  (`DrillFretboard` / `NoteIdFretboard`), dentro de uma **posição escolhida** (1ª, 5ª, 7ª...), com a altura
  real validada por `Fretboard.pitchAt` / `Pitch` (oitava importa).
- Estatística por par (nota escrita, posição) com o sorteio adaptativo existente.

**Critério de pronto.** Exercício jogável em desktop e mobile, validação por altura real e testes da
validação.

### 6. Sessão de foco — `[M–L]`

**Proposta.**
- Botão no painel "Hoje" que monta uma sessão de duração escolhida (10 ou 20 min) **intercalando**: flashcards
  vencidos, lições para revisar (proposta 1), itens mais fracos de leitura e de ouvido.
- Cronômetro visível, uma tarefa por vez, sem navegação lateral durante a sessão.
- Resumo no fim: itens feitos, acertos e tempo médio (proposta 2), e o que ficou para a próxima.
- Conta como dia de estudo (`studyDays`).

**Critério de pronto.** A sessão alterna tipos de item, respeita a duração e registra o resultado em cada
módulo de origem (sem estado paralelo).

### 7. Audiação: da pauta ao som — `[S–M]`

**Problema.** O ditado (`dictation`) vai do som para a pauta; falta o caminho inverso.

**Proposta.**
- Mostrar um trecho curto (reusar os níveis do ditado: graus conjuntos, terças, saltos, menor).
- O usuário tenta ouvir por dentro ou cantarolar, e só depois toca o áudio para comparar.
- Autoavaliação `again` / `hard` / `good` (mesmas notas do Leitner) alimentando a estatística do item.

**Critério de pronto.** Exercício com tônica de referência antes do trecho, autoavaliação persistida e
deep-link.

---

## Ordem sugerida

1 e 2 primeiro (menores e de maior impacto), depois 3. Em seguida 4 e 5, que mais conectam teoria, leitura e
guitarra. A 6 depende das anteriores para ter o que intercalar. A 7 pode entrar a qualquer momento.

Ao concluir cada proposta, atualizar [../state/WEB_STATE.md](../state/WEB_STATE.md) e marcar aqui.

- [ ] 1. Revisão espaçada das lições
- [ ] 2. Fluência: tempo de resposta na leitura de notas
- [ ] 3. Tempo desde a última vez na prática adaptativa
- [ ] 4. Leitura em blocos
- [ ] 5. Ponte pauta → braço
- [ ] 6. Sessão de foco
- [ ] 7. Audiação
