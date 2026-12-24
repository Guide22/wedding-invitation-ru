# wedding-invitation-ru

> Open-source Agent Skill (`SKILL.md`) for building mobile-first Russian wedding & event invitation web pages (HTML/RSVP/OG/`.ics`/152-FZ) and writing natural Russian invitation copy & print-ready PDF specs.

![Agent Skills Standard](https://img.shields.io/badge/Agent%20Skills-SKILL.md-2d4a3e)
![Compatible](https://img.shields.io/badge/Works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Cursor%20%7C%20Antigravity-4a5568)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

Открытый навык по стандарту [Agent Skills](https://agentskills.io) (`SKILL.md`). Помогает разработчикам, дизайнерам и организаторам:

1. **Спроектировать и сверстать сайт-приглашение** под смартфоны (`375px`, `svh` для Hero, `16px` поля без автозума iOS, `safe-area`, превью Open Graph `1200×630` под Telegram/WhatsApp, серверный `.ics` с обходом iOS WebView, схемы ссылок Яндекс Карт и 2ГИС, защита формы RSVP без капч, требования РФ по 152-ФЗ).
2. **Написать живые русские тексты приглашений** без канцелярщины, включая деликатные просьбы (цветы, подарки деньгами, вечер без детей, понятный дресс-код, юбилей-сюрприз с двумя временами).
3. **Собрать короткую анкету гостя (RSVP)** и проверить макет открытки А6 перед типографией (цифра vs офсет, CMYK/sRGB, вылеты `3 мм`, векторный QR-код).

## Структура репозитория

```text
.
├── skills/
│   └── wedding-invitation-ru/
│       ├── SKILL.md
│       └── references/
│           ├── web-architecture.md
│           ├── templates-ru.md
│           └── rsvp-and-print-checklist.md
├── README.md
└── LICENSE
```

- [SKILL.md](skills/wedding-invitation-ru/SKILL.md) — основные правила и двуязычные триггеры навыка.
- [references/web-architecture.md](skills/wedding-invitation-ru/references/web-architecture.md) — мобильная вёрстка, JSON-схема, `.ics`, карты РФ, Open Graph, антиспам RSVP и 152-ФЗ.
- [references/templates-ru.md](skills/wedding-invitation-ru/references/templates-ru.md) — живые формулировки приглашений и деликатных просьб.
- [references/rsvp-and-print-checklist.md](skills/wedding-invitation-ru/references/rsvp-and-print-checklist.md) — структура анкеты, график рассылки и чек-лист печати в типографии.

## Установка

### Через `npx skills` (Claude Code, Codex, Cursor, Antigravity)

```bash
npx skills add Guide22/wedding-invitation-ru
```

### Вручную

Скопируйте папку `skills/wedding-invitation-ru` в каталог навыков вашего агента:
- Claude Code: `~/.claude/skills/wedding-invitation-ru/`
- Cursor: `.cursor/skills/wedding-invitation-ru/`
- Codex / универсальный каталог: `~/.agents/skills/wedding-invitation-ru/`
- Локально в проект: `.agents/skills/wedding-invitation-ru/`

## Примеры запросов к агенту

**Разработка сайта-приглашения:**
- *«Сверстай мобильный одностраничный сайт-приглашение на свадьбу 18 июля: программа дня, палитра дресс-кода, ссылки на Яндекс Карты, кнопка `.ics` для iPhone и форма RSVP без капчи»*
- *«Проверь мой сайт-приглашение перед отправкой гостям: iOS Safari, Telegram WebView, Open Graph превью и требования 152-ФЗ»*
- *«Сделай JSON-схему и HTML-шаблон приглашения на юбилей с закрытием от поисковиков»*

**Тексты, анкета и печать:**
- *«Напиши тёплое приглашение на свадьбу 18 июля в загородной усадьбе, мягко попроси без цветов и без детей»*
- *«Составь текст приглашения на 50-летие папы (сюрприз: гости к 17:30, папа придёт в 18:00)»*
- *«Проверь параметры печатной открытки А6 с QR-кодом перед сдачей в офсетную типографию»*

## О проекте

Навык подготовлен и поддерживается командой российского сервиса приглашений **[«Близко»](https://blizko-priglashenie.ru)** (MIT License). Если нужен готовый инструмент без программирования:

- [Конструктор текста приглашения](https://blizko-priglashenie.ru/texts) — 60 бесплатных формулировок с автоподстановкой имён, даты и места (без регистрации).
- [Бесплатные открытки JPG и PDF 300 dpi](https://blizko-priglashenie.ru/otkrytki) — 38 дизайнов А6 / 100×150 мм без водяных знаков (без встроенного QR-кода).
- [Интерактивная демонстрация готового свадебного сайта](https://blizko-priglashenie.ru/primer) — пример живого сайта-приглашения, собранного в сервисе.

---

## English Summary

**`wedding-invitation-ru`** is an open-source Agent Skill (`agentskills.io` / `SKILL.md` standard) for building mobile-first Russian event invitation pages (HTML/CSS/JS architecture, JSON schema, `1200×630` Open Graph, `.ics` with iOS WebView fallback, Russian map URLs, CAPTCHA-free RSVP anti-spam, 152-FZ compliance) and drafting natural Russian invitation copy, RSVP forms, and print-ready A6 / 300 dpi PDF specs.

```bash
npx skills add Guide22/wedding-invitation-ru
```

Maintained by [Blizko](https://blizko-priglashenie.ru). Licensed under MIT.
