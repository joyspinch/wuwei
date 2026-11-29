# Translator brief — 云阶问道 (wuwei) language packs

Source: `lang/zh-Hans.json` (flat `{"key": "简体中文"}`, ~1186 keys). Write `lang/<code>.json` with **exactly the same keys**, every value non-empty.

## Hard rules
1. Keep every placeholder `{0}`…`{6}` exactly (same set; order may change for grammar). Never add new placeholders.
2. Valid JSON, UTF-8, `ensure_ascii=False` style. No tabs or newlines inside values (use a space).
3. No leftover Chinese characters in non-CJK languages (ja may use kanji; zh-Hant is Traditional Chinese).
4. Follow `lang/GLOSSARY.md` (English canon + your language's genre conventions). Use the same term everywhere.
5. UI is tight (1280×720). Prefer short, natural wording. Buttons/tabs/labels: 1–3 words. Long descriptions are wrapped automatically.
6. Idiomatic, game-like, not word-for-word. Xianxia flavour is welcome, but clarity first.

## Special keys
- `num.myriad`: "1" for zh-Hant / ja / ko (they count in 万/億, 만/억); "0" for every other language.
- `num.e4 num.e8 num.e12 num.e16` (myriad units) and `num.e3 num.e6 num.e9 num.e12b num.e15` (thousand units): fill ALL of them in every language. Latin/Cyrillic/Thai etc.: `{0}K {0}M {0}B {0}T {0}Qa` (or local abbreviations, e.g. ru `{0} тыс.`, `{0} млн`, `{0} млрд`, `{0} трлн`, `{0} квдрлн`; de `{0} Tsd.`, `{0} Mio.`, `{0} Mrd.`, `{0} Bio.`, `{0} Brd.` — keep them SHORT). CJK: ja `{0}万 {0}億 {0}兆 {0}京`, ko `{0}만 {0}억 {0}조 {0}경`, zh-Hant `{0}萬 {0}億 {0}兆 {0}京`.
- `realm.fmt` "{0}{1}" = realm + stage. English: "{1} {0}" ("Early Core Formation"). Choose natural order for your language; CJK keep "{0}{1}".
- `item.name` "{0}{1}" = tier material + item type (e.g. Pinegrain + Sword). Add a space for spaced languages; adjective/noun order as natural.
- `item.full` "{0}·{1}" = quality + item name. `root.full` "{0}{1}" = grade + root ("True Water Root").
- `name.fmt` "{0}{1}" = surname + given name. Latin languages: "{0} {1}".
- `name.sur.*`, `name.given.*`, `name.given2.*`: Chinese name characters for generated disciples. Non-CJK: romanize with pinyin — `name.sur.*` and `name.given.*` capitalized ("Yun", "Ruo"), `name.given2.*` lowercase ("chen") because it is appended to the first given syllable ("Ruochen"). ru: Palladius Cyrillic (Юнь / Жо / чэнь). th/ko/ja: transliterate into your script (ko: Hanja reading in Hangul, ja: keep the kanji). zh-Hant: Traditional characters.
- Single-glyph keys (drawn inside small circles ~30 px): `art.002` 雷 (sigil), `art.003`–`art.009` map node glyphs 起 斗 奇 宝 憩 精 王, `art.010`–`art.014` element badges 金木水火土, `art.015` 丹 (furnace), `dlg.030`–`dlg.036` monster-type badges. Non-CJK: 1–2 characters max (e.g. en: S, F, ?, $, R, E, B / Me Wo Wa Fi Ea; or a single symbol). CJK: one character.
- Seal stamps (`ui.007`, `ui.016`, `ui.022`, `ui.030`, `ui.040`, `ui.055`, `mini.022`, `mini.038`, `mini.039`, `dlg.064`): very short, 1–2 words, ≤12 Latin characters.
- `tab.001`–`tab.007`, `ui.022` are the 8 tab labels (≈70 px each): one short word.
- `title.name` = game title ("Cloudstair: Seeking the Dao" in en). `title.sub` = subtitle.
- Strings that contain spaced-out Chinese ("一 念 起 · 云 阶 万 级") are decorative taglines: translate the meaning, no artificial letter spacing in non-CJK languages.
- `sep.list` "，" (list separator in loot lines) → ", " in Latin languages; `sep.enum` "、" → ", ".
- `dlg.lang` is the language-section title; keep the " / Language" part only if natural (e.g. "Sprache / Language").

## Output
Write `lang/<code>.json`. Then append a section to `lang/glossary-<code>.md` with your realm ladder (10 realms, 4 stages) and ~30 key terms (from the English canon table). Finally validate with:

    cd /Users/qq/Desktop/game/wuwei && python3 ../tools/lang.py check client/src

Your language must show `missing 0  extra 0  placeholder 0`. Also run
`python3 ../common/platform/tools/loc.py check lang --base zh-Hans --langs <code>` and fix any reported leftover-CJK / empty / length issues.
