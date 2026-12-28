# BloodSnake Trailer 3D

Исходники фильмов BloodSnake для движка [Bloodshot](https://github.com/anomalyco/bloodshot) 0.1.1
(Blood `0.0.23`). Здесь нет ядра движка: Bloodshot скачивается отдельно скриптом установки
в gitignored-папку `.bloodshot/`.

## Фильмы

| Файл | Что это | Длительность | Звук |
|---|---|---|---|
| `src/examples/flagship/bloodsnake_trailer.blood` | 2D-трейлер в CGA-палитре: сетка, змейка, HUD, титры, финальная карточка | 15 с, 900 кадров @ 60 fps, 1920×1080 | чиптюн + SFX |
| `src/examples/flagship/bloodsnake_transition_3d.blood` | Отдельный 3D-прототип перехода: 2D→3D, наклон камеры, объём | 3 с, 180 кадров @ 60 fps | тишина |
| `src/examples/flagship/bloodsnake_trailer_3d.blood` | Полный трейлер: 2D-начало → наклон в 3D-диораму → 3D-геймплей → 2D-титры и карточка | 15 с, 900 кадров @ 60 fps, 1920×1080 | чиптюн + SFX |

Все фильмы детерминированы (`t_ns -> кадр`), рисуются только средствами Bloodshot/Blood,
без внешних ассетов и без генерации изображений другими моделями. Звук синтезируется
кодом фильма (`audio.Score`, `audio.sfx.Track`, `MixGraph`).

## Требования

- macOS 15+ на Apple Silicon (основная проверенная платформа для `Scene3D`/MetalRT);
  на Linux x86-64 движок тоже поддерживается, но рендер проверялся на macOS.
- Xcode Command Line Tools с поддержкой C23 `#embed` (для движка Bloodshot).
- `git`, сеть для скачивания Bloodshot и toolchain Blood `0.0.23`.
- `ffmpeg` и `ffprobe` для экспорта MP4 (`--backend ffmpeg`) и проверки результата.

Скрипт `scripts/setup` сам скачивает нужную версию Bloodshot и запускает штатный
`./scripts/bloodshot setup`: компилятор Blood, стандартную библиотеку и 15 workspace-пакетов
из зафиксированного снапшота. Глобальный Blood не меняется.

## Установка окружения

```sh
./scripts/setup
```

Что происходит:

1. Клонируется Bloodshot тега `v0.1.1` (`ff7732d`) в `.bloodshot/` (папка в `.gitignore`).
2. Внутри `.bloodshot/` выполняется `./scripts/bloodshot setup` — установка Blood `0.0.23`
   и пакетов в `.bloodshot/.toolchain/` и `.bloodshot/pkg/`.
3. Исходники фильмов из `src/examples/flagship/bloodsnake_*.blood` копируются в
   `.bloodshot/src/examples/flagship/`.
4. В корне проекта создаётся симлинк `target -> .bloodshot/target`, чтобы готовые файлы
   было удобно искать в `target/` этого репозитория.

Повторный `./scripts/setup` идемпотентен. Для чистой переустановки удалите `.bloodshot/`
и `target` и запустите setup снова. Чтобы проверить другую версию движка, задайте
`BLOODSHOT_REPO` и `BLOODSHOT_REF` (по умолчанию официальный репозиторий и `v0.1.1`).

## Как работать

Все команды движка запускаются через обёртку `./scripts/film` — она перед каждым запуском
синхронизирует ваши файлы из `src/examples/flagship/` в `.bloodshot/src/examples/flagship/`:

```sh
./scripts/film list
./scripts/film verify bloodsnake_trailer
./scripts/film verify bloodsnake_transition_3d
./scripts/film verify bloodsnake_trailer_3d
```

Редактируйте только файлы в `src/examples/flagship/` этого репозитория. Файлы внутри
`.bloodshot/` — это временная копия движка и ваших фильмов, она перезаписывается.

### Проверка и кадры

```sh
# CPU-проверка сцены (должна быть CLEAN)
./scripts/film verify bloodsnake_trailer_3d

# Один кадр 960×540 (быстро, удобно для просмотра деталей)
./scripts/film frame bloodsnake_trailer_3d f282 target/frame-282.png

# Несколько кадров одним прогоном (после verify, бинарь лежит в .bloodshot/target/)
./scripts/film verify bloodsnake_trailer_3d
./.bloodshot/target/bloodsnake_trailer_3d --size 960x540 --scale 1 --stills target/stills --at f0,f282,f402,f446,f540,f720

# Быстрый просмотр параметров
./scripts/film params bloodsnake_trailer_3d
./scripts/film params bloodsnake_trailer_3d --json
```

### Рендер

```sh
# Полный трейлер 15 с: 1920×1080, 60 fps, со звуком
./scripts/film render bloodsnake_trailer_3d target/bloodsnake-trailer-3d.mp4 --backend ffmpeg

# 2D-трейлер 15 с
./scripts/film render bloodsnake_trailer target/bloodsnake-trailer.mp4 --backend ffmpeg

# 3D-прототип: превью 640×360 и финал 1920×1080
./scripts/film render bloodsnake_transition_3d target/bloodsnake-transition-3d-preview.mp4 --size 640x360 --scale 1 --fps 60 --backend ffmpeg
./scripts/film render bloodsnake_transition_3d target/bloodsnake-transition-3d.mp4 --backend ffmpeg
```

Готовые MP4/WAV лежат в `target/` (это симлинк на `.bloodshot/target/`) и не коммитятся.

### QA и проверка результата

```sh
# Декодирование
ffmpeg -v error -i target/bloodsnake-trailer-3d.mp4 -f null -

# Метаданные
ffprobe -v error -count_frames -show_entries stream=codec_name,codec_type,width,height,avg_frame_rate,nb_read_frames,duration -of json target/bloodsnake-trailer-3d.mp4

# Аудио-QA (исходный WAV генерируется при сборке фильма)
./scripts/film qa --audio target/bloodsnake_trailer_3d.wav --json
```

Для picture-QA нужно декодировать MP4 в PNG-последовательность и передать её в
`qa --frames <dir> --fps 60 --strict-small-patch --flicker --json`.

Полный внутренний гейт Bloodshot (линтеры, DAG, тесты движка) можно запустить как
`./scripts/film check`; это проверка всего движка, а не только фильмов.

## Что внутри фильмов

- **Палитра:** CGA — чёрный `#000000`, циан `#55FFFF`, маджента `#FF55FF`, белый `#FFFFFF`.
  Сетка — маджента (как в игре), рамка — циан.
- **Поле:** 22×12 клеток по 32 pt, начало `(128, 92)` на холсте 960×540 pt.
- **Змейка:** маршрут по клеткам, тик 130 мс, ход 90 мс, рост 200 мс; подборы на 3.26 с,
  5.73 с и 7.42 с; выход на 9.0 с; титры на 9.85 с; финальная карточка с 12.0 с.
- **Звук:** 4 такта D-minor чиптюна (BPM 115.38, 16-я = 130 мс, синхронно с тиком змеи),
  интро/титр/финальные аккорды + синтезированные SFX (сетка, тики, подборы, выход, riser/impact).
  Мастерится один раз через `bloodshot.MixGraph` (цель −16.5 LUFS / −1.6 dBTP).
- **3D-сцена (`Scene3D`, `Mesh3D`, `Camera3D`, `Trace3D`):**
  - камера начинает строго сверху (плоскость `Y=0` проецируется 1:1 в 960×540 pt) и за
    2 с наклоняется до 45° (Bezier easing), слегка наезжая;
  - сегменты змеи и еда одновременно растут по высоте (до 0.26/0.30 ед. у змеи и 0.22/0.148 у еды)
    и переходят от плоской печати `print_color` к освещённому диэлектрику;
  - сетка остаётся плоскими квадами на полу, без толщины;
  - тело змеи — непрерывная вытянутая лента из боксов по маршруту (повторяет силуэт 2D-версии
    и не даёт вырезов на сгибах);
  - наклон идёт в окне `4.7–6.7 с`, далее 3D-геймплей до `9.0 с`, затем растворение в чёрный
    до `9.55 с` и 2D-титры/карточка;
  - плоские цвета 3D-сцены проходят через обязательный AgX движка, поэтому в плоской фазе
    используются ближайшие достижимые оттенки, совпадающие с 2D-палитрой на стыке `f281/f282`.

## Структура репозитория

```text
.
├── src/examples/flagship/
│   ├── bloodsnake_trailer.blood          # 2D-трейлер
│   ├── bloodsnake_transition_3d.blood    # 3D-прототип 3 с
│   └── bloodsnake_trailer_3d.blood       # полный трейлер 15 с
├── scripts/
│   ├── setup                             # установка Bloodshot v0.1.1 и toolchain
│   └── film                              # запуск команд Bloodshot для этих фильмов
├── THIRD-PARTY-NOTICES.md                # MIT-атрибуция Bloodshot
└── README.md
```

## Лицензии

Bloodshot — MIT, © 2026 Anomaly (<https://github.com/anomalyco/bloodshot>), в репозиторий
не входит и скачивается скриптом setup. Подробнее — в `THIRD-PARTY-NOTICES.md`.
