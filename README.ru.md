# Подсветка клавиатуры Lenovo Legion

[English](README.md) · **Русский**

В репозитории восемь профилей статической RGB-подсветки для [Lenovo Legion Toolkit](https://lenovolegiontoolkit-team.github.io/wiki/). В каждом JSON-файле цвет задан отдельно для 101 клавиши.

## Как выбрать профиль

Нажмите на название профиля, чтобы открыть JSON, или на превью, чтобы увеличить его. Ссылка **RGB** под превью ведет к схеме с точными цветами из файла.

Откройте **[интерактивную галерею](https://shem-m.github.io/LenovoKeyboardSettings/)**, чтобы сравнить режимы «Свечение» и «RGB из файла» и скачать нужный профиль в один клик.

Превью имитируют свечение клавиш на Slim 7. Оттенки примерные.

## Moonset Ash

У всех четырех профилей одна палитра, но цвета распределены по клавишам по-разному. В **Moonset Ash** выделены WASD и пробел, а в **Wave** полоса теплых оттенков проходит через всю клавиатуру.

| [Moonset Ash](KeyboardSettingsMoonsetAsh.json) | [Sunset Right](KeyboardSettingsMoonsetAsh-01-SunsetRight.json) |
| :--- | :--- |
| [![Moonset Ash](previews/backlit/moonset-ash.svg)](previews/backlit/moonset-ash.svg)<br>[RGB](previews/moonset-ash.svg) · Дымчато-синий фон, персиковые WASD и пробел. | [![Sunset Right](previews/backlit/sunset-right.svg)](previews/backlit/sunset-right.svg)<br>[RGB](previews/sunset-right.svg) · Диагональный переход от серо-синего к оранжевому на цифровом блоке. |

| [Warm Center](KeyboardSettingsMoonsetAsh-02-WarmCenter.json) | [Wave](KeyboardSettingsMoonsetAsh-03-Wave.json) |
| :--- | :--- |
| [![Warm Center](previews/backlit/warm-center.svg)](previews/backlit/warm-center.svg)<br>[RGB](previews/warm-center.svg) · Персиковое свечение вокруг G и H переходит в синий по краям. | [![Wave](previews/backlit/wave.svg)](previews/backlit/wave.svg)<br>[RGB](previews/wave.svg) · Кораллово-персиковая волна на синем фоне. |

## Green & Orange

У всех четырех профилей одна палитра — от изумрудно-зелёного и лаймового к золотистому и оранжевому. В **Green & Orange** на лаймовом фоне выделены десять акцентных клавиш, а в остальных вариантах цвета переходят плавным градиентом.

| [Green & Orange](KeyboardSettingsGreenOrange.json) | [Sunset Right](KeyboardSettingsGreenOrange-01-SunsetRight.json) |
| :--- | :--- |
| [![Green & Orange](previews/backlit/green-orange.svg)](previews/backlit/green-orange.svg)<br>[RGB](previews/green-orange.svg) · Лаймовая подсветка с десятью оранжевыми акцентами. | [![Sunset Right](previews/backlit/green-orange-sunset-right.svg)](previews/backlit/green-orange-sunset-right.svg)<br>[RGB](previews/green-orange-sunset-right.svg) · Диагональный переход от изумрудно-зелёного и лайма к оранжевому на цифровом блоке. |

| [Warm Center](KeyboardSettingsGreenOrange-02-WarmCenter.json) | [Wave](KeyboardSettingsGreenOrange-03-Wave.json) |
| :--- | :--- |
| [![Warm Center](previews/backlit/green-orange-warm-center.svg)](previews/backlit/green-orange-warm-center.svg)<br>[RGB](previews/green-orange-warm-center.svg) · Оранжевое свечение вокруг G и H через лайм переходит в изумрудный по краям. | [![Wave](previews/backlit/green-orange-wave.svg)](previews/backlit/green-orange-wave.svg)<br>[RGB](previews/green-orange-wave.svg) · Золотисто-оранжевая волна на зелёном фоне. |

## Как импортировать профиль

1. Откройте JSON на GitHub и нажмите **Download raw file** или возьмите файл из распакованного архива.
2. В Lenovo Legion Toolkit откройте раздел **Клавиатура** и выберите профиль, который хотите заменить. Чтобы сохранить текущие настройки, сначала экспортируйте их.
3. Нажмите **Импорт** и выберите файл `.json`.

Оттенки зависят от светодиодов и яркости подсветки. Сравнивайте профили при одинаковой яркости.

## Совместимость

Профили проверены на **Slim 7**. Они могут подойти и для других ноутбуков Lenovo Legion с поклавишной RGB-подсветкой Lenovo Spectrum, если совпадают коды клавиш. С четырьмя зонами подсветки повторить эти рисунки не получится.
