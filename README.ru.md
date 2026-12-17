# Осваиваем сеть Lightning — мультиязычное издание

[English (original)](README.md) | [Русский](README.ru.md)

Бесплатная онлайн-версия книги **Mastering the Lightning Network, 1st Edition** на русском языке,
собранная из исходников [lnbook/lnbook](https://github.com/lnbook/lnbook)
(AsciiDoc + gettext) и опубликованная на
**[GitHub Pages](https://alexpozdnyakof.github.io/mastering-lightning-network)**.

**[Читать онлайн](https://alexpozdnyakof.github.io/mastering-lightning-network/ru/)**

| Язык | Код | Статус |
|---|---|---|
| [🇷🇺 Русский](https://alexpozdnyakof.github.io/mastering-lightning-network/ru/) | `ru` | опубликован |

Язык публикуется, когда его каталог переведён на ≥10% (контролируется в CI).

Перевод выполнен с помощью [BookBabel](https://github.com/alexpozdnyakof/bookbabel). Если вы нашли ошибки или неточности — присылайте pull request. Если вам понравился перевод — поддержите автора: [Fuel my AI](https://alexpozdnyakof.github.io/mastering-ethereum-2/donate.html).

## Реставрация устаревших мест

Устаревшие фрагменты (например, переименование `c-lightning` в Core Lightning) обновляются через оверлей `restorations/<lang>.toml`, не изменяя сам перевод в `po/`. Такие абзацы помечены сноской **↻ обновлено** с пояснением причины, ссылкой на источник и переходом к тому же абзацу в [исходном переводе без правок](https://alexpozdnyakof.github.io/mastering-lightning-network/original/ru/).

## Авторы оригинала

- [Andreas M. Antonopoulos](https://github.com/aantonop)
- [Olaoluwa Osuntokun](https://github.com/roasbeef)
- [Rene Pickhardt](https://github.com/renepickhardt)

Оригинальный текст распространяется по лицензии [CC BY-SA 4.0](LICENSE.md).
Перевод также доступен на условиях CC BY-SA 4.0 с указанием авторства оригинала.

## Пайплайн

Сайт собирается в GitHub Actions через [BookBabel](https://github.com/alexpozdnyakof/bookbabel)
и публикуется на GitHub Pages при пуше в ветку `develop`.
