# Checks

Each check has an id, used by the command-line tool. Errors are definite mistakes; warnings are
worth a look.

| Id | Name | Finds | Fix |
|---|---|---|---|
| `placeholders` | Placeholders | Placeholders missing from the translation or not in the source (error) | |
| `plural-forms` | Plural forms | Wrong number of plural forms (error), empty forms, a missing `Plural-Forms` header | |
| `bidi-marks` | Direction marks | Invisible direction marks the source does not have; unclosed embeddings or isolates (error) | Yes |
| `script-mix` | Arabic and Urdu letters | Arabic letters in Urdu or Persian text, Urdu letters in Arabic text | Yes |
| `edge-whitespace` | Leading and trailing whitespace | A leading or trailing space or newline in only one of source and translation | |
| `glossary` | Glossary | A glossary term in the source whose approved translation is not used | |

## Placeholders

The placeholder style comes from the entry's flags:

- `qt-format`, `kde-format` or no format flag: `%1`, `%L1`
- `c-format`: printf placeholders such as `%s`, `%d`, `%.2f`
- `python-format`: printf plus named ones such as `%(name)s`
- `python-brace-format`: `{name}`

Order does not matter. In plural entries, one form may leave out a placeholder (for example "one file" instead of
"%1 file"), as long as some form uses it.

## Arabic and Urdu letters

The rules depend on the file's `Language` header:

- **Urdu (ur):** ي and ى → ی, ك → ک, ه → ہ or ھ, ة → ۃ, Arabic-Indic digits → Extended Arabic-Indic digits
- **Persian (fa):** ي and ى → ی, ك → ک, digits as for Urdu
- **Arabic (ar):** the reverse, plus Urdu-only letters such as ے, ٹ, ڈ, ڑ, ں

The batch fix only changes letters with a single correct replacement; ه in Urdu can be ہ or ھ, so it is left for
you.
