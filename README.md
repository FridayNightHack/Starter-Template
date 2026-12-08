# SCSS Starter Template

Шаблон для новых проектов: готовая структура стилей.

## Структура

```
index.html
styles/
├── _mixins.scss
├── _variables.scss
├── _normalize.scss
├── _fonts.scss
├── _globals.scss
├── _utils.scss
├── _media.scss
└── styles.scss
```

## Порядок подключения (важно)

```scss
@import "mixins", "variables", "normalize", "fonts", "globals", "utils", "media";
```

Правило: сначала то, что объявляет (миксины), потом то, что использует.
`media` всегда в конце, чтобы адаптив перебивал остальные стили.

## Как начать новый проект

1. Нажать **Use this template** на GitHub.
2. Склонировать новый репозиторий.
3. В `_variables.scss` поменять `$template-width` на ширину макета.
4. Заменить цвета и шрифты под проект.

## Что внутри

- `_mixins.scss`: все миксины, включая `desktop`, `mobile`, `flex-center`, `fluid-text`.
- `_variables.scss`: цвета, отступы, `$template-width`.
- `_utils.scss`: вспомогательные классы.

## Заметки

- `@use "sass:math"` пишется с двоеточием и стоит первой строкой файла.
- Предупреждения про `@import` не критичны. Ошибки (`Error`) нужно исправлять.
- Позже можно перейти с `@import` на `@use` / `@forward`.
