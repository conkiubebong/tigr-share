# Windows

`share_windows` does not open a share sheet. It copies to the clipboard by running `powershell -NoProfile -NonInteractive -Command "Set-Clipboard -Value '...'"`, so `can_share()` returns `False`. It uses `tigr-process`.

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

Do not pass text, URLs or paths that someone else controls. The module doubles the ASCII apostrophe `'`, but PowerShell also treats typographic single quotes such as U+2019 as quote characters, and those are not escaped. Text containing one can end the string early and run the rest as PowerShell commands. Even harmless text with such a quote may be cut short or fail.

If your input can contain them, replace U+2018, U+2019, U+201A and U+201B before calling `share`.
