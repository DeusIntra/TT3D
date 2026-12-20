# Text-to-3D v8.4 — документация

## Назначение

v8.4 — Colab-блокнот с самостоятельным Python pipeline для генерации четырёх видов персонажа, реконструкции через официальный Pixal3D Multi-View API и последующего rigging через UniRig.

Рабочая среда — Google Colab с GPU Tesla T4. v7.6 остаётся неизменённым эталоном.

## Пользовательские настройки

В пользовательской панели ровно четыре управляющие переменные:

| Переменная | Значения | Назначение |
|---|---|---|
| `NORMALIZATION_MODE` | `standard`, `skip` | Создать исходный Front или использовать существующий |
| `RUN_MODE` | `full`, `images`, `reconstruct`, `rig` | Выбрать объём запуска |
| `STOP_AFTER` | `normalization`, `views`, `reconstruction`, `rigging` | Последний этап запуска |
| `REPLACE_EXISTING` | `True`, `False` | Разрешить безопасную замену артефактов |

В секции персонажа находятся имя, `CHARACTER_PROMPT` и `POSE_PROMPT`. Первый описывает внешность. Второй задаёт позу будущей 3D-модели; стандартная A-pose для turnaround добавляется самим блокнотом.

## Управление запуском (поведение v7.6)

Сохранена модель управления из v7.6:

- `RUN_MODE="full"` — выполнить Front, затем три независимых views; выполнить Pixal3D, если `STOP_AFTER` не раньше `reconstruction`.
- `RUN_MODE="images"` — выполнить только этап изображений. `STOP_AFTER="normalization"` ограничивает запуск Front; `STOP_AFTER="views"` выполняет все четыре вида. Значения `reconstruction` и `rigging` также означают завершение после views, поскольку images-режим не запускает Pixal3D.
- `RUN_MODE="reconstruct"` — пропустить генерацию и запустить Pixal3D по уже подготовленным четырём views. Это прямой режим; как и в v7.6, он запускает реконструкцию независимо от значения `STOP_AFTER`.
- `RUN_MODE="rig"` — отдельный режим rigging без генерации изображений и реконструкции. В v8.4 сам этап UniRig пока отложен и не запускается.

Порядок точек остановки: `normalization → views → reconstruction → rigging`. Для `full` и `images` `STOP_AFTER` задаёт верхнюю границу выполняемых этапов.

**Важно о standard:** в v7.6 `standard` — значение `NORMALIZATION_MODE`, а не `RUN_MODE`. Этот контракт сохранён: `standard` получает исходный Front выбранным backend, создавая его при отсутствии валидного файла или при `REPLACE_EXISTING=True`; иначе использует существующий Front. `skip` использует существующий `front.png` как источник. Поведение standard включено в текущую реализацию управления запуском.

Все четыре пользовательские настройки остаются прежними: `NORMALIZATION_MODE`, `RUN_MODE`, `STOP_AFTER`, `REPLACE_EXISTING`.

## Архитектура

```text
Промпты и настройки
        |
        v
Подготовка Colab GPU
        |
        v
Front
        |
        +--> Left
        +--> Back
        +--> Right
        |
        v
BiRefNet → crop → RGBA validation
        |
        v
Pixal3D Multi-View → GLB
        |
        v
UniRig (экспериментальная интеграция) → rigged GLB
```

Left, Back и Right создаются независимо от одного и того же Front. Канонические изображения хранятся отдельно, поэтому каждый ракурс можно перегенерировать независимо.

## Этап 1 — изображения

Основной backend генерации — NoctQ V4; стандартный Qwen Image 2.1 доступен как альтернативный профиль. Исходный Front получается выбранным режимом нормализации. Три дополнительных вида генерируются из Front. BiRefNet формирует alpha mask, после чего выполняются crop, нормализация и проверки.

Канонические файлы: `front.png`, `views/front.png`, `views/left.png`, `views/back.png`, `views/right.png`.

Проверяются открываемость PNG, RGBA, непустая маска, видимая непрозрачная область персонажа и корректное кадрирование. Contact sheet — только preview; Pixal3D получает четыре отдельных изображения.

## Этап 2 — Pixal3D

Используется официальный репозиторий `TencentARC/Pixal3D` и multi-view Python API. Изображения передаются с camera transforms в порядке Front, Left, Back, Right. GLB экспортируется через O-Voxel и проверяется до публикации.

### T4-совместимость

- PyTorch/CUDA устанавливаются отдельной ячейкой; Pixal3D setup их не обновляет.
- Sparse convolution использует upstream FlexGEMM `dev/all_triton`; CUDA extension и runtime autotune отключены.
- NATTEN использует Flex-FNA без сборки `libnatten`.
- Требуемый Pixal3D sparse `grid_sample_3d` реализован chunked PyTorch fallback без dense voxel volume.
- Чекпойнты загружаются лениво, по одному.
- T4 compatibility включает FP32 residual в shape-flow block, приведение входов Linear к dtype весов и FP32 параметры LayerNorm32.
- FlashAttention 2 для Tesla T4 не используется.

`comfy-kitchen` применяется только как INT8 Linear kernel для NoctQ. Это не ComfyUI runtime и не workflow API.

### Текущий статус и известная ошибка

Последние предоставленные логи показывают:
1. Sparse structure sampling завершается: 12/12.
2. Shape-SLat sampling завершается: 20/20.
3. Ошибка возникает в decoder upsample: sparse tensor с нулевым числом координат поступает в sparse convolution, после чего `max` завершается с `IndexError`.

Текущая точка отказа — decoder upsampling, а не sampler. В блокноте оставлена одна целевая диагностика перед Stage 2: она показывает количество sparse coordinates и форму features на входе/выходе subdivision и перед sparse convolution. Диагностики Block24, установочные отчёты и пост-run memory scans удалены.

Полная реконструкция и GLB пока не считаются проверенными. Успешное завершение sampler не означает успешный экспорт.

## Этап 3 — UniRig

В блокноте есть адаптер официальных inference scripts UniRig: skeleton, skinning, merge и проверка выходного GLB. Для запуска требуется отдельное Python 3.11 окружение. Автоматическая установка окружения и полная интеграция Stage 3 пока не реализованы; этап экспериментальный.

## Файлы и повторные запуски

Результаты сохраняются в Google Drive:

```text
Text_to_3D/
  <CHARACTER_NAME>/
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

Временные файлы, кэши, промежуточные FBX и установочные отчёты находятся в `/content`.

При `REPLACE_EXISTING=False` используются только существующие валидные артефакты. При `True` старый результат архивируется, а новый публикуется после проверки. Исходный `front.orig.png` сохраняется отдельно.

## Статусы

- **Проверено** — этап запускался в Colab на указанной конфигурации и завершился успешно.
- **Реализовано, не проверено** — код есть, успешный runtime не подтверждён.
- **Экспериментально** — адаптер есть, но этап не интегрирован полностью.
- **Запланировано** — реализации нет.

Текущая оценка: Stage 1 реализован; Stage 2 sampling проходит, decoder upsample требует исправления; Stage 3 экспериментальный. Ускорение относительно ComfyUI не заявляется без сравнительных измерений.
