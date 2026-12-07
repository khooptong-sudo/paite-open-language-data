# Paite Wiki sources

Texts the [Paite Wiki](https://paite.lamkalabs.com/wiki) is built on, with every passage the wiki can quote. 4 sources, 122 passages.

- **Source:** Paite Daily (https://paite.lamkalabs.com), the Paite Wiki's approved sources.
- **Licence:** CC BY 4.0 (`CC-BY-4.0`). Each line also carries its own `licence` and `credit`.
- **Credit:** use the `credit` field of the line you use, for example: "Paite Te Kuate Ahi Ua? (Original)" by Vungzamuan Valte (December, 2026), Paite Open Language Data via Paite Daily (paite.lamkalabs.com), CC BY 4.0

## How it was gathered

Someone added each source on Paite Daily, and a second reviewer approved it before the wiki could use it. Only sources whose rights holder agreed that the text may be shared openly are here (`exportable = 1`). Pieces written on Paite Daily's Laikung Pa'n page are shared by their writers under CC BY 4.0. The text was cut into passages of up to about 4,000 characters; `locator` says where a passage sits in its source (a page or a heading). The site's own reviewed sentence pairs are not repeated here: they are in `community/`. Wiki articles written by AI are not included.

This folder is rebuilt from the site every night. A source that is withdrawn disappears on the next run.

## Files

- `sources.jsonl`: one line per source. Fields: `id`, `translation_of` (the `id` of the source this one translates, so the two are the same piece in two languages; otherwise null), `kind`, `title`, `author`, `publisher`, `year`, `language` (`pck` Paite, `en` English, `mixed`), `url`, `rights`, `rights_note`, `licence`, `credit`, `passages`.
- `passages.jsonl`: one line per passage. Fields: `id` (`wiki:<source>:<ordinal>`), `source`, `ordinal`, `locator`, `language`, `text`, `licence`, `credit`.

## Sources

| id | Title | Author | Year | Kind | Language | Passages |
|---|---|---|---|---|---|---|
| wiki:3404 | Paite Te Kuate Ahi Ua? (Original) | Vungzamuan Valte | December, 2026 | article | en | 50 |
| wiki:3598 | LAMKA VS. CHURACHANDPUR: INDIGENOUS NAME VS. IMPOSED TITLE, WHICH CAME FIRST? | Vungzamuan Valte |  | article | en | 9 |
| wiki:3627 | PAITE TE KUATE AHI UA! (Paite - Original) | Vungzamuan Valte |  | article | pck | 41 |
| wiki:3799 | Mualpi Khua Ah | Khamzasawm Guite | 2018 | article | pck | 22 |
