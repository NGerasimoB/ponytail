# Ponytail

**Как решить задачу разработки меньшим количеством кода и не потерять требования.**

Codex · 2026.12.13 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [Вопросы](#faq)

<a name="features"></a>

## Что делает Ponytail

```text
$ponytail Упрости этот обработчик, не меняя его поведение.
```

Минимальное решение и проверка сохранённых требований.

## Зачем это нужно

Для проверки одного поля иногда достаточно уже подключённого валидатора. Ponytail помогает увидеть такой вариант до появления нового модуля и ещё одной зависимости. Если короткое решение ломает граничный случай, оно не подходит.

## Как это работает

1. Назови ожидаемое поведение и важные исключения.
2. Проверь, что уже умеет проект.
3. Сравни минимальную правку с исходными требованиями.

<a name="install"></a>

## Установка

Скопируй в Codex:

```text
Установи из https://github.com/NGerasimoB/ponytail, ветка main:
. → $CODEX_HOME/skills/ponytail
Копируй папки целиком с ресурсами, без .git. Точка означает корень.
По умолчанию CODEX_HOME = ~/.codex. Сохрани мои правки.
Проверь зависимости и доступность навыков. Сообщи, чего не хватает.
Не запускай рабочие задачи при установке.
```

<details>
<summary><strong>Системные требования и зависимости</strong></summary>

Codex · Windows / macOS / Linux

Достаточно Codex и исходного задания. Отдельные инструменты нужны только самому проекту.

</details>

<details>
<summary><strong>Ручная установка и настройка</strong></summary>

1. Скачай и распакуй [ZIP](https://github.com/NGerasimoB/ponytail/archive/refs/heads/main.zip) или выполни `git clone --depth 1 https://github.com/NGerasimoB/ponytail.git`.
2. От корня скачанного проекта скопируй содержимое корня (`.`) без `.git` в указанную папку. По умолчанию `$CODEX_HOME` указывает на `~/.codex`, на Windows `%USERPROFILE%\.codex`.

| Источник | Путь после установки |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/ponytail/SKILL.md` |

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

- В новом чате Codex набери `$` и выбери установленный навык, например `$ponytail`. Попроси описать входные данные без запуска задачи.
- Для обновления скачай свежую версию и замени только выбранную папку, сохранив свои правки.
- Для удаления убери только папку навыка из `skills` и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$ponytail Найди в проекте готовую замену этой функции, без правок` | Кандидаты на повторное использование |
| `$ponytail Сравни два решения по сложности и обработке пустого ввода` | Сравнение с учётом исключений |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Самое короткое решение всегда лучше?</strong></summary>

Нет. Сначала сохраняются требования и проверяемое поведение.

</details>

<details>
<summary><strong>Как ограничиться одной задачей?</strong></summary>

Укажи конкретную функцию и попроси применить подход только к ней.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.13 · Первая публикация этой сборки для Codex. Подготовка: NGerasimoB.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [ponytail](./SKILL.md)
- [upstream-lock.json](upstream-lock.json)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

[MIT](LICENSE) · [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

</details>

---

Автор сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Другие навыки автора](https://github.com/NGerasimoB?tab=repositories)
