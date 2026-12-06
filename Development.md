# Development

## Layout

| Path | Contents |
|---|---|
| `src/core` | The `.po` parser and writer, the checks, the glossary and the translation memory. Qt Core only. |
| `src/app` | The KXMLGUI main window and the entry list model |
| `src/cli` | `po-review-check` |
| `autotests` | QtTest tests and test data |
| `data/icons` | The logo and app icons |

## Tests

```sh
cmake -B build -G Ninja
cmake --build build
QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure
```

There are unit tests for the parser, checks, glossary, translation memory, entry model and CLI, plus GUI tests that
use the window like a person: clicking rows, tabs and toolbar buttons, typing, keyboard shortcuts, and answering file
and save dialogs.

CI (GitHub Actions, Fedora container) builds with `--coverage` and fails if line coverage drops below 100%. To see
coverage locally:

```sh
cmake -B build-cov -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS=--coverage
cmake --build build-cov
QT_QPA_PLATFORM=offscreen ctest --test-dir build-cov
gcovr -r . --filter src/ --exclude src/app/main.cpp --merge-lines build-cov
```

## The writer

Each entry remembers the lines it came from. Saving copies unchanged entries line for line and rewrites only the
`msgstr` lines (and the `#,` flags line when the fuzzy flag changes) of edited ones, wrapped like gettext does.
Line endings and a byte-order mark are kept.
