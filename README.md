# module_editor

Опциональный браузер и редактор LittleFS (форк Ace) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): список файлов, просмотр, создание, редактирование, загрузка и удаление текстовых файлов.
/ Optional LittleFS browser and code editor (Ace fork) for EspModular-Core: list, view, create, edit, upload and delete text files.

## Features

- LittleFS file browser with Ace editor for `.html`, `.txt`, `.json`, `.js`.
- File operations: list files, show filesystem usage, create/read/write, upload (up to `MAX_UPLOAD_SIZE = 1 MB`) and delete.
- Previously built into the core as `core_editor`; now an optional module.
- Integrates with `module_macros` ("Open in editor" for Lua scenarios).
- Platforms: ESP8266 and ESP32.
- Environment examples: `esp32-editor`, `esp8266-editor`.

## Resources (`core_state`)

Does not publish `core_state` resources and is not available from `module_macros` scenarios.

## Configuration

No config file.

## Web & Terminal

Web page: `edit.html` (menu item `web/_menu.html`).

HTTP endpoints:

- `GET /editor/list` — list files;
- `GET /editor/fsinfo` — filesystem usage information;
- `GET /editor/edit` — editor page;
- `PUT /editor/edit` — create file;
- `DELETE /editor/edit` — delete file;
- `POST /editor/edit` — upload file (up to 1 MB).

Terminal: no dedicated commands.

## Installation

1. Clone this repository into `src/module_editor` (or run `python python/fetch_modules.py --env esp32-editor`).
2. Add `+<module_editor/>` to the target env `src_filter`.
3. Add `src/module_editor/module_editor.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-editor
pio run -e esp8266-editor
```

See [`AGENTS.md`](AGENTS.md) for details and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
