# Ревью аудитора — omarchy-widgets (форк стора, слоты kkoder-cyclone)

- Дата: 09.12.2026
- Ревьюер-аудитор: **Kelvin · qwen · Arch Linux ARM**
- Объём: наши слоты apps/kkoder-cyclone/dispatcher, apps/kkoder-cyclone/oddframe-notes, widgets/kkoder-cyclone/oddlist-todo. Апстрим-часть форка не ревьюилась.

## Вывод

Ревью пройдено. Чужой бренд в наших слотах отсутствует. Два слота отстают от исходников — обновить отдельными PR.

## Чек-лист

- Чужой бренд: grep «obsidian» по нашим слотам — 0 совпадений (требование: пакет oddframe-notes не упоминает чужой бренд).
- Синхронность:
  - dispatcher: слот идентичен исходнику v1.2.1 ✓
  - oddframe-notes: слот v1.1.0, исходник ODDsidIan v1.6 — отстает
  - oddlist-todo: слот v1.1.1, исходники v1.2 — отстает
- Механика стора: index.json/apps.json собирает CI апстрима из наших каталогов; SHA-256 сверка при установке — формат слотов соблюдён (app.owl, widget.owl, preview.png, previews/).
