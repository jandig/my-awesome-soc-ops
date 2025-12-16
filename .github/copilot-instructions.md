# Copilot Instructions

- [ ] Lint: npm run lint
- [ ] Build: npm run build
- [ ] Test: npm test

- Purpose: single-page React 19 bingo; entry [src/main.tsx](src/main.tsx) renders `App` with `StartScreen` → `GameScreen` → `BingoModal` flow (see [src/App.tsx](src/App.tsx)).
- State/persistence: [src/hooks/useBingoGame.ts](src/hooks/useBingoGame.ts) owns `gameState`, `board`, `winningLine`, `winningSquareIds`, `showBingoModal`; saves to localStorage key `bingo-game-state` with STORAGE_VERSION + SSR guard.
- Board logic: [src/utils/bingoLogic.ts](src/utils/bingoLogic.ts) generates 25 squares with free center id 12 auto-marked, toggles ignoring free space, detects first row/col/diag bingo, and returns winning ids as a Set.
- Data/types: 24 prompts + `FREE_SPACE` in [src/data/questions.ts](src/data/questions.ts); shared types in [src/types/index.ts](src/types/index.ts) and re-exported from bingoLogic.
- UI patterns: Tailwind v4 via global import; tokens in [src/index.css](src/index.css) `@theme` (accent/marked/bingo); inline utility classes; `BingoSquare` disables free space and shows ✓ overlay when marked; GameScreen header/back + bingo banner.
- Flow: `startGame` builds/shuffles board; `handleSquareClick` toggles then uses `queueMicrotask` to set winning line, gameState bingo, and modal; `resetGame` returns to start and clears state; `dismissModal` keeps board.
- Dev server & deploy: npm run dev (task npm: dev); pushes to main auto-deploy GitHub Pages.
- Tests: Vitest unit coverage for bingo logic in [src/utils/bingoLogic.test.ts](src/utils/bingoLogic.test.ts); add tests with logic changes.
- Styling guardrails: follow .github/instructions/frontend-design.instructions.md and .github/instructions/tailwind-4.instructions.md; base font system in index.css.
