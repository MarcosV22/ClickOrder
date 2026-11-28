# Sorting Station: relatório de reprodução da verificação técnica

> **Status:** Ativo / Registro histórico imutável da verificação de 28/11/2026  
> **Escopo:** Material suplementar do artigo acadêmico (verificação técnica do commit `e829bf2`).  
> **Dependências:** [`08-testing-and-quality.md`](./08-testing-and-quality.md), [`09-build-deploy.md`](./09-build-deploy.md), [`12-pedagogy-and-academic-traceability.md`](./12-pedagogy-and-academic-traceability.md).  
> 
> *Os números abaixo referem-se exclusivamente ao commit indicado. Verificações de versões posteriores devem gerar um novo relatório, sem alterar este.*

Material suplementar do artigo *Sorting Station: uma plataforma educacional interativa para o ensino de algoritmos de ordenação*.

## 1. Versão examinada

| Item | Valor |
|---|---|
| Repositório | https://github.com/MarcosV22/ClickOrder |
| Commit | `e829bf269d7592608d5f496ea931a17cdd097bc6` (25/11/2026 09:34 -04:00, "ATT R3.2") |
| Versão publicada | https://sortingstation.vercel.app/ (acessada em 28/11/2026; `Last-Modified` 28/11/2026 05:21 GMT) |
| Data da verificação | 28/11/2026 |
| Ambiente | Windows 11 Pro; Node.js 24.21.0; pnpm 10.34.3; Vitest 5.0.0; TypeScript 5.9.3; Vite 8.0.5 |

## 2. Comandos

```
git checkout e829bf269d7592608d5f496ea931a17cdd097bc6
pnpm install --frozen-lockfile        # pnpm 10.34.3, conforme .mise.toml
npx vitest run
npx tsc --noEmit
npx vite build
```

Observação: em uma primeira execução, o `node_modules` existente não continha o pacote `happy-dom`, e 15 arquivos de teste de interface não iniciaram (589 testes em 45 arquivos). Após a instalação limpa pelo lockfile, todos os arquivos executaram.

## 3. Resultados

- `vitest run`: **745 testes aprovados em 60 arquivos**, sem falhas.
- Recorte do artigo (excluídos os arquivos dedicados a Merge Sort e Quick Sort): **573 testes em 44 arquivos**. O arquivo `persistence.test.ts` (69 testes) permanece no recorte, embora 5 de seus testes se refiram a Merge/Quick Sort.
- `tsc --noEmit`: sem erros.
- `vite build`: concluído sem erros (apenas aviso de tamanho de bloco > 500 kB).

## 4. Comparação entre a compilação local e a versão publicada

Procedimento: compilação local do commit (`npx vite build`) e download dos arquivos referenciados por `https://sortingstation.vercel.app/` em 28/11/2026; comparação com `cmp` e SHA-256.

| Arquivo | Local (`dist/assets/`) | Publicado (`/assets/`) | SHA-256 | Resultado |
|---|---|---|---|---|
| JavaScript | `index-DyuHiTeZ.js` | `index-VbLIbsq3.js` | `48a925c7aa7f9154fa465490e0779f1170a40dd62f690e5d8f04672240850022` (ambos) | **Idêntico byte a byte** (809.992 bytes) |
| CSS | `index-CMcaZE7t.css` (`20820ae9…6b476e`) | `index-CuW7NIfj.css` (`656b998c…0dd96`) | diferentes | Mesmo conjunto de seletores; diferenças apenas no arredondamento de coordenadas de cor `oklab()` a partir da 7ª casa decimal |
| HTML | `index.html` | `/` | — | Idêntico, exceto nomes dos arquivos com hash e espaçamento |

A diferença no CSS é compatível com a conversão numérica de cores em ambientes de compilação distintos e não altera regras de estilo. Os nomes com hash diferem porque derivam do conteúdo agregado do build.

## 5. Testes por arquivo (recorte do artigo)

| Arquivo | Testes | Situação |
|---|---:|---|
| `src/game/briefing/briefing.test.ts` | 20 | aprovado |
| `src/game/campaign/campaignSummary.test.ts` | 4 | aprovado |
| `src/game/curriculum/caseCatalog.test.ts` | 11 | aprovado |
| `src/game/curriculum/practiceCatalog.test.ts` | 12 | aprovado |
| `src/game/curriculum/supportConfig.test.ts` | 6 | aprovado |
| `src/game/demonstration/demonstration.test.ts` | 24 | aprovado |
| `src/game/generation/arrayGenerator.test.ts` | 36 | aprovado |
| `src/game/persistence/persistence.test.ts` | 69 | aprovado |
| `src/game/replay/replayModel.test.ts` | 11 | aprovado |
| `src/game/replay/replayPseudocode.test.ts` | 12 | aprovado |
| `src/game/replay/selectionReplayModel.test.ts` | 9 | aprovado |
| `src/game/replay/selectionReplayPseudocode.test.ts` | 9 | aprovado |
| `src/game/session/protocolScore.test.ts` | 11 | aprovado |
| `src/game/session/sessionMetrics.test.ts` | 5 | aprovado |
| `src/game/sorting/bubbleSortEngine.test.ts` | 39 | aprovado |
| `src/game/sorting/insertion/insertionConstraints.test.ts` | 14 | aprovado |
| `src/game/sorting/insertion/insertionPedagogy.test.ts` | 6 | aprovado |
| `src/game/sorting/insertion/insertionPracticeGameplay.test.ts` | 13 | aprovado |
| `src/game/sorting/insertion/insertionReplayModel.test.ts` | 13 | aprovado |
| `src/game/sorting/insertion/insertionReplayPseudocode.test.ts` | 8 | aprovado |
| `src/game/sorting/insertion/insertionSortEngine.test.ts` | 18 | aprovado |
| `src/game/sorting/insertion/insertionTutorialGuide.test.ts` | 3 | aprovado |
| `src/game/sorting/insertion/practiceCatalog.test.ts` | 5 | aprovado |
| `src/game/sorting/selection/selectionCampaign.test.ts` | 19 | aprovado |
| `src/game/sorting/selection/selectionConstraints.test.ts` | 20 | aprovado |
| `src/game/sorting/selection/selectionSortEngine.test.ts` | 18 | aprovado |
| `src/game/sorting/selection/selectionTutorialGuide.test.ts` | 3 | aprovado |
| `src/game/tutorial/tutorialGuide.test.ts` | 5 | aprovado |
| `src/screens/algorithmCaseFlow.test.tsx` | 10 | aprovado |
| `src/screens/basicPracticesConsolidation.test.tsx` | 9 | aprovado |
| `src/screens/bubbleModuleOverviewV2.test.tsx` | 13 | aprovado |
| `src/screens/bubbleV2Pilot.test.tsx` | 11 | aprovado |
| `src/screens/campaignCompleteConfig.test.ts` | 3 | aprovado |
| `src/screens/homeScreen.test.tsx` | 12 | aprovado |
| `src/screens/illustratedBriefings.test.tsx` | 7 | aprovado |
| `src/screens/insertionGameScreenV2.test.tsx` | 7 | aprovado |
| `src/screens/insertionModuleOverviewV2.test.tsx` | 13 | aprovado |
| `src/screens/insertionTutorialScreen.test.tsx` | 5 | aprovado |
| `src/screens/practiceFlow.test.tsx` | 9 | aprovado |
| `src/screens/protocolCatalog.test.ts` | 19 | aprovado |
| `src/screens/scaffoldingFading.test.tsx` | 10 | aprovado |
| `src/screens/selectionGameScreenV2.test.tsx` | 6 | aprovado |
| `src/screens/selectionModuleOverviewV2.test.tsx` | 13 | aprovado |
| `src/screens/selectionTutorialScreen.test.tsx` | 3 | aprovado |

Arquivos fora do recorte (Merge Sort e Quick Sort): 16 arquivos, 172 testes, todos aprovados.

## 6. Casos examinados na versão publicada (Tabela 3 do artigo)

Entradas pseudoaleatórias registradas integralmente para permitir repetir o exame (a semente não é exibida na interface):

| Módulo / atividade | Vetor inicial | Decisões | Resultado |
|---|---|---|---|
| Bubble Sort, prática básica | [36, 68, 10, 34] | 1 decisão incorreta (trocar 36 e 68), demais corretas, nenhuma dica | 6 comparações, 4 trocas, 1 erro, pontuação 90 |
| Selection Sort, prática básica | [41, 4, 28, 51] | todas corretas | 6 comparações, 2 trocas, 0 erros, pontuação 100 |
| Insertion Sort, prática básica | [79, 47, 87, 48] | todas corretas | 5 comparações, 3 deslocamentos, 3 inserções, 0 erros, pontuação 100 |
| Revisão (Bubble Sort) | [36, 68, 10, 34] | passo 2 de 6 | condição 68 > 10 verdadeira; linhas 4 e 5 destacadas; estado [36, 10, 68, 34] |
| Persistência | — | conclusão da prática básica e recarga | progresso "1 de 3 práticas" restaurado nos três módulos |

Casos com entrada fixa disponíveis na plataforma: Bubble Sort [10, 30, 20, 40, 50]; Selection Sort [10, 20, 30, 40, 50]; Insertion Sort [10, 20, 40, 30, 50].
