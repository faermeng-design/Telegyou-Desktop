# Telegyou Desktop 🚀

Кастомный клиент Telegram для ПК (Windows x64) с расширенными возможностями кастомизации и приватности. Создан на базе официального клиента **Telegram Desktop** как десктопная версия мода **[Telegyou для Android](https://github.com/faermeng-design/Telegyou)** — с единым визуальным стилем, экосистемой и фокусом на удобство повседневного общения.

---

## ✨ Особенности десктопной основы

* **Полная изоляция от обычного Telegram:** свой идентификатор приложения, собственный `AppUserModelID` и отдельная папка данных (`%APPDATA%\Telegyou Desktop`), благодаря чему **Telegyou Desktop** работает параллельно с официальным Telegram Desktop без каких-либо конфликтов.
* **Два формата сборки:** стандартная версия (`Telegyou-Desktop-win-x64.zip`) и полностью портативная сборка (`Telegyou-Desktop-Portable-win-x64.zip`), хранящая все данные рядом с `Telegyou.exe`.
* **Отключённый апдейтер tdesktop:** официальное автообновление и отправка краш-репортов на серверы `tdesktop.com` отключены, чтобы клиент никогда не перезаписывался стоковым Telegram.
* **Единая экосистема Telegyou:** база подготовлена для переноса фирменных функций мода (Ghost Mode, сохранение удалённых сообщений и истории правок, серверные бейджи профиля и гибкая кастомизация интерфейса).

---

## 📥 Как скачать и запустить

1. Перейдите в раздел **[Releases](https://github.com/faermeng-design/Telegyou-Desktop/releases/latest)** или откройте последний успешный прогон во вкладке **[Actions](https://github.com/faermeng-design/Telegyou-Desktop/actions)**.
2. Скачайте подходящий архив:
   * **`Telegyou-Desktop-win-x64.zip`** — стандартная версия (хранит профиль в `%APPDATA%\Telegyou Desktop`).
   * **`Telegyou-Desktop-Portable-win-x64.zip`** — портативная версия (хранит все данные внутри своей папки).
3. Распакуйте архив в удобную папку (важно сохранять подпапку `modules\x64\` рядом с `Telegyou.exe`).
4. Запустите **`Telegyou.exe`** и войдите в свой аккаунт Telegram.

> **Важно:** Вы можете запускать **Telegyou Desktop** одновременно с официальным клиентом Telegram Desktop — они полностью независимы друг от друга.

---

## 🛠 Автоматическая сборка (GitHub Actions)

Сборка настроена в `.github/workflows/build.yml` под **Windows x64 (`Release`)**:

* Использует секреты репозитория **`API_ID`** и **`API_HASH`**.
* Автоматически кэширует `ThirdParty` и скомпилированные библиотеки `Libraries\win64` перед компиляцией самого клиента.
* При пуше тега вида `v*` (например, `v1.0.0`) автоматически публикует оба `.zip`-архива в **GitHub Releases**.

---

## 💬 Сообщество и обновления

Следить за новостями разработки, предлагать идеи и скачивать тестовые сборки можно в нашем Telegram:

* **Официальный канал:** https://t.me/telegyoumod
* **Чат сообщества и обсуждений:** https://t.me/+VvfmgwAyxYM4Njcy
* **Android-версия мода:** [faermeng-design/Telegyou](https://github.com/faermeng-design/Telegyou)

---

## 👨‍💻 Команда разработки

* **[faermeng-design](https://github.com/faermeng-design)** — основатель и главный разработчик
* **[daniilaivazyanwww-jpg](https://github.com/daniilaivazyanwww-jpg)** — соавтор и разработчик

---

## ⚠️ Лицензия и дисклеймер

Исходный код распространяется под лицензией **[GNU GPL v3](LICENSE)** (см. также [LEGAL](LEGAL)).
**Telegyou Desktop** является неофициальной модификацией клиента Telegram Desktop и использует открытый API Telegram. Проект не аффилирован с Telegram Messenger Inc.
