# ComfyUI Metadata Reader & Fixer v5.0

[Русский](#русский) · [English](#english)

## Скачать / Download

[**Скачать HTML / Download HTML**](https://raw.githubusercontent.com/Pupokman/ComfyUI-Metadata-Reader/main/ComfyUI-Metadata-Reader-v5.0.html) · [Releases](https://github.com/Pupokman/ComfyUI-Metadata-Reader/releases)

Сохрани HTML и открой в современном браузере. Оба инструмента работают локально в одном файле.

Save the HTML file and open it in a modern browser. Both tools run offline in a single file.

---

## Русский

Локальный ридер метаданных для файлов, созданных в ComfyUI и других генеративных интерфейсах. Работает в браузере без установки, сервера и подключения к интернету.

### Что он извлекает

- положительный и негативный промпты;
- seed, steps, CFG/guidance, sampler, scheduler и denoise;
- размер изображения, FPS и количество кадров;
- checkpoint, UNet, VAE, CLIP, LoRA и другие ресурсы;
- API prompt и полный workflow ComfyUI;
- A1111/Forge-совместимые `parameters`;
- обычные EXIF, XMP и контейнерные теги.

### Форматы

Ридер ищет метаданные в PNG, JPEG, WebP, TIFF, GIF, AVIF/HEIC, SVG/XML, MP4/MOV/M4V/3GP, WebM/MKV, AVI/WAV, MP3, FLAC, OGG/Opus, PDF, JSON, TXT и safetensors.

Для больших медиафайлов читаются начало и конец контейнера, поэтому браузеру не приходится держать в памяти весь видеопоток.

### Исправление метаданных

Открой PNG, WebP или JPEG и нажми **Исправить и скачать**. Для нескольких изображений выбери **Исправить в ZIP**. Можно сохранить имена файлов и добавить отчёт TXT. В таблице доступна отдельная загрузка выбранного изображения через подробный просмотр.

- Старый WebP с общим JSON в EXIF получает отдельные поля `prompt:` и `workflow:`. Нужен VP8X.
- PNG получает текстовые поля перед IDAT. JPEG получает JSON в UserComment в пределах размера APP1 (около 64 КБ).
- Приложение повторно читает результат и сверяет записанные данные. Файлы без подходящих данных пропускаются.
- **В копиях WebP и JPEG EXIF заменяется целиком.** Могут исчезнуть ориентация и данные камеры. Изображение не перекодируется. Сохраняй оригиналы.

### Использование

1. Скачай `ComfyUI-Metadata-Reader-v5.0.html` по ссылке выше.
2. Открой файл в современном браузере.
3. Перетащи файл в большую область загрузки, выбери его вручную или вставь через `Ctrl+V`.
4. Скопируй нужные параметры либо скачай `workflow.json` или полный файл метаданных.

Язык выбирается кнопками **RU / EN**. По умолчанию используется язык браузера; выбранный язык запоминается, когда доступно локальное хранилище.

### Приватность

Файл обрабатывается только в браузере и никуда не отправляется.

### Ограничения

- Если редактор, мессенджер или сайт удалил метаданные, восстановить их по изображению или видео нельзя.
- Кастомные узлы ComfyUI могут хранить параметры нестандартно. Ридер распознаёт распространённые схемы и вложенные subgraph, но не может заранее знать устройство каждого стороннего узла.
- В очень больших файлах метаданные, расположенные только в середине контейнера, могут не попасть в ограниченное сканирование.

---

## English

A local metadata reader for files created with ComfyUI and other generative interfaces. It runs in the browser without installation, a server, or an internet connection.

### What it extracts

- positive and negative prompts;
- seed, steps, CFG/guidance, sampler, scheduler, and denoise;
- image dimensions, FPS, and frame count;
- checkpoints, UNets, VAEs, CLIP models, LoRAs, and other resources;
- the ComfyUI API prompt and full workflow;
- A1111/Forge-compatible `parameters`;
- regular EXIF, XMP, and container tags.

### Formats

The reader searches for metadata in PNG, JPEG, WebP, TIFF, GIF, AVIF/HEIC, SVG/XML, MP4/MOV/M4V/3GP, WebM/MKV, AVI/WAV, MP3, FLAC, OGG/Opus, PDF, JSON, TXT, and safetensors files.

For large media files, it reads the beginning and end of the container instead of loading the entire video stream into browser memory.

### Repair

Open a PNG, WebP or JPEG and choose **Repair & save**. For batches, choose **Repair to ZIP** with optional original filenames and a TXT report. Use the details view to select one file.

- Legacy WebP files with combined JSON get separate `prompt:` and `workflow:` fields. VP8X is required.
- PNG text fields are written before IDAT. JPEG stores JSON in UserComment within the APP1 size limit (about 64 KB).
- The app reads back and checks the rewritten fields. Files without usable data are skipped.
- **WebP and JPEG copies replace the entire EXIF block.** Orientation and camera tags may be lost. Image data is not re-encoded. Keep your originals.

### Usage

1. Download `ComfyUI-Metadata-Reader-v5.0.html` using the link above.
2. Open it in a modern browser.
3. Drop a file onto the large upload area, choose it manually, or paste it with `Ctrl+V`.
4. Copy the settings you need, or download `workflow.json` or the complete metadata file.

Use the **RU / EN** buttons to change the language. The browser language is used by default, and the choice is remembered when local storage is available.

### Privacy

Files are processed entirely in the browser and are never uploaded.

### Limitations

- Metadata removed by an editor, messenger, or website cannot be reconstructed from the image or video itself.
- Custom ComfyUI nodes may store settings in non-standard structures. The reader handles common layouts and nested subgraphs, but it cannot anticipate every third-party node.
- In very large files, metadata stored only in the middle of the container may fall outside the bounded scan.
