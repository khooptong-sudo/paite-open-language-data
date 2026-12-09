# Paite books

The text of books whose authors shared them with Paite Daily and agreed that the text may be in the open dataset. 4 books, 2742 passages.

- **Source:** books shared by their authors on Paite Daily (https://paite.lamkalabs.com/books).
- **Licence:** CC BY 4.0 (`CC-BY-4.0`), as each author agreed. Each line also carries its own `licence` and `credit`.
- **Credit:** use the `credit` field of the line you use, for example: "Ta'nglai Lumsuang (Rock of Ages)" by Vungzamuan Valte (2014), Paite Open Language Data via Paite Daily (paite.lamkalabs.com), CC BY 4.0

## How it was gathered

An author gave Paite Daily the book's PDF. A reviewer recorded whether the author agreed to the open dataset, and a second reviewer approved the book. The text was taken from the PDF, or for a scanned book read off the page pictures by an AI model (`text_from: "ai-read-scan"`; expect some reading mistakes), and cut into passages of up to about 4,000 characters. `locator` gives the page. **The original PDF files are not part of this dataset and are not downloadable**, by the authors' wish; `url` points to the book's reading page on Paite Daily when the author allowed online reading.

This folder is rebuilt from the site every night.

## Files

- `books.jsonl`: one line per book. Fields: `id`, `title`, `author`, `year`, `language` (`pck` Paite, `en` English, `mixed`), `pages`, `text_from`, `url`, `rights_note`, `licence`, `credit`, `passages`.
- `passages.jsonl`: one line per passage. Fields: `id` (`book:<book>:<ordinal>`), `book`, `ordinal`, `locator`, `language`, `text`, `licence`, `credit`.

## Books

| id | Title | Author | Year | Language | Pages | Passages |
|---|---|---|---|---|---|---|
| book:1 | Ta'nglai Lumsuang (Rock of Ages) | Vungzamuan Valte | 2014 | pck | 280 | 1078 |
| book:2 | Dohtam Lunggel | Vungzamuan Valte | 2019 | pck | 416 | 908 |
| book:4 | The Paites | Dr. Th. Siamkhum | 2013 | en | 279 | 544 |
| book:5 | Awlmohhau Tuallenna | Pauzagin Tonsing | 2015 | pck | 123 | 212 |
