# 08 — Testes, Qualidade de Software e Definition of Done

> **Documento canônico:** Diagnóstico da cobertura atual, estratégia de garantia da qualidade (QA), matriz de casos de teste pedagógicos e critérios de Definition of Done do **Sorting Station**.  
> **Status:** Ativo / Base de Verdade da Wiki  
> **Data:** 08/09/2026  
> **Dependências:** [`AGENTS.md`](../../AGENTS.md), [`CLAUDE.md`](../../CLAUDE.md), [`package.json`](../../package.json), [`00-repository-inventory.md`](./00-repository-inventory.md), [`02-system-architecture.md`](./02-system-architecture.md), [`04-sorting-engine.md`](./04-sorting-engine.md).

---

## 1. Estado Real dos Testes Automatizados Atuais

Com as conclusões dos marcos **P0**, **P1**, **P2.1**, **P2.1-G** e **P2.2 (Insertion Sort e Schema v4)**, a infraestrutura de testes automatizados do projeto cobre 100% da lógica pura de domínio, FSMs de ordenação (Bubble, Selection e Insertion Sort), tutoriais, conjuntos de prática progressiva, agregação de resultados, geração procedural Mulberry32, briefing, telemetria de sessão, replay da execução, pseudocódigo sincronizado, modo demonstração e persistência Schema v4:

- **Framework de Testes Implementado:** **Vitest** (`vitest ^5.0.0`) instalado como dependência de desenvolvimento canônica via `pnpm add -D vitest`.
- **Reprodução documentada:** a execução de 28/11/2026 sobre o commit `e829bf2` (comandos, ambiente, hashes do build versus versão publicada e recorte de 573 testes em 44 arquivos usado no artigo) está em [`reproducibility-report-e829bf2.md`](./reproducibility-report-e829bf2.md). Observação operacional: um `node_modules` sem `happy-dom` impede 15 arquivos de teste de interface de iniciar; use `pnpm install --frozen-lockfile` com o pnpm fixado em `.mise.toml`.
- **Arquivos de Teste Ativos (60 arquivos, 745 testes automatizados aprovados 100% verde):**
  1. `src/screens/illustratedBriefings.test.tsx` (7 testes - Briefings Ilustrados Canônicos para Bubble, Selection, Insertion, Merge e Quick Sort, e integridade estrutural do ProtocolCard)
  2. `src/game/sorting/quick/quickConstraints.test.ts` (5 testes - Constraints procedurais Mulberry32 do Quick Sort para níveis básico, intermediário e avançado, predicado de igualdade via engine real e fallbacks curados)
  3. `src/game/sorting/quick/quickPedagogy.test.ts` (4 testes - Feedback formativo de erro, scaffolding de dicas em 3 níveis e precedência de realce visual)
  4. `src/game/sorting/quick/quickTutorialGuide.test.ts` (3 testes - Tutorial guiado sobre [4a, 4b, 1, 2, 3], comprovação de instabilidade e métricas 6 comps / 3 trocas / 6 escritas)
  5. `src/game/sorting/quick/quickDemonstration.test.ts` (3 testes - Demonstração canônica sobre [5, 2, 4, 1, 3], 6 comps / 5 trocas / 10 escritas, history e integração)
  6. `src/game/sorting/quick/quickSortEngine.test.ts` (31 testes - Engine Pura Quick Sort: Casos base, referências [5, 2, 4, 1, 3] e [4a, 4b, 1, 2, 3], omissão de auto-trocas, métricas writesInArray = 2 * swaps, avanço automático, invariantes, erros sem avanço, ações impossíveis, imutabilidade, reconstrução factual e limites da pilha de memória)
  7. `src/screens/mergeIntegrationFlow.test.tsx` (7 testes - Fluxo de Integração do Merge Sort: Hub, Tutorial com conclusão factual, Demonstração observacional sem efeitos colaterais, Gravação canônica v4, Conclusão inter-sessões 3/3 e Ação de Repetição)
  8. `src/screens/mergePracticeFlow.test.tsx` (26 testes - Estação de Intercalação Desktop-First, Confluência de Ramais, Buffer Auxiliar, Despacho Estável com Prioridade Esquerda, Drenagem Sem Comparações, Ações Bloqueadas, Telemetria Segregada de Escritas, Roteamento no App e Fallback Procedural de Duplicatas)
  9. `src/screens/mergeReplayScreen.test.tsx` (8 testes - Replay de Merge Sort com pseudocódigo de 30 linhas sincronizado, frentes fáticas passadas e controles de transporte temporal)
  10. `src/game/sorting/merge/mergeReplayModel.test.ts` (8 testes - Modelo funcional puro de replay e invariante 1+N quadros)
  11. `src/game/sorting/merge/mergeReplayPseudocode.test.ts` (7 testes - Mapeamento de 30 linhas canônicas para quadros do Merge Sort)
  12. `src/game/sorting/merge/mergeSortEngine.test.ts` (22 testes - Engine Pura, Casos Base, Recorrência n=4,5,6, Estabilidade, Drenagem Lateral e Reconstrução via History)
  13. `src/game/sorting/merge/mergeConstraints.test.ts` (14 testes - Constraints, Predicado de Confronto Real, Rótulos Estáveis e Catálogo)
  14. `src/game/sorting/merge/mergeTutorialGuide.test.ts` (5 testes - Vetor [4a, 1, 3, 4b], 5 comps, 16 escritas, Desempate Reflexivo e Recuperação de Erro)
  15. `src/game/demonstration/mergeDemonstration.test.ts` (8 testes - Vetor [7, 2, 5, 3], 5 comps, 16 escritas, Histórico e Visual Step Frames)
  16. `src/game/briefing/mergeBriefing.test.ts` (5 testes - 7 Pontos Pedagógicos, Destaques Canônicos e Blindagem contra FSM)
  17. `src/game/persistence/persistence.test.ts` (69 testes - Schema v4, Gravação Única, Merge Sort namespaces, Isolamento Estrito e Integridade Factual de Tutorial)
  18. `src/screens/protocolCatalog.test.ts` (16 testes - 4 Protocolos Disponíveis com Merge Sort ativo)
  19. `src/game/sorting/selection/selectionSortEngine.test.ts` (18 testes)
  20. `src/game/sorting/insertion/insertionSortEngine.test.ts` (18 testes)
  21. `src/game/replay/selectionReplayPseudocode.test.ts` (9 testes)
  22. `src/game/sorting/insertion/insertionReplayModel.test.ts` (13 testes)
  23. `src/game/briefing/briefing.test.ts` (20 testes)
  24. `src/game/curriculum/practiceCatalog.test.ts` (12 testes - Catálogo Curricular Transversal com 5 módulos canônicos e metadados enriquecidos)
  25. `src/screens/practiceFlow.test.tsx` (9 testes - Integração de Seletor, Conclusão de Práticas, Foco de Aprendizagem e Cenário Cross-Sessão)
  26. `src/game/generation/arrayGenerator.test.ts` (36 testes - Geração Universal Mulberry32 e Diferenciação Curricular Bubble Sort)
  27. `src/game/sorting/bubbleSortEngine.test.ts` (39 testes)
  28. `src/game/replay/replayModel.test.ts` (11 testes)
  29. `src/game/sorting/selection/selectionCampaign.test.ts` (19 testes)
  30. `src/game/demonstration/demonstration.test.ts` (24 testes)
  31. `src/game/replay/replayPseudocode.test.ts` (12 testes)
  32. `src/game/sorting/selection/selectionConstraints.test.ts` (20 testes - Constraints procedurais Selection Sort e diferenciação curricular)
  33: `src/game/replay/selectionReplayModel.test.ts` (9 testes)
  34. `src/game/sorting/insertion/insertionReplayPseudocode.test.ts` (8 testes)
  35. `src/game/sorting/selection/selectionTutorialGuide.test.ts` (3 testes)
  36. `src/game/sorting/insertion/insertionConstraints.test.ts` (14 testes - Constraints procedurais Insertion Sort e diferenciação curricular)
  37. `src/game/sorting/insertion/insertionPracticeGameplay.test.ts` (13 testes)
  38. `src/game/sorting/insertion/insertionTutorialGuide.test.ts` (3 testes)
  39. `src/game/session/protocolScore.test.ts` (11 testes)
  40. `src/game/sorting/insertion/practiceCatalog.test.ts` (5 testes)
  41. `src/game/tutorial/tutorialGuide.test.ts` (5 testes)
  42. `src/game/campaign/campaignSummary.test.ts` (4 testes)
  43. `src/game/sorting/insertion/insertionPedagogy.test.ts` (6 testes)
  44. `src/screens/campaignCompleteConfig.test.ts` (3 testes)
  45. `src/game/session/sessionMetrics.test.ts` (5 testes)
  46. `src/screens/quickPracticeFlow.test.tsx` (16 testes - Interface QuickGameScreen)
  47. `src/game/curriculum/supportConfig.test.ts` (11 testes - Configurações de andaime cognitivo e cores temáticas)
  48. `src/screens/scaffoldingFading.test.tsx` (5 testes - Testes comportamentais de desvanecimento de suporte visual nas 3 telas)
  49. `src/game/curriculum/caseCatalog.test.ts` (11 testes - Catálogo canônico de Casos do Algoritmo, casos-piloto Bubble, Selection e Insertion, invariantes de zero PRNG e reflexões factuais puras)
  50. `src/screens/algorithmCaseFlow.test.tsx` (10 testes - Fluxo integrado de Casos do Algoritmo: seleção em PracticeSelector, cards dedicados, bloqueio/desbloqueio dinâmico, execução com engines reais, ResultScreen em modo caso com reflexão factual e CTAs dedicados, repetição determinística e Replay round-trip)
  51. `src/screens/bubbleV2Pilot.test.tsx` (11 testes - Piloto End-to-End Bubble Sort V2 + Hardening UX-PRACTICE-R3.1: Visão Geral, Tutorial com predição ativa, Prática Ativa com botoeira neutra simétrica `[1] TROCAR / [2] MANTER`, pergunta semanticamente coerente, dica orientadora sem entrega de botão, checkpoint pós-1ª passada determinístico garantindo sempre a resposta correta sem duplicatas/ordenação/posição fixa, estabilidade em duplicatas, Tela de Resultados V2 e isolamento `?uxTest=1`)
  52. `src/screens/homeScreen.test.tsx` (14 testes - Hub e Launcher Educacional Visual: cartões ativos de módulos, renderização de mini visual da mecânica, indicador de 3 pontos, botão COMEÇAR/CONTINUAR, ausência de Merge na Home e navegação)
  53. `src/screens/insertionModuleOverviewV2.test.tsx` (13 testes - Introdução Visual-First do Insertion Sort: título dominante, frase conceitual única, stepper interativo [2, 5, 3], ausência de ORD/jargão na camada primária, accordion técnico com 11 instruções e navegação)
  54. `src/screens/selectionModuleOverviewV2.test.tsx` (13 testes - Introdução Visual-First do Selection Sort: título dominante, frase conceitual única, stepper interativo [4, 1, 3], regra PROCURAR ≠ MOVER, imutabilidade das caixas durante inspeção, ausência de jargão formal na camada primária, accordion técnico com 13 instruções de SELECTION_SORT_PSEUDOCODE, complexidade assintótica formal e navegação)
  55. `src/screens/bubbleModuleOverviewV2.test.tsx` (13 testes - Introdução Visual-First do Bubble Sort sob o layout compartilhado `LearningModuleOverviewLayout`: renderização inicial sobre [8, 3], stepper dos 3 passos conceituais, banner pedagógico `COMPARAÇÃO LOCAL: Apenas vizinhos imediatos trocam de lugar diretamente.`, ausência de jargão na camada primária, accordion técnico com 9 instruções canônicas de `BUBBLE_SORT_PSEUDOCODE`, complexidade assintótica formal $\Theta(n^2)$ da variante canônica sem flag de parada por padrão e acionamento de rotas)
  56. `src/screens/selectionTutorialScreen.test.tsx` (3 testes - Tutorial Visual-First do Selection Sort: predição ativa sobre [4, 1, 3], esteira estática durante inspeções, feedback causal, checkpoint pré-commit e conclusão)
  57. `src/screens/selectionGameScreenV2.test.tsx` (6 testes - Prática Básica Visual-First do Selection Sort + Hardenings UX-PRACTICE-R3.1/R3.2: esteira estática em busca sem métricas ao vivo no cabeçalho primário, erro causal sem avanço do scanner registrado no Nível 3, atalhos 1 e 2, checkpoint pré-commit sem spoiler no título e sem ordenação crescente automática, ausência de `INSPECT`/`COMMIT` no Nível 1 em favor de `BUSCA`/`POSICIONAMENTO`, dica Nível 2, fluxo único direto de conclusão sem segunda confirmação redundante e ausência de "vagas"/emojis)
  58. `src/screens/insertionTutorialScreen.test.tsx` (5 testes - Tutorial Visual-First do Insertion Sort: predição ativa de hipótese sobre [4, 2, 3], neutralidade dos botões sem pistas de cores pré-clique, esteira com chave suspensa e vaga física [ _ ], feedback causal pedagógico em decisão errônea sem avanço do estado, acerto com deslocamento, checkpoint conceitual pós-primeiro deslocamento com reforço de DESLOCAMENTO ≠ TROCA, e fluxo completo até onComplete)
  59. `src/screens/insertionGameScreenV2.test.tsx` (7 testes - Prática Básica Visual-First do Insertion Sort com hardenings UX-PRACTICE-R2.1, R3.1 e R3.2: invariante `ORD LOCAL ≠ OK DEFINITIVO`, ausência de métricas operacionais no cabeçalho de decisão, ocultação de índices visuais `#1..#4` por padrão na camada básica com preservação em `aria-label`/`.sr-only` e exibição sob demanda no Nível 3, reinicialização limpa zerando `hintsUsed`/erros/penalidades, dica contextual sem spoiler e conclusão direta única com payload canônico)
  60. `src/screens/basicPracticesConsolidation.test.tsx` (9 testes - Consolidação Transversal UX-PRACTICE-R3.2: roteamento completo das 9 práticas regulares a partir da Home para Bubble/Selection/Insertion Básica V2 vs. Intermediária `SUPORTE REDUZIDO` vs. Avançada `AUTONOMIA MÁXIMA`, isolamento de Casos do Algoritmo e Desafio Early Exit contra roteamento indevido V2, retorno padronizado `[ ← Práticas ]` ao `PracticeSelector` correto sem gravar conclusão espúria, transição Tutorial → Básica V2 → Seletor, fluxo único de conclusão sem dupla confirmação → `ResultScreen` oficial → Replay → avanço curricular, preservação de score/recordes Schema v4 sem desempate por tempo e abertura de `Aprofundamento técnico` com 9, 13 e 11 linhas canônicas de pseudocódigo)
- **Scripts de Teste Canônicos em [`package.json`](../../package.json):**
  - `pnpm run test:run`: Execução única headless da suíte completa;
  - `pnpm test`: Modo watch interativo de desenvolvimento.

---

## 2. Estratégia de Qualidade Proposta

A Pirâmide de Qualidade do Sorting Station possui seus dois primeiros níveis totalmente consolidados:

```mermaid
graph TD
    subgraph Piramide_Qualidade ["Pirâmide de Garantia da Qualidade"]
        N1["Nível 1: Checagem Estática & Tipagem\n(tsc, vite build, oxfmt) [ATIVO HOJE]"]
        N2["Nível 2: Testes Unitários de Domínio & Persistência\n(Vitest: 598 testes em 46 arquivos) [ATIVO HOJE]"]
        N3["Nível 3: Testes de Integração de FSM & Telas\n(Transições de estado, callbacks, fluxos) [ATIVO HOJE]"]
        N4["Nível 4: Acessibilidade, Responsividade & E2E\n(Teclado, reduced-motion, telas) [PLANEJADO / HOMOLOGAÇÃO MANUAL PENDENTE]"]

        N1 --> N2
        N2 --> N3
        N3 --> N4
    end
```

> [!NOTE]
> **Tooling de Teste Ativo:**  
> O **Vitest** é o executor oficial de testes do projeto, com **435 testes automatizados 100% verdes** distribuídos em 30 arquivos de teste (incluindo a suíte de Merge Sort com 22 testes unitários). A homologação visual interativa renderizada em browser real (viewports 1366x768, 1600x900, 1920x1080 e <700px) do marco PLATFORM-R1-B permanece como pendência manual declarada.

---

## 3. Matriz de Casos de Teste Essenciais da Engine de Ordenação `[PLANEJADO]`

Quando a engine de ordenação for desacoplada em TypeScript puro ([`04-sorting-engine.md`](./04-sorting-engine.md)), os seguintes cenários de teste unitário devem ser implementados obrigatoriamente:

### 3.1. Casos Limítrofes e Configurações de Vetor
1. **Vetor Inversamente Ordenado (Pior Caso):**  
   - Vetor: `[5, 4, 3, 2, 1]`.  
   - Critério: Deve exigir o número máximo teórico de comparações $\frac{n(n-1)}{2} = 10$ e exatamente $10$ trocas.
2. **Vetor Já Ordenado (Melhor Caso):**  
   - Vetor: `[1, 2, 3, 4, 5]`.  
   - Critério: Todas as comparações da primeira passada devem resultar em `KEEP` ($A[j] \le A[j+1]$); na variante com *early exit*, a fase deve se encerrar após $n-1 = 4$ comparações e 0 trocas.
3. **Vetor com Elementos Duplicados:**  
   - Vetor: `[4, 2, 4, 1]`.  
   - Critério: Ao comparar $4$ com $4$, a decisão correta mandatória é **MANTER (`KEEP`)**, garantindo a estabilidade matemática do algoritmo ($A[j] \le A[j+1]$).
4. **Tamanhos Mínimos:**  
   - Vetor com 2 elementos: `[2, 1]` (exige 1 comparação e 1 troca) e `[1, 2]` (exige 1 comparação e 0 trocas).
   - Vetor com 1 elemento: `[7]` (detectado como trivialmente ordenado sem comparações).

### 3.2. Testes da Máquina de Estados Finita (FSM)
1. **Seleção de Par Esperado:**  
   - Tentar selecionar o par $[j, j+1]$ no estado `AWAITING_PAIR_SELECTION` transita para `AWAITING_DECISION`.
   - Tentar selecionar um par arbitrário fora da sequência incrementa o contador `errors`, preserva o estado e emite aviso explicativo.
2. **Decisão de Troca (*Swap Decision*):**  
   - Submeter ação de troca quando $A[j] > A[j+1]$ é validado com sucesso, permuta os valores no array de trabalho e incrementa `swaps`.
   - Submeter ação de troca quando $A[j] \le A[j+1]$ é rejeitado como erro pedagógico, incrementa `errors` e não altera o vetor.
3. **Decisão de Manutenção (*Keep Decision*):**  
   - Submeter ação de manter quando $A[j] \le A[j+1]$ é validado com sucesso e não altera o vetor.
   - Submeter ação de manter quando $A[j] > A[j+1]$ é rejeitado como erro pedagógico, explicando a violação da passada.
4. **Avanço de Ponteiros e Fim de Passada:**  
   - Quando $j < n - 2 - i$, o ponteiro $j$ avança para $j + 1$.
   - Quando $j = n - 2 - i$, a passada é finalizada, $i$ incrementa para $i + 1$, $j$ é resetado para $0$ e o elemento na posição $n - 1 - i$ é marcado como `LOCKED` no `sortedBoundary`.
5. **Comportamento de Dica e Reset:**  
   - Disparar `requestHint()` incrementa `hintsUsed` e retorna o par exato da vez com a ação esperada.
   - Disparar `resetPhase()` restaura o vetor para `initialArray` e reinicia todos os ponteiros e contadores.

---

## 4. Testes de Integração e Fluxo do Front-End `[PLANEJADO]`

### 4.1. Fluxo de Transição entre Telas
Verificar se o chaveamento de `screen` em [`src/App.tsx`](../../src/App.tsx) mantém a integridade do ciclo:
- `HomeScreen` $\xrightarrow{\text{onStart}}$ `TutorialScreen` $\xrightarrow{\text{onUnderstood}}$ `GameScreen` $\xrightarrow{\text{onComplete}}$ `ResultScreen`.
- `ResultScreen` $\xrightarrow{\text{onRepeat}}$ recarrega a mesma fase com resultado limpo.
- `ResultScreen` $\xrightarrow{\text{onNext}}$ incrementa a fase de 1 para 2, e de 2 para 3, com instâncias limpas via `key={'game-phase-${phase}'}`.

### 4.2. Responsividade e Quebra de Layout
- Validar se a esteira transportadora em `GameScreen.tsx` não transborda lateralmente em viewports móveis ($375\text{px}$, $768\text{px}$) ou se ativa barra de rolagem horizontal segura (`overflow-x-auto`).
- Validar se o layout permanece estável em resoluções de desktop ($1024\text{px}$, $1440\text{px}$, $1920\text{px}$).

### 4.3. Sensibilidade a Movimento (`prefers-reduced-motion`)
- Testar se ao emular `@media (prefers-reduced-motion: reduce)`, as animações `@keyframes conveyor` (esteira) e `@keyframes swap-*` (deslocamento vertical/horizontal) são desativadas ou simplificadas para transições instantâneas de opacidade.

### 4.4. Acessibilidade de Teclado e Foco (a11y)
- Testar se todas as ações operacionais da esteira podem ser completadas utilizando **exclusivamente o teclado** (`Tab`, `Shift+Tab`, `Enter` e `Space`), sem dependência de cliques com ponteiro do mouse.
- Garantir que o indicador de foco nativo (`focus-visible`) seja perfeitamente distinguível contra o fundo escuro `#060b1a`.

### 4.5. Prevenção de Regressões Visuais Críticas
- Prevenir a recorrência do defeito visual onde `setSelected(null)` executava antes do `setTimeout`, aplicando `"left"` a ambas as caixas na troca.
- Verificar a renderização correta de todas as webfonts (`Orbitron`, `Space Mono`, `Exo 2`) sem transições bruscas de texto não estilizado (FOUT).

---

## 5. Checklists de Definition of Done (DoD)

Para assegurar que qualquer nova contribuição mantenha a estabilidade técnica e pedagógica do repositório, os seguintes checklists devem ser rigorosamente atendidos antes da conclusão de qualquer tarefa:

---

### DoD 1 — Mudança de UI (Componentes, CSS, Estilos)
- [ ] O componente segue o padrão obrigatório de **`export default`** ([`AGENTS.md`](../../AGENTS.md)).
- [ ] Todas as tags JSX estão explicitamente fechadas e chaves balanceadas ([`AGENTS.md`](../../AGENTS.md)).
- [ ] Strings literais contendo apóstrofos utilizam aspas duplas (ex.: `"Don't"`) ([`AGENTS.md`](../../AGENTS.md)).
- [ ] O componente não introduziu arquivos `tailwind.config.*` ou `postcss.config.*`.
- [ ] A estilização respeita os tokens `@theme inline` e a tipografia estabelecida em [`05-ux-design-system.md`](./05-ux-design-system.md).
- [ ] Elementos clicáveis possuem suporte a teclado (`tabIndex={0}`, `role="button"` ou tag `<button>`).
- [ ] Não há quebra de layout em resoluções de desktop ($\ge 1024\text{px}$) e visualização de iframe no Figma Make.
- [ ] `npm run build` compila sem erros (código de saída 0).
- [ ] `npx tsc --noEmit` passa com 0 erros de tipagem.

---

### DoD 2 — Mudança de Engine (Lógica de Ordenação, FSM, Regras)
- [ ] A lógica de ordenação está desacoplada de efeitos visuais imperativos do React.
- [ ] A máquina de estados impede a seleção de pares arbitrários fora da sequência determinística do algoritmo.
- [ ] Ações incorretas geram feedback explicativo em vez de apenas validação binária.
- [ ] A fixação de elementos definitivamente ordenados (`sortedBoundary`) é computada formalmente a partir das passadas concluídas, e não por heurísticas superficiais.
- [ ] O cálculo de métricas (`comparisons`, `swaps`, `errors`, `hintsUsed`) é determinístico e auditável.
- [ ] A invariante de laço do algoritmo é estritamente preservada em todos os passos.
- [ ] `npm run build` compila sem erros.
- [ ] `npx tsc --noEmit` passa com 0 erros de tipagem.

---

### DoD 3 — Nova Fase
- [ ] O vetor da nova fase foi testado matematicamente quanto ao número mínimo e máximo de comparações e trocas.
- [ ] A quantidade de elementos não provoca estouro lateral (*horizontal overflow*) no contêiner da esteira (usar `size="sm"` se $n \ge 8$).
- [ ] O vetor possui valor didático claro (demonstra uma propriedade relevante: reversão, quase ordenado ou duplicatas).
- [ ] A matriz `PHASES` em `src/App.tsx` e as constantes de total de fases foram sincronizadas.
- [ ] A tela de resultado calcula corretamente a barra de eficiência para as grandezas da nova fase.
- [ ] `npm run build` e `npx tsc --noEmit` validados com sucesso.

---

### DoD 4 — Novo Algoritmo (Selection Sort, Insertion Sort, etc.)
- [ ] O algoritmo possui **mecânica interativa dedicada**, sem copiar a esteira de permutas locais do Bubble Sort ([`04-sorting-engine.md`](./04-sorting-engine.md)).
- [ ] Foi implementada uma estratégia desacoplada compatível com a interface `SortingStrategy`.
- [ ] O bloco de pseudocódigo correspondente foi redigido e sincronizado com os passos do novo protocolo.
- [ ] Foram definidos os estados visuais específicos (ex.: scanner de mínimo no Selection Sort; pacote elevado no Insertion Sort).
- [ ] O tutorial explicativo correspondente foi elaborado antes da liberação do gameplay.
- [ ] Foi criado ou atualizado um ADR formal documentando a integração do novo algoritmo.
- [ ] `npm run build` e `npx tsc --noEmit` validados com sucesso.
