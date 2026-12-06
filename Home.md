<p align="center"><img src="images/logo.png" width="160" alt="PO Review Studio logo"></p>

# PO Review Studio

PO Review Studio is a desktop tool for reviewing gettext `.po` translation files. It is built with Qt 6 and KDE
Frameworks 6 and runs on Linux and Windows.

It finds the mistakes reviewers usually look for by eye:

- placeholders that are missing or were added (`%1`, `%s`, `{name}`)
- wrong or empty plural forms
- invisible right-to-left marks and unclosed direction controls
- Arabic letters typed in Urdu or Persian text, and the other way round
- leading and trailing spaces or newlines that differ from the source
- glossary terms that were not used

It also suggests earlier translations from a folder of `.po` files (translation memory), and has a command-line
tool, `po-review-check`, for CI.

![Main window](images/main-window.png)

## Pages

- [[Installation]]
- [[User Guide]]
- [[Checks]]
- [[Glossary and Translation Memory]]
- [[Command Line]]
- [[Development]]
