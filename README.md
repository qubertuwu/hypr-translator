<div align="center">

<img src="assets/banner.svg" width="100%" alt="hypr-translator">

<br>

![QML](https://img.shields.io/badge/QML-Quickshell-41CD52?style=for-the-badge&logo=qt&logoColor=white&labelColor=0d0b1a)
![Hyprland](https://img.shields.io/badge/Hyprland-Wayland-58E1FF?style=for-the-badge&logo=wayland&logoColor=white&labelColor=0d0b1a)
![Tesseract](https://img.shields.io/badge/OCR-Tesseract_eng%2Brus-5A8F00?style=for-the-badge&labelColor=0d0b1a)
![License](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge&labelColor=0d0b1a)

**Переводчик текста и экрана для Hyprland + Quickshell: выделил → `Super + T` → перевёл. С IT-глоссарием, чтобы `race condition` не становился «состоянием расы».**

[Возможности](#-возможности) · [Установка](#-установка) · [Горячие клавиши](#-горячие-клавиши) · [FAQ](#-faq)

</div>

---

## ✨ Возможности

| | |
|---|---|
| ⌨️ **`Super + T`** | Перевод выделенного текста: работает в браузере, IDE, Telegram, терминале — где угодно, где можно выделить мышью |
| 📷 **`Super + Shift + T`** | Google Lens на минималках: обвёл область экрана — Tesseract распознал, переводчик перевёл |
| 💻 **IT-режим** | База из 100+ терминов + постпроцессор: `boilerplate` → «шаблонный код», `deprecated` → «устарело», `thread pool` → «пул потоков» |
| 🌐 **Авто-направление** | Текст с кириллицей переводится на английский, латиница — на русский. Языки можно поменять в один клик |
| 🔤 **OCR eng + rus** | Двуязычное распознавание без мусора, с апскейлом ×2 для мелких шрифтов в UI |
| 🪟 **Любая раскладка** | Бинды дублируются кириллическими клавишами (`Super + Е`) |
| 🎨 **Нативный вид** | Popup в стиле Quickshell/Material: копирование, вставка из буфера и primary selection, debounce-перевод на лету |

## ⚙️ Как это работает

```
Super + T ─────────► popup читает primary selection (wl-paste)
                     └─► Google Translate (clients5) ─► IT-глоссарий ─► перевод

Super + Shift + T ─► slurp (выделение) ─► grim (скриншот)
                     └─► ImageMagick ×2 ─► tesseract -l eng+rus
                         └─► текст в буфер ─► popup с переводом
```

Окно переводчика — `PanelWindow` Quickshell (Wayland layer-shell, оверлей на активном мониторе). Перевод идёт через публичный endpoint `clients5.google.com/translate_a/t`, ключи API не нужны. OCR-скрипт кладёт распознанный текст в `wl-copy` (обычный буфер + primary) и открывает popup через IPC.

## 🚀 Установка

**Требуется:** Hyprland, Quickshell с конфигом `end4-pC` (например, [qubert-shell](https://github.com/qubertuwu/qubert-shell)).

```bash
curl -sSL https://raw.githubusercontent.com/qubertuwu/hypr-translator/main/install.sh | bash
```

Или вручную:

```bash
git clone https://github.com/qubertuwu/hypr-translator.git
cd hypr-translator
./install.sh
```

Установщик сам поставит зависимости, скачает модели `eng` и `rus` в `~/.local/share/tessdata`, скопирует модуль в `~/.config/quickshell/end4-pC/modules/ii/translator`, добавит бинды в `keybinds.lua` (или `hyprland.conf`) и выполнит `hyprctl reload`.

### Зависимости вручную

| Дистрибутив | Команда |
|---|---|
| **Arch / CachyOS / Manjaro** | `sudo pacman -S tesseract tesseract-data-eng tesseract-data-rus grim slurp imagemagick wl-clipboard` |
| **Ubuntu / Debian / Mint** | `sudo apt install tesseract-ocr tesseract-ocr-eng tesseract-ocr-rus grim slurp imagemagick wl-clipboard` |
| **Fedora** | `sudo dnf install tesseract tesseract-langpack-eng tesseract-langpack-rus grim slurp ImageMagick wl-clipboard` |

## ⌨️ Горячие клавиши

| Комбинация | Действие |
|---|---|
| **`Super + T`** | Открыть переводчик с выделенным текстом |
| **`Super + Shift + T`** | Выделить область экрана и перевести распознанный текст |
| **`Esc`** | Закрыть окно |

Бинды создаются в двух вариантах — латиницей и кириллицей (`SUPER + T` и `SUPER + Е`).

## 💻 IT-глоссарий

Режим включён по умолчанию (чип **IT** в окне переводчика). Примеры исправлений:

| Машинный перевод | После глоссария |
|---|---|
| boilerplate | шаблонный код (бойлерплейт) |
| deprecated | устарело / не рекомендуется |
| race condition | состояние гонки |
| thread pool | пул потоков |
| out of the box | из коробки |
| stack trace | трассировка стека |

Полный список — `modules/translator/TechGlossary.js` (100+ терминов: `PR`, `MR`, `LGTM`, `WIP`, `middleware`, `payload`, `deadlock`, `handler`, `refactoring` и другие).

## 📂 Структура

```
hypr-translator/
├── install.sh                              # установщик: зависимости, модели, бинды
├── modules/translator/
│   ├── GoogleTranslatorPopup.qml           # окно переводчика (Quickshell)
│   └── TechGlossary.js                     # IT-глоссарий и постпроцессор
└── scripts/
    └── ocr_translate_region.sh             # OCR: slurp + grim + tesseract
```

## ❓ FAQ

<details>
<summary><b>`Super + T` не срабатывает</b></summary>

Проверьте, что бинды реально добавились: `grep -n translator ~/.config/hypr/hyprland/keybinds.lua` (или `hyprland.conf`). Затем `hyprctl reload`. Конфликт с существующим биндом на `SUPER + T` нужно убрать вручную.
</details>

<details>
<summary><b>OCR не распознаёт текст</b></summary>

Убедитесь, что модели на месте: `ls ~/.local/share/tessdata` — там должны быть `eng.traineddata` и `rus.traineddata`. Мелкий шрифт распознаётся лучше после увеличения области; скрипт уже делает апскейл ×2.
</details>

<details>
<summary><b>У меня другой конфиг Quickshell</b></summary>

Модуль написан под `end4-pC`. В `install.sh` и `scripts/ocr_translate_region.sh` замените имя конфига (`qs -c end4-pC`) и путь установки модуля на свой.
</details>

<details>
<summary><b>Работает без интернета?</b></summary>

Нет: OCR работает локально, а перевод идёт через Google. Без сети popup покажет ошибку соединения.
</details>

## 📄 Лицензия

MIT © 2026 [qubertuwu](https://github.com/qubertuwu)

---

<div align="center">

[Telegram](https://t.me/whitelistGh0st) · [GitHub](https://github.com/qubertuwu) · [Все проекты](https://github.com/qubertuwu?tab=repositories)

</div>
