---
name: product-design-system
description: Применяет дизайн-систему Palitra к продуктовым интерфейсам, маркетинговым страницам, письмам, формам и презентационным материалам.
user-invocable: true
---

# Palitra Design System

## What is inside

- `README.md` — карта пакета и preview manifest.
- `DESIGN.md` — источник правил и токенов.
- `colors_and_type.css` — переносимая реализация foundations.
- `preview/` — сфокусированные карты для быстрого ревью.
- `ui_kits/app/` — применённая рабочая область с модульными компонентами.
- `assets/` — реальные логотипы и integration marks.
- `source_examples/` — сохранённые примеры исходной реализации.
- `system/` — темы, component kit и прикладные preview; `system/artifacts/artifact.css` связывает web/print-примеры, а deck остаётся на фиксированном framework.

## Source Context

Канонические цвета, Inter, радиус 8 px и сетка 8 px происходят из `context/input-DESIGN.md`. Локальный Palitra design-system используется как доказательство компонентных паттернов, продукта и активов. При конфликте соблюдай приоритет, описанный в `DESIGN.md`.

## When to use

- Продуктовый UI Palitra: чат с агентом, согласование, задачи, интеграции и данные.
- Маркетинговые материалы Palitra: landing, demo, email/newsletter и decks.
- Аудит интерфейса на соответствие зарегистрированной палитре и состояниям.
- Design и build прикладных interfaces/artifacts на основе контракта Palitra.

## How to use

1. Прочитай `README.md`, затем `DESIGN.md`.
2. Подключи `colors_and_type.css` и используй только семантические переменные.
3. Выбери подходящий preview и модуль из `ui_kits/app/components/`.
4. Сохрани белый холст, 8 px rhythm и редкий синий акцент.
5. Добавь все релевантные состояния: hover, active, focus-visible, disabled, loading, empty и error.
6. Проверь мобильный приоритет, клавиатуру, contrast и `prefers-reduced-motion`.

## Design System Highlights

Ключевые anchors: colors, typography, spacing, radius, layout и interaction states.

- Нейтральная продуктовая основа, а не декоративный SaaS-градиент.
- Синий только для primary/link/active/focus.
- Плотные рабочие поверхности с табличными числами и явными статусами.
- Human approval всегда объясняет действие и риск.
- Реальные активы вместо перерисованных логотипов и фальшивых dashboard-заглушек.

## Provenance

Formalized by Open Design from candidate 794eb12f-c12d-4562-be80-2f94346c5b31.
