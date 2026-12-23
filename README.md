# Morrowind Mod Translator

Скрипт `eet_tool.py` и скилл для нейросетей `SKILL.md`, чтобы переводить моды на TES III: Morrowind на русский по канону 1С/Акеллы. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+, ничего доустанавливать не надо.

Репозиторий только для Morrowind. Для других игр серии есть отдельные репозитории.

## Зачем это

Если отдать нейросети весь XML мода и сказать «переведи», она:
- заново читает базу перевода на мегабайты;
- тащит в каждый запрос весь глоссарий;
- переводит одинаковые книги и реплики дважды;
- ставит символы, которых нет в шрифтах игры.

`eet_tool.py` забирает рутину себе. Нейросеть только переводит.

## Что уже лежит в репозитории

- `eet_tool.py` - весь инструмент, только стандартная библиотека Python.
- `SKILL.md` - правила перевода и порядок работы для агента.
- `data/BDD_Morrowind_EN-RU.xml.gz` - база 1С по Morrowind, 47 769 записей, 6,1 МБ.

`data/bdd.sqlite` в репозиторий не кладется: он собирается из BDD при первом запуске и весит около 62 МБ. `data/tm.sqlite` тоже не коммитится.

## Как работает

1. **База уже в репозитории.** `data/BDD_Morrowind_EN-RU.xml.gz` индексируется в `data/bdd.sqlite` при первом запуске. После этого имена, города, фракции и предметы ищутся мгновенно. В базе 28 групп (`GRUP`) и 35 пар `GRUP.CHAMP`: `INFO.NAME`, `NPC_.FNAM`, `DIAL.NAME`, `SPEL.FNAM`, `BOOK.TEXT`, `SCPT.VARI` и другие.
2. **Чистка и нарезка.** `prepare` выкидывает мусор, сжимает метаданные в `dial_*.txt`, схлопывает дубли книг и реплик, подставляет совпадения из BDD и `tm.sqlite`. Битые строки `STATUS=80/98` выносит в `status_issues.json`.
3. **Короткий глоссарий на каждый кусок.** `slice-all` отбирает только те термины, которые реально есть в этом куске, а не весь глоссарий.
4. **Проверка и запись.** `audit` ловит пропуски, запрещенные символы, ошибки `cp1251`, пробелы перед `!`/`?`, расхождения HTML-тегов книг, «вы» в диалогах и род глаголов для игрока. `apply` сохраняет бэкап, не трогает служебные поля, оставляет BOM и CRLF и ставит `STATUS=50` («На проверке», не зеленый `99`).

## Символы и орфография

Проверено по `bdd.sqlite`, а не на глаз:

- есть в базе и разрешены: `ё`, `Ё`, `«`/`»`, фигурные кавычки;
- нет в базе и запрещены: `—`, `–`, `…`.

Для Morrowind это означает обычный `cp1251`-текст: прямые кавычки `"`, дефис `-`, три точки `...`. Если термин уже взят из BDD с типографской кавычкой, сохраняй написание термина.

## Как пользоваться

```powershell
cd D:\Projects\morrowind-mod-translator

# 1. Найти канонный термин
python eet_tool.py lookup "Nerevarine" "Vivec's Kiss"

# 2. Подготовить мод
python eet_tool.py prepare "D:\Projects\ESP\MyMorrowindMod.xml" --work "work\MyMorrowindMod"

# 3. После перевода сущностей - глоссарий и короткие глоссарии
python eet_tool.py build-glossary --work "work\MyMorrowindMod"
python eet_tool.py slice-all --work "work\MyMorrowindMod"

# 4. Проверить и записать
python eet_tool.py apply "D:\Projects\ESP\MyMorrowindMod.xml" --work "work\MyMorrowindMod"
```

Подключить скилл: скопируй `SKILL.md` в `C:\Users\<имя>\.agents\skills\morrowind-mod-translate\SKILL.md` и поправь путь к `eet_tool.py`, если репозиторий лежит не в `D:\Projects\morrowind-mod-translator`.

Потом залей готовый `.xml` обратно в ESP-ESM Translator. Строки будут со статусом `50`, их можно проверить глазами и собрать `.esp`.

## Команды вручную

```powershell
python eet_tool.py lookup "Nerevarine" "Vivec's Kiss" "36 Lessons of Vivec, Sermon 19"
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy  # выгрузить старые диалоги с "вы" (или --mode ty) в chunks\pronouns.txt
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

## BDD

Пересобрать базу из XML.GZ или напрямую из бинарного EET4:

```powershell
python eet_tool.py index-bdd --bdd "data\BDD_Morrowind_EN-RU.xml.gz"
python eet_tool.py index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Morrowind_EN-RU.eet" --dump-xml "data\BDD_Morrowind_EN-RU.xml.gz"
```

`index-bdd` понимает `.xml`, `.xml.gz` и `.eet` (формат EET4). Для `.eet` можно сразу сохранить нормализованную XML-базу через `--dump-xml`.

## Тест на реальном моде

A/B-тест в двух отдельных пустых сессиях на **`Rise of House Telvanni_9840327D.xml`** (4 217 записей). Одна и та же модель (`opencode/subq-savant-1.4-free`), цифры из `opencode.db`:

| Что мерили | Без скилла (A) | Со скиллом и `eet_tool.py` (B) | Разница |
|---|---:|---:|---:|
| Всего токенов (in+cache+out+rea) | 60 167 044 | **39 661 590** | **-34,1%** |
| Cache read | 58 787 072 | **35 071 104** | **-40,3%** |
| Макс. контекст | 900 101 | **237 121** (воркеры 192 770) | **-73,7%** |
| Время | ~114 мин | **74,8 мин** | **-34,4%** |
| Старые `STATUS=98/52` | — | **сохранены** (`100/14, 0×99`) | — |

- **Экономия `prepare`:** `Auto-1C` — 353 записи, дубли — 2, `STATUS=80/98` — 4. Сумма `23` микро-глоссариев — `99 222` Б против `866 548` Б полного глоссария (**-89%**).
- **Качество и безопасность:** `3 912` переведенных строк в `STATUS=50`, `0` ошибок `audit` (`missing`, `glyph`, `cp1251`, `space`, `tag`, `unreviewed_80`), вручную исправлено `12` «вы»→«ты» и `19` гендерных форм ГГ; `BOM`, `CRLF`, `0` мутаций служебных полей.

## Другие игры

- **TES III: Morrowind** (этот репозиторий)
- [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator)
- [TES V: Skyrim](https://github.com/VadimGlinskiy/skyrim-mod-translator)
- [Fallout 3](https://github.com/VadimGlinskiy/follaut3-mod-translator)
- [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator)
- [Fallout 4](https://github.com/VadimGlinskiy/fallout4-mod-translator)

## Лицензия

[Apache 2.0](LICENSE)
