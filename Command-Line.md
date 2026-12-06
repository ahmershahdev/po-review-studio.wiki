# Command Line

`po-review-check` runs the same checks without the GUI.

```
po-review-check [options] paths...
```

Paths can be files or folders; folders are searched for `.po` files.

| Option | Meaning |
|---|---|
| `--format text\|json\|github\|gitlab` | Output format (default `text`) |
| `--fail-on warning\|error\|never` | Lowest severity that makes the exit code 1 (default `error`) |
| `--checks <ids>` | Run only these checks, comma-separated |
| `--glossary <file>` | Add the glossary check with this TBX file |
| `--fix <ids>` | Apply these checks' fixes and save before checking |
| `--list-checks` | List the checks and exit |

Exit codes: **0** nothing at or above `--fail-on`, **1** something was found, **2** a usage error or a file that
could not be read.

## Example

```
$ po-review-check --glossary terms.tbx ur.po
ur.po:8: warning: ي (U+064A) is not used in Urdu; use ی (U+06CC). [script-mix]
ur.po:8: warning: ك (U+0643) is not used in Urdu; use ک (U+06A9). [script-mix]
ur.po:8: warning: “file” is translated as فائل in the glossary. [glossary]
ur.po:11: error: Missing in the translation: %2 [placeholders]
ur.po:14: warning: Invisible right-to-left mark (U+200F) that the source does not have. [bidi-marks]
ur.po:27: warning: The source ends with a newline but the translation does not. [edge-whitespace]
1 error, 5 warnings in 1 file
```

## In CI

GitHub Actions, with annotations on the changed lines:

```yaml
- run: po-review-check --format github po/
```

GitLab, as a Code Quality report:

```yaml
po-check:
  script:
    - po-review-check --format gitlab po/ > gl-code-quality-report.json
  artifacts:
    reports:
      codequality: gl-code-quality-report.json
```
