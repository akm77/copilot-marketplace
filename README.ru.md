# copilot-marketplace

[English](README.md) | **Русский**

Маркетплейс плагинов GitHub Copilot CLI от [akm77](https://github.com/akm77).

## Использование

```bash
# Зарегистрировать маркетплейс
copilot plugin marketplace add akm77/copilot-marketplace

# Просмотреть доступные плагины
copilot plugin marketplace browse akm77-marketplace

# Установить плагин
copilot plugin install beads@akm77-marketplace
```

## Доступные плагины

| Плагин | Описание |
|--------|----------|
| [beads](https://github.com/akm77/beads-copilot-plugin) | AI-трекер задач для рабочих процессов разработки. Полнофункциональная адаптация плагина [beads](https://github.com/gastownhall/beads) для Copilot CLI. |
| [template-bridge](https://github.com/akm77/template-bridge-copilot) | Единый воркфлоу Superpowers+Beads с каталогом специалистов. Адаптация [template-bridge](https://github.com/maslennikov-ig/template-bridge) для Copilot CLI. |

## Установка всего стека

```bash
# 1. Зарегистрировать маркетплейс
copilot plugin marketplace add akm77/copilot-marketplace

# 2. Установить плагины
copilot plugin install beads@akm77-marketplace
copilot plugin install template-bridge@akm77-marketplace

# 3. Superpowers устанавливается из встроенного маркетплейса
copilot plugin install superpowers@superpowers-marketplace
```

## Демо

Все плагины протестированы совместно на реальном проекте: [copilot-mini-crm](https://github.com/akm77/copilot-mini-crm) — мини-CRM приложение, полностью созданное Copilot CLI с использованием 9-шагового воркфлоу (эпик -> мозговой штурм -> план -> TDD -> ревью -> верификация -> merge).

## Добавление плагинов

Для добавления нового плагина в маркетплейс добавьте запись в `.github/plugin/marketplace.json` с именем, описанием, версией и источником.
