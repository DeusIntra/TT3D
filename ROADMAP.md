# Roadmap — ComfyUI Text-to-3D

## Принципы

- Рабочая основа ComfyUI CLI/API — v7.6.
- Структура пользовательского блокнота — версия 8.
- v7.6 остаётся неизменённым reference; разработка ведётся в отдельной ветке.
- Один workflow соответствует одному атомарному действию пользователя.
- Workflow — статические API JSON; runtime-перестройка графа отсутствует.
- Не объявлять этап рабочим до реального запуска и проверки результата на целевой среде.

## Этап 0. Зафиксировать требования

- [x] Создать отдельную ветку.
- [x] Обновить техническое задание.
- [x] Обновить документацию.
- [x] Создать roadmap.

## Этап 1. Инвентаризация v7.6 и workflow

- [ ] Составить карту работающих функций v7.6: установка ComfyUI, CLI/API, запуск сервера, ожидание, получение outputs, storage, backup и validation.
- [x] Инвентаризировать PixelArtistry workflow и выделить исходный граф реконструкции.
- [x] Выделить статические графы Front, Views, Reconstruction и Rig по зависимостям узлов.
- [x] Проверить границу: генерация изображений и реконструкция — ComfyUI; прежний Python UniRig заменён на ComfyUI-SkinTokens.
- [x] Зафиксировать inputs, outputs и compatibility metadata в `workflows/manifest.json`.

## Этап 2. Создать атомарные workflow

- [x] `workflows/01_front.json` — Front (draft).
- [x] `workflows/02_views.json` — один view за запуск, Front как вход (draft).
- [x] `workflows/03_reconstruction.json` — Hunyuan3D-2mv, four independent LoadImage inputs, untextured GLB (draft).
- [x] `workflows/04_rig.json` — native SkinTokens API graph (draft; rigged GLB output).
- [x] Создать manifest с объявленными inputs, outputs и compatibility metadata.
- [x] Адаптировать официальный ComfyUI HY 3D 2.0 MV graph к API prompt JSON.
- [ ] Проверить API-format JSON и классы узлов через целевой ComfyUI runtime.
- [ ] Провести runtime-тест каждого workflow отдельно.

## Этап 3. Notebook refactor

- [x] Создать новый блокнот v9.1 с верхним пользовательским блоком и сгруппированными сворачиваемыми функциями.
- [x] Добавить Git workflow sync с SHA-256 и manifest.
- [x] Добавить общий runner статических API workflow с заменой только объявленных входов.
- [x] Разместить отдельные ячейки запуска Front, Views, Reconstruction и Rig.
- [x] Добавить REPLACE_EXISTING и архивирование существующих результатов.
- [ ] Сверить поведение нового runner с фактическим v7.6 runtime на Colab.

## Этап 4. Проверка поэтапно на Colab Tesla T4

- [ ] Front: запуск, повторный запуск, REPLACE_EXISTING.
- [ ] Views: Left, Back, Right независимо; повторный запуск одного вида.
- [ ] Reconstruction: Hunyuan3D-2mv получает четыре views и создаёт валидный untextured GLB.
- [ ] Rig: валидный rigged output и сохранность исходной модели.
- [ ] Проверить, что SkinTokens сохраняет skeleton, skin weights, материалы и текстуры в итоговом GLB.
- [ ] Полный сценарий от промпта до rigged 3D.
- [ ] Зафиксировать реальные версии ComfyUI, custom nodes и результаты тестов.

## Текущий статус

Базовая ComfyUI/Pixal3D-ветка влита в main. В `feature/hunyuan3d-comfyui` реконструкция заменена на нативный Hunyuan3D-2mv; текстурирование в этом workflow отсутствует, результат — untextured GLB. Адаптация официального ComfyUI workflow и обновлённый блокнот v9.2 созданы, но runtime-тесты на Colab/T4 ещё не выполнялись. Rig draft на базе SkinTokens выдаёт GLB напрямую, его runtime-тест также ожидает проверки.
