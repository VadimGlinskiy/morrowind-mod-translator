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

## Как работает (простыми словами)

1. **Выгрузка из игры.** Ты открываешь мод (`.esp`/`.esm`) в программе ESP-ESM Translator и сохраняешь его в `.xml`.
2. **Подготовка (делает скрипт за пару секунд).** Скрипт делает резервную копию оригинала, выкидывает служебный код и мусор, сам подставляет готовые переводы ванильных имён/предметов/книг из официальной базы (и из прошлых твоих модов через `tm.sqlite`), убирает дубли и делит оставшийся текст на аккуратные пронумерованные пачки.
3. **Словарь мода.** Сначала нейросеть переводит только короткую пачку с именами персонажей, названиями мест и предметов. Из этого скрипт собирает единый словарь мода, чтобы один и тот же персонаж или предмет везде назывался одинаково.
4. **Короткие шпаргалки на каждую пачку.** Для каждого куска текста скрипт вырезает только те термины из словаря и официальной базы, которые реально встречаются в этом куске — нейросеть не перечитывает всю базу заново.
5. **Перевод по кускам (можно прерываться).** Нейросеть переводит журнал квестов, пишет короткий пересказ сюжета, а затем переводит книги и диалоги. Каждый готовый кусок сразу сохраняется отдельным файлом в папке `work` — если сессия оборвётся, следующий запуск с тем же промптом сам пропустит готовое (`[DONE]`) и продолжит с места остановки (`[TODO]`).
6. **Проверка на ошибки.** Перед записью скрипт сам проверяет весь перевод: нет ли пропусков, не потерялись ли теги и плейсхолдеры, нет ли запрещённых символов шрифта, не пролезло ли «вы» вместо «ты» и не перепутан ли пол игрока.
7. **Безопасная сборка обратно.** Если ошибок нет, скрипт аккуратно подставляет все переводы по номерам во временный файл, перепроверяет целостность XML и только потом заменяет `.xml` (не трогая служебные поля, BOM и CRLF). Всем новым строчкам ставится статус `50` («На проверке», не зелёный `99`) — загружаешь `.xml` обратно в ESP-ESM Translator, пробегаешься глазами и собираешь готовый мод.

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
