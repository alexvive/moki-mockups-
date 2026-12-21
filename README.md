# MOKI® — Mockups in a Minute

## Главные файлы
- **MOKI Mockups in a Minute.html** — мокапная (полностью автономная, одна страница).
- **index.html** — байт-в-байт копия для деплоя: GitHub Pages / Netlify отдают её по корневому адресу. Правишь мокапную — пересоздай копию.

## Структура
- `MOKI_gold/` — золотые исходники (gold_01..05), добущенные версии (`*_boost.png`) и сравнения «до/после» (`*_boost_compare.png`). 02/03 — золочёный багет, 04/05 — светлое дерево (блеск волокон), 01 — чашка.
- `pro_preview/` — скриншоты проверки PRO-режима и рамок после добуста.
- `MOKI_PRO_gate_spec.docx / .pdf` — спецификация PRO-гейта.
- `MOKI_BlueSilk_*.png` — печать/эмблема бренда.
- `gold_damask_*.png` — золотой дамаск (пайплайн v1→v3).

## PRO-режим
- Секция «Устройства» бесплатна, остальные открываются ключевым словом (по умолчанию **Perfect**, регистр/пробелы не важны).
- Ключевое слово меняется в `scripts/add_pro_mode.py`, параметр `KEYWORD`; в файл оно кладётся спрятанным (rot+1) — открытым текстом не светится.
- Статус хранится в localStorage (`moki_pro`), кнопка PRO 🔒/PRO ✓ выключает с подтверждением.

## Пайплайн пересборки (scripts/)
1. `apply_renames.py` — чистая база `scripts/moki_before_renames.html` → переименования устройств/категорий → `MOKI Mockups in a Minute.html`
2. `add_pro_mode.py` — вставка PRO-режима
3. `save_gold_images.py` → `gold_boost_0405.py` → `embed_gold_boost.py` — извлечение/добуст/встраивание золота

## Деплой (GitHub + Netlify)
1. Залить в репозиторий `index.html` (этого достаточно — страница автономная).
2. Netlify: New site → Import from Git → publish directory «.» (или просто перетащить файл в Netlify Drop).
3. Имя страницы задаётся `<title>` — уже «MOKI® — Mockups in a Minute».
