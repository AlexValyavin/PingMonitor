# PingMonitor 🟢🔴📊

[![Platform](https://img.shields.io/badge/platform-Windows-blue)](https://github.com/AlexValyavin/PingMonitor)
[![.NET](https://img.shields.io/badge/.NET-4.7.2-purple)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Non--commercial-orange)](LICENSE)

**Компактный инструмент для мониторинга доступности сетевых узлов.**  
Одно окно вместо множества `cmd ping -t`. Цветовая индикация, живые графики, звуковые уведомления.

**[Скачать PingMonitor 1.0.1 для Windows (ZIP)](https://github.com/AlexValyavin/PingMonitor/releases/download/v1.0.1/PingMonitor-1.0.1.zip)** · [Описание выпуска и контрольная сумма](https://github.com/AlexValyavin/PingMonitor/releases/tag/v1.0.1)

Распакуйте архив в отдельную папку и запустите `PingMonitor.exe`.
Установка не нужна. Требуется .NET Framework 4.7.2 или новее.
Бесплатно для [некоммерческого использования](LICENSE).

![main-dark](screenshots/main-dark.png)

---

## Возможности

- **Цветовые карточки** — статус читается с одного взгляда:
  - 🟢 Зелёный — связь стабильна
  - 🟠 Оранжевый — потери пакетов или высокий пинг
  - 🔴 Красный — узел недоступен (Timeout)
- **Живые графики** — история задержек прямо на плитке узла
- **Логирование** — запись событий (Up/Down), статистика потерь
- **Звуковые уведомления** — настраиваемый звук при потере связи или высоком пинге
- **Шаблоны быстрого ввода** — маски вида `192.168.1.*` или `*.corp.local`
- **Период статистики** — 10 мин / 30 мин / 1ч / 3ч / 6ч / с начала запуска (ПКМ по плитке)
- **Поиск по узлам** — фильтрация плиток по IP или алиасу (🔍)
- **Тёмная и светлая темы** — переключение в настройках
- **Русский / English** — переключение языка интерфейса
- **Автозапуск с Windows** — опция в настройках
- **Drag & Drop** — перетаскивание плиток для изменения порядка
- **Контекстное меню** — журнал, Ping -t, Trace Route, копировать адрес

![main-light](screenshots/main-light.png)

## Сборка из исходников

Для сборки используйте Windows и Visual Studio с компонентами
«Разработка классических приложений .NET» и .NET Framework 4.7.2 Developer Pack.
В Developer Command Prompt выполните

```bat
git clone https://github.com/AlexValyavin/PingMonitor.git
cd PingMonitor
msbuild PingMonitor.csproj /p:Configuration=Release
```

Запустите `bin\Release\PingMonitor.exe`. Для запуска требуется .NET Framework 4.7.2
или новее. Храните файл `LICENSE` вместе с программой.

> Старый [релиз v1.0.0](https://github.com/AlexValyavin/PingMonitor/releases/tag/v1.0.0)
> содержит прежние условия и не включает последние исправления безопасности.
> Рекомендуем обновиться до версии 1.0.1.

Настройки, включая закреплённые адреса, хранятся в
`%APPDATA%\PingMonitor\settings.xml`. Перед публикацией журналов и снимков
экрана скройте адреса узлов, имена устройств и личные данные.

## Скриншоты

| Интерфейс | Описание |
|-----------|----------|
| ![main-dark](screenshots/main-dark.png) | Главное окно (тёмная тема) |
| ![main-light](screenshots/main-light.png) | Главное окно (светлая тема) |
| ![settings](screenshots/settings-light.png) | Окно настроек |
| ![context-menu](screenshots/context-menu.png) | Контекстное меню плитки |
| ![time-range](screenshots/time-range.png) | Выбор периода статистики |
| ![journal](screenshots/journal.png) | Журнал событий и отчёт |

## Настройки

- ⚙ **Настройки** — звуки, порог пинга, шаблоны, интервалы, тема, язык, автозапуск
- 📌 **Закрепление** — плитки восстанавливаются после перезапуска
- 🖱️ **ПКМ по плитке** — дополнительное меню (журнал, инструменты, период статистики)

## Лицензия

Начиная с версии 1.0.1 PingMonitor бесплатен для некоммерческого использования.
Для использования в бизнесе, в том числе внутри компании и при оказании
платных услуг, требуется предварительное письменное разрешение правообладателя.
Изменять код можно для собственных некоммерческих целей. Бесплатно
распространять можно только неизменённые копии с [полным текстом лицензии](LICENSE).

**Non-commercial use only.** Commercial use, including internal business use,
requires prior written permission. See [LICENSE](LICENSE) for the full terms.
