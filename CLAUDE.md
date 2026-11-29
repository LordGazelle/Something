@AGENTS.md
@docs/PROJECT_CONTEXT.md

## Специфічно для Claude Code
- На старті сесії: повний контекст проєкту вже імпортовано вище (`docs/PROJECT_CONTEXT.md`). Далі прочитай `docs/STATUS.md`.
- Для нового спела в прототипі Warlocks використовуй скіл `.claude/skills/add-spell`.
- Для оцінки ідей ігор використовуй скіл `.claude/skills/analyze-game-idea`.
- Великі дослідження (пошук по коду, веб) роби в субагентах, щоб не засмічувати основний контекст.
- Перед `/compact` або в кінці сесії онови `docs/STATUS.md`. Якщо змінились ключові рішення, онови й `docs/PROJECT_CONTEXT.md`.
