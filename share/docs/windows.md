# Windows

`share_windows` does not open a share sheet. It copies to the clipboard by running `powershell -NoProfile -NonInteractive -Command "Set-Clipboard -Value $env:TIGR_SHARE_TEXT"`, so `can_share()` returns `False`. It uses `tigr-process`.

## What is copied

| Fields set | Clipboard | Printed on success |
|---|---|---|
| `text`, `url` or both | text, a newline, then the URL (or just the one that is set) | `[share] Text copied to clipboard.` |
| the same, with `title` | the same | `[share] '<title>' copied to clipboard.` |
| only `file_path` | the path itself, not the file | `[share] File path copied to clipboard: <path>` |
| none of `text`, `url`, `file_path` | unchanged | nothing |

`share` returns `True` when PowerShell starts and exits with code 0, and `False` otherwise.

```tigr
from share_windows import share, can_share, ShareContent

def main() -> None:
    c = ShareContent()
    c.text = "it's ready"
    c.title = "Report"
    print(share(c))        # [share] 'Report' copied to clipboard.  then True
    print(can_share())     # False

main()
```

## Untrusted text

The text, URL or path goes to PowerShell in the environment variable `TIGR_SHARE_TEXT` of the child process. The command itself never changes, so nothing you pass is run as PowerShell, and quotes, `$`, backticks and line breaks are copied as they are.

`share` returns `False` and leaves the clipboard unchanged when the string holds a NUL character.

**Release v0.1.1 and earlier do not have this fix.** There, typographic single quotes (U+2018, U+2019, U+201A, U+201B) end the string early and the rest runs as PowerShell commands. With those releases, do not pass text, URLs or paths that someone else controls.

## Test

From the repository folder, with `<tigr-process>` the folder of that module. The test overwrites the clipboard.

```sh
daomai run --path . --path <tigr-process> tests/test_share_windows.tg
```
