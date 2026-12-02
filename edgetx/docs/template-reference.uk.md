# Технічна довідка про шаблон EdgeTX Games

[English](template-reference.md)

**Шаблон TX-15 у режимі Mode 2, версія 4** — це спільна ігрова модель для TX-15 зі штатними перемикачами й прошивкою EdgeTX 2.12. Шаблон використовує режим USB-джойстика **Classic**. Внутрішній і зовнішній радіомодулі вимкнено. Перед використанням шаблону встановіть на пульті **Mode 2**. Створіть модель і перевірте керування за посібником. [Посібник із налаштування](readme/README.uk.md)

## Завантаження та поширення

- [Завантажити ZIP-архів із шаблоном](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/EdgeTX-Games-Template.zip) · [Завантажити файл YAML](https://raw.githubusercontent.com/DefyGravityFPV/game-portfolio/main/edgetx/TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.yml)
- [Ліцензія EdgeTX Games Template Free Distribution License 1.0](../TEMPLATES/EdgeTX%20Games/LICENSE.txt)

В окремому ZIP-архіві файл YAML, обидва описи для меню та ліцензія лежать у папці `TEMPLATES/EdgeTX Games/`, зображення моделі має шлях `IMAGES/GamePad.png`. Архів також містить інструкції зі встановлення. Копії шаблону в ZIP-архівах ігор мають містити той самий файл YAML, ліцензію та зображення за цими шляхами. Звірте контрольні суми SHA-256 за таблицею нижче.

| Файл | SHA-256 |
| --- | --- |
| `EdgeTX Games.yml` | `797D27CA7DC1238395BA74054D379DDDFBE4FD69F1853441E53DFB6849A01780` |
| `LICENSE.txt` | `C52F265299997547767D8B604767DE9FE79A4E6ACB58ECEA336B567C79FBF939` |
| `GamePad.png` | `82E7B944BB7ABA66440548A60277FAE40810078932DC7BED95CDD715CB3F6913` |

## Кольоровий головний екран

На єдиному головному екрані віджет **Model** займає всю ширину й показує прозоре PNG-зображення розміром 192 × 114 пікселів. На емблемі TX15 зображено як портативну консоль зі сценою з Grand Theft Drone на дисплеї. Ліву ручку газу опущено, правий стік відцентровано. Тло чорне, назва моделі біла. Верхня панель використовує тему пульта. **Radio Info** показує стан акумулятора, а **Date Time** — час. Індикатори тримерів, повзунків і режиму польоту приховано. Усі три віджети вбудовано в EdgeTX. [Налаштування екрана EdgeTX](https://manual.edgetx.org/color-radios/screen-settings) · [Вимоги до зображення моделі](https://manual.edgetx.org/color-radios/model-settings/model-setup)

## Описи в меню пульта

Збережіть [about.txt](../TEMPLATES/EdgeTX%20Games/about.txt) і [EdgeTX Games.txt](../TEMPLATES/EdgeTX%20Games/EdgeTX%20Games.txt) у тій самій папці, що й файл YAML. У меню **New Model** пульт показує текст з `about.txt`, коли виділено папку, та з `EdgeTX Games.txt`, коли виділено шаблон. [Штатні шаблони EdgeTX](https://github.com/EdgeTX/edgetx-sdcard/tree/master/sdcard/color/TEMPLATES/1.Wizard)

## Відповідність каналів і кнопок

Канали CH1–CH4 відповідають елеронам, керму висоти, газу й керму напряму. **CH6 передає положення регулятора S1, а CH7 — положення S2** як аналогові осі (R та U у WinMM). Канали CH5 і CH8 вільні. У режимі USB **Classic** канали CH9–CH20 відповідають кнопкам Windows із таблиці нижче. У середньому положенні кожного з перемикачів SA–SD жодна з двох відповідних кнопок не натиснута. [Відповідність каналів USB-джойстика EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/usb-joystick)

| Перемикач | Угорі або відпущено | Унизу або потягнуто |
| --- | --- | --- |
| SA | CH9 · кнопка 1 | CH10 · кнопка 2 |
| SB | CH11 · кнопка 3 | CH12 · кнопка 4 |
| SC | CH13 · кнопка 5 | CH14 · кнопка 6 |
| SD | CH15 · кнопка 7 | CH16 · кнопка 8 |
| SE | CH17 · кнопка 9 | CH18 · кнопка 10 |
| SF (із пружинним поверненням) | CH19 · кнопка 11 | CH20 · кнопка 12 |

### Кнопки на передній панелі

SW1–SW6 працюють як незалежні кнопки без фіксації. Поки кнопка натиснута, вона світиться блакитним і подає власний сигнал. Коли її відпустити, підсвічування гасне й сигнал вимикається. У шаблоні для цих кнопок вибрано тип EdgeTX **Toggle** і групу **–**, тож можна тримати натиснутими кілька кнопок одночасно. [Налаштовувані перемикачі EdgeTX](https://manual.edgetx.org/color-radios/model-settings/model-setup/customizable-switches)

| Кнопка | Канал | Номер кнопки у Windows |
| --- | --- | --- |
| SW1 | CH21 | 13 |
| SW2 | CH22 | 14 |
| SW3 | CH23 | 15 |
| SW4 | CH24 | 16 |
| SW5 | CH25 | 17 |
| SW6 | CH26 | 18 |

Канали CH27–CH32 доступні для кнопок Windows 19–24.

Щоб застосувати оновлений шаблон, створіть із нього нову модель у меню **Manage Models → New → New Model** і виберіть її. У меню **Channel Monitor** поверніть регулятори S1 і S2, щоб перевірити CH6 і CH7, змініть положення перемикачів SA–SF, щоб перевірити CH9–CH20, і натисніть та відпустіть кнопки SW1–SW6, щоб перевірити CH21–CH26. У Windows відкрийте `joy.cpl` і перевірте осі та номери кнопок. [Шаблони моделей EdgeTX](https://manual.edgetx.org/color-radios/select-model#creating-a-new-model) · [Монітор каналів EdgeTX](https://manual.edgetx.org/color-radios/channel-monitor)
