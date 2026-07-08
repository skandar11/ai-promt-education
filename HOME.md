# HOME — карта базы

Семантическая навигация. Не читай всё подряд — заходи по нужной двери.

## Начало

- [status.md](status.md) — **горячее состояние**. Что сделано, что дальше,
  прогресс концептов. С этого файла начинается каждая сессия: свежий агент
  читает его «холодным» и понимает, где мы.

## Концепты

- [concepts/](concepts/) — зона «что для меня истинно сейчас» (canon). Пока
  пусто: концепты пишутся по ходу курса, **твоими** словами, через навык
  capture-concept. Порядок и темы — в [concepts/README.md](concepts/README.md).

## Журнал

- [journal/](journal/) — append-only летопись сессий: что делали, что понял, что
  дальше. Чтобы следующая сессия видела прошлое. Формат — в
  [journal/README.md](journal/README.md).

## Уроки

- [lessons/](lessons/) — правила про работу с ИИ, которые ты вынес сам. Формат
  «триггер → правило → почему» — в [lessons/README.md](lessons/README.md).

## Глоссарий

- [glossary.md](glossary.md) — термины курса твоими словами, по одной строке.

## Скиллы (навыки агента)

- `.claude/skills/extract-semantics/` — вынуть твою семантику из
  Telegram-экспорта в `private/semantics.md`.
- `.claude/skills/capture-concept/` — записать концепт твоим идиомом в
  `concepts/`.
- `.claude/skills/record-session/` — протокол завершения сессии: обновить
  `status.md` и `journal/`.

## Приватная зона

- [private/](private/) — **локально, не в git** (кроме README). Telegram-экспорт
  и `private/semantics.md`. См. [private/README.md](private/README.md).
