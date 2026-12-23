---
name: morrowind-mod-translate
description: "Translate TES III: Morrowind mod XML files (ESP-ESM Translator) from English to literary 1C/Akella-canon Russian with the token-efficient `eet_tool.py` toolkit (SQLite BDD index, compact chunks, micro-glossaries, cp1251/gender/HTML QA, byte-preserving XML write). Use whenever the user asks to translate a Morrowind mod `.xml` file."
---

# Morrowind Mod Translation (1C/Akella canon + `eet_tool.py`)

Use `D:\Projects\morrowind-mod-translator\eet_tool.py` for ALL mechanical steps: XML validation, BDD matching, deduplication, compact chunking, micro-glossary slicing, QA auditing and byte-preserving XML writing. Spend LLM tokens ONLY on literary translation.

## 1. Non-Negotiable Style & Technical Rules

1. **1C/Akella Lore Canon:** verify vanilla names, places, factions, ranks, spells, books and items against `D:\Projects\morrowind-mod-translator\data\bdd.sqlite` via `eet_tool.py lookup <term>`. Real examples: `Nerevarine -> Нереварин`, `Vivec's Kiss -> Поцелуй Вивека`, `36 Lessons of Vivec, Sermon 19 -> 36 Уроков Вивека, Проповедь 19`. Batch queries in one call.
2. **Glyph Safety (`cp1251`):** the bundled BDD really contains `ё`, `Ё`, `«`, `‘`, `’` (paired glyphs are allowed as a family). It does NOT contain `—`, `–`, `…`; they are forbidden. Prefer plain `"` and `-` when a BDD term does not already use typographic quotes. Zero spaces before `!` or `?`.
3. **Addressing the Player:** always **«ты»** in `DIAL.NAME` and `INFO.NAME`; use «вы» only for genuine plural. In engine messages (`GMST.STRV`, `MessageBox`) impersonal phrasing is fine.
4. **Strictly Gender-Neutral Nerevarine:** the player can be any race and sex. Never write masculine or feminine past-tense verbs or short adjectives about the player in `INFO.NAME`, `DIAL.NAME` or journal text. For shared multi-sex NPC lines keep the speaker neutral too.
5. **Literary Quality:** match each NPC's race, role, personality and `EmotionType`. Translate poems in meter; localize wordplay; keep every book HTML tag (`<DIV>`, `<FONT>`, `<BR>`, `<IMG>`) and format specifier (`%s`, `%d`) exactly 1-to-1.
6. **Morrowind Fields:** `DIAL.NAME` = topic, `INFO.NAME` = response, `INFO.ANAM` = speaker/actor text, `BOOK.FNAM` = title, `BOOK.TEXT` = book body, `SCPT.SCTX` = script source, `NPC_.FNAM` = name, `CELL.DNAM` = cell name, `GMST.STRV` = UI string, `FACT.RNAM` = rank. Groups and fields come from `DEFGRUPS.txt`, not from other games.

## 2. Standard Pipeline

```powershell
$TOOL = "D:\Projects\morrowind-mod-translator\eet_tool.py"
```

### Step A - Prepare & Validate
```powershell
python $TOOL prepare "<path_to_mod.xml>" --work "D:\Projects\morrowind-mod-translator\work\<ModName>"
```
- `prepare` auto-matches the 1C BDD and `data\tm.sqlite` (if present), deduplicates books and identical INFO lines, and emits compact chunks.
- If XML is truncated or malformed, stop and ask the user to re-export from ESP-ESM Translator.
- **Resuming:** progress persists in `work\<ModName>\out\*.json`. If `prepare` marks chunks `[DONE]`, skip them and translate only `[TODO]` chunks.
- Check `work\<ModName>\status_issues.json` (all `STATUS=80` fuzzy lines plus broken `STATUS=98/99`). Save reviewed fixes to `work\<ModName>\out\status_fixes.json`. Never auto-promote `98` to `99`.

### Step B - Translate Entities First, Lock Glossary
- Translate `chunks/ent_*.txt` -> `out/ent_*.json` as `{ "<idx>": "<Russian>" }`.
- Then build the locked glossary:
```powershell
python $TOOL build-glossary --work "D:\Projects\morrowind-mod-translator\work\<ModName>"
```

### Step C - Translate Scripts, Books and Dialogues
- Generate tiny per-chunk glossaries in one command:
```powershell
python $TOOL slice-all --work "D:\Projects\morrowind-mod-translator\work\<ModName>"
```
- Translate `scripts.txt`, `books_*.json` and `dial_*.txt`. For dialogues also write a short `PLOT_SUMMARY.md` so the story context is not lost.
- Small/medium mods (`<= ~1,000` entries): translate chunks directly in one session. Large mods (`> ~1,000` entries): use isolated contexts/subagents (verify `out/<chunk>.json` exists on disk after each!) to keep `Cache read` down. Keep player gender neutral on the **first pass**. For every chunk use only:
  1. `chunks/<name>_glossary.md` (micro-glossary, not the full glossary);
  2. `PLOT_SUMMARY.md` for dialogues;
  3. `chunks/<name>.txt` (or `.json` for books; if a book has `1c_ref`, also read `chunks/<name>_1c_refs.json` and reuse the 1C text, adapting only tags);
  4. the rules from Section 1.
- Output `{ "<idx>": "<Russian>" }` to `out/<name>.json`. For dialogues translate ONLY non-`[CTX]` lines from `chunks/<name>.keys.json`.
- Keep each chunk lean: **1 read -> 1 JSON write -> 1 check**. No per-paragraph edit/check loops.

### Step D - Audit & Write
```powershell
python $TOOL apply "<path_to_mod.xml>" --work "D:\Projects\morrowind-mod-translator\work\<ModName>"
```
- `apply` runs the audit itself, backs up the original, writes byte-preservingly (BOM, CRLF, untouched tags) and sets `<STATUS>50</STATUS>` («На проверке», NEVER `99`). It verifies the written XML before replacing the file.
- Fix every blocker: `missing`, `glyph_err`, `cp1251`, `space_err`, `tag_err`, `unreviewed_80`. `vy_err` («вы») and `ya_err` (gender) are heuristic warnings — do NOT spawn separate fix-workers for them; spot-fix only real issues in one pass.

## 3. Session Discipline
- Chain `build-glossary; slice-all` in one command.
- Do not re-read finished `out/*.json`.
- Call `apply` directly instead of running a separate `audit` first.

## 4. Re-indexing the BDD
`data\BDD_Morrowind_EN-RU.xml.gz` is bundled and auto-indexes into `data\bdd.sqlite` on first run. Rebuild from XML.GZ or directly from EET4:
```powershell
python $TOOL index-bdd --bdd "data\BDD_Morrowind_EN-RU.xml.gz"
python $TOOL index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Morrowind_EN-RU.eet" --dump-xml "data\BDD_Morrowind_EN-RU.xml.gz"
```
`data\bdd.sqlite` and `data\tm.sqlite` are gitignored and rebuilt locally.
