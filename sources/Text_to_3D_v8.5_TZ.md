# Техническое задание — Text-to-3D v8.5

## 1. Цель

Развивать существующий Colab-блокнот v8.5 как прозрачный standalone Python pipeline:
1. получение Front и трёх независимых ракурсов;
2. удаление фона и подготовка канонических RGBA;
3. реконструкция через официальный Pixal3D Multi-View Python API;
4. последующий rigging через UniRig.

v7.6 остаётся неизменённым reference. Основная разработка ведётся в существующем файле v8.5.

## 2. Ограничения

- Google Colab с CUDA GPU; целевая конфигурация — Tesla T4 (SM75, 16 GB).
- В runtime отсутствуют ComfyUI server/API/CLI, workflow runner и custom nodes.
- `comfy-kitchen` используется только как INT8 Linear backend NoctQ.
- Не менять sampling, precision, resolution и quality parameters без подтверждения по логам.
- Не менять PyTorch/CUDA в установке Pixal3D.
- Не использовать FlashAttention 2 на T4.
- Не считать статическую проверку доказательством успешного GPU-инференса.
- Не заявлять ускорение без сопоставимых замеров.

## 3. Пользовательские настройки

В пользовательской панели ровно четыре управляющие переменные:
- `NORMALIZATION_MODE` — `standard` или `skip`.
- `RUN_MODE` — `full`, `images`, `reconstruct` или `rig`.
- `STOP_AFTER` — `normalization`, `views`, `reconstruction` или `rigging`.
- `REPLACE_EXISTING` — безопасное использование/замена существующих результатов.

Имя персонажа, `CHARACTER_PROMPT` и `POSE_PROMPT` — содержимое проекта, а не дополнительные режимы. `POSE_PROMPT` описывает будущую позу модели; turnaround использует стандартную A-pose.

## Управление запуском (поведение v7.6)

Сохранена модель управления из v7.6:

- `RUN_MODE="full"` — выполнить Front, затем три независимых views; выполнить Pixal3D, если `STOP_AFTER` не раньше `reconstruction`.
- `RUN_MODE="images"` — выполнить только этап изображений. `STOP_AFTER="normalization"` ограничивает запуск Front; `STOP_AFTER="views"` выполняет все четыре вида. Значения `reconstruction` и `rigging` также означают завершение после views, поскольку images-режим не запускает Pixal3D.
- `RUN_MODE="reconstruct"` — пропустить генерацию и запустить Pixal3D по уже подготовленным четырём views. Это прямой режим; как и в v7.6, он запускает реконструкцию независимо от значения `STOP_AFTER`.
- `RUN_MODE="rig"` — отдельный режим rigging без генерации изображений и реконструкции. В v8.5 сам этап UniRig пока отложен и не запускается.

Порядок точек остановки: `normalization → views → reconstruction → rigging`. Для `full` и `images` `STOP_AFTER` задаёт верхнюю границу выполняемых этапов.

**Важно о standard:** в v7.6 `standard` — значение `NORMALIZATION_MODE`, а не `RUN_MODE`. Этот контракт сохранён: `standard` получает исходный Front выбранным backend, создавая его при отсутствии валидного файла или при `REPLACE_EXISTING=True`; иначе использует существующий Front. `skip` использует существующий `front.png` как источник. Поведение standard включено в текущую реализацию управления запуском.

Все четыре пользовательские настройки остаются прежними: `NORMALIZATION_MODE`, `RUN_MODE`, `STOP_AFTER`, `REPLACE_EXISTING`.

## 4. Этап 1 — изображения

Основной backend — NoctQ V4; Qwen Image 2.1 — альтернативный backend. Front получается выбранным режимом нормализации. Left, Back и Right генерируются независимо от одного и того же Front.

BiRefNet удаляет фон. Затем выполняются crop, RGBA conversion и проверки:
- PNG открывается после сохранения;
- alpha не пустой и не полностью прозрачный;
- персонаж видим, фон прозрачен;
- маска имеет правильную полярность;
- bbox находится в кадре;
- размеры и кадрирование согласованы.

Канонические результаты: `front.png`, `views/front.png`, `views/left.png`, `views/back.png`, `views/right.png`.

Индивидуальный запуск каждого дополнительного вида сохраняется. Замена Front архивирует предыдущий набор зависимых views; независимая замена бокового вида архивирует только соответствующий PNG.

## 5. Этап 2 — Pixal3D

Используется официальный `TencentARC/Pixal3D` multi-view Python API. Четыре RGBA-изображения подаются с согласованными camera transforms в порядке Front, Left, Back, Right.

### T4 backend

- PyTorch/CUDA задаются отдельной ячейкой.
- CuMesh, O-Voxel и DRTK устанавливаются совместимыми wheels.
- FlexGEMM берётся из `dev/all_triton`; `FLEX_GEMM_BUILD_CUDA=0`, `FLEX_GEMM_USE_AUTOTUNE_RUNTIME=0`.
- NATTEN использует Flex-FNA без сборки CUDA-библиотеки.
- Отсутствующий sparse `grid_sample_3d` предоставляется chunked PyTorch fallback без dense voxel volume.
- Чекпойнты загружаются лениво.
- T4 compatibility: FP32 residual в shape-flow block, dtype bridge для Linear, FP32 affine параметры LayerNorm32.
- Веса загружаются после smoke tests backend.

### Текущая ошибка

Последний runtime-прогон (2026-12-22) изменил картину отказа:

- Sparse-structure sampling завершился: 12/12.
- Shape SLat sampling завершился: 20/20.
- Sparse decoder успешно завершил upsampling до 583,225 координат. Внутренние decoder probe показывали стабильную RAM; прежняя гипотеза о пустом sparse tensor больше не подтверждается последним прогоном.
- HR shape SLat sampling завершился: 20/20.
- После `TEXTURE CONDITION / AFTER` RSS процесса вырос примерно с 7,238 MiB до 11,002 MiB, а доступная системная RAM снизилась до 1,308 MiB. VRAM оставалась около 0.11 GiB. После последнего среза Colab завершил сессию из-за исчерпания RAM.
- DINO feature extractor завершил работу без сопоставимого роста host RAM.
- Hook для `tex_slat_sampler.sample` сообщил об установке, но маркеры входа/выхода sampler в логе отсутствуют. Точная точка выделения памяти пока не установлена: подготовка данных до sampler либо вызов через путь, обходящий обёрнутый метод.

Диагностика `pixal3d-block29-overflow-probe-v85` остаётся исторической проверкой предыдущей проблемы с Inf. Последний прогон не сообщает о повторении этой ошибки. Диагностика sparse decoder также остаётся временной и подтверждает успешный upsampling в последнем прогоне.

Следующий шаг — отдельно перехватить подготовку texture-SLat, создание noise SparseTensor и фактический вызов `tex_slat_sampler.sample`, чтобы локализовать резкий рост RAM. Исправление пока не выбирается.

Sampling parameters, precision, resolution, camera transforms и mesh/texture settings сохраняются без изменений. Предупреждения DeprecationWarning и SyntaxWarning не являются причиной текущего отказа.

GLB публикуется только после проверки magic header, размера, открываемости, наличия геометрии и конечных координат вершин.

## 6. Этап 3 — UniRig

Адаптер использует официальные inference scripts UniRig для skeleton, skinning и merge. Требуется отдельное Python 3.11 окружение. Автоматическая установка этого окружения и полная интеграция Stage 3 пока не реализованы. Статус — экспериментальный.

Каждый этап проверяет созданный файл, его размер и открываемость; exit code shell-процесса недостаточен. Проверка commit должна возвращать фактический HEAD после checkout.

## 7. Файлы и замена

Google Drive:

```text
Text_to_3D/<CHARACTER_NAME>/
  prompts/character.txt
  prompts/pose.txt
  front.png
  front.orig.png
  views/front.png
  views/left.png
  views/back.png
  views/right.png
  3d/<CHARACTER_NAME>.glb
  3d/<CHARACTER_NAME>_rigged.glb
  backups/
```

Временные файлы, кэши, установочные отчёты и промежуточные FBX хранятся в `/content`.

`REPLACE_EXISTING=False`: использовать валидные существующие артефакты.
`REPLACE_EXISTING=True`: создать и проверить новый файл, архивировать старый, опубликовать новый. `front.orig.png` сохраняется.

## 8. Диагностика

Обычный вывод содержит начало/завершение этапа, длительность, предупреждения и ошибки. Подробная диагностика добавляется только для текущей непроходящей операции и удаляется после подтверждения исправления.

Ошибки не подавляются; пустой результат не считается успешным. Постоянные GPU/RAM scans и диагностика уже пройденных участков в рабочем блокноте отсутствуют.

## 8.1. Восстановление RAM после ошибки

Добавлена `run_stage_with_ram_recovery()`, через которую выполняются этапы `timed_stage()`. При исключении сохраняется текст исходного traceback, очищаются локальные ссылки в кадрах traceback, запускается `gc.collect()` и, при доступности glibc, вызывается `malloc_trim(0)`.

Первый пользовательский замер после внедрения: занятая RAM около 4.5 GiB вместо прежних 7 GiB. Функция не меняет вычисления успешного этапа. Статус задачи: выполнена; эффективность освобождения памяти после разных типов ошибок продолжает наблюдаться. Приоритет снижен.

## 9. Критерии готовности

- [ ] v7.6 не изменён.
- [ ] Нет ComfyUI runtime/API/CLI/workflow runner/custom nodes.
- [ ] В пользовательских настройках ровно четыре управляющие переменные.
- [ ] Front и три независимых view создаются и проходят RGBA validation.
- [ ] Повторный запуск и безопасная замена работают.
- [ ] Pixal3D backend проходит CUDA smoke tests на T4.
- [ ] Decoder upsample завершается без пустого sparse tensor.
- [ ] GLB экспортируется и проходит проверку.
- [ ] UniRig получает отдельное Python 3.11 окружение; skeleton/skin/merge проходят, rigged GLB валидируется.
- [ ] Статусы и производительность описаны по фактическим логам.

## 10. Статусы

- **Проверено** — реально запускалось на указанной конфигурации и завершилось успешно.
- **Реализовано, не проверено** — код есть, успешный runtime не подтверждён.
- **Экспериментально** — адаптер есть, но этап не интегрирован полностью.
- **Запланировано** — реализации нет.

Текущий статус: Stage 1 реализован; Stage 2 sparse sampling и decoder upsample завершились в последнем T4-прогоне, но host-RAM исчерпывается после texture condition до подтверждённого входа в texture sampler; Stage 3 экспериментальный. Полный pipeline не считается проверенным.
