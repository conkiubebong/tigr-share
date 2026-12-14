# Sharing

## Choose a backend

You pick the backend with the import; nothing selects it at run time.

| Target | Import from |
|---|---|
| Windows | `share_windows` (see [Windows](windows.md)) |
| Android | `share_android` (see [Android](android.md)) |
| anything else | `share_stub` |

Import `share` and `ShareContent` from the same backend. Each backend declares its own `ShareContent`, and the compiler rejects one taken from another module.

## ShareContent

`ShareContent()` starts with every field set to `""`. Set at least one of `text`, `url` or `file_path`; otherwise `share` returns `False`.

| Field | Type | Meaning |
|---|---|---|
| `text` | `str` | plain text to share |
| `title` | `str` | optional title: the subject on Android, shown in the printed message on Windows |
| `url` | `str` | optional URL, appended to `text` after a newline when both are set |
| `file_path` | `str` | optional file: attached on Android; on Windows only the path is copied, and only when `text` and `url` are empty |

On Android, a non-empty `file_path` takes priority: `text` and `url` are not sent.

## Portable check

`tigr_share` has `ShareContent` and `can_share()` but no `share()`, and it needs no other module. `can_share()` returns `True` when `/system/build.prop` exists (Android) and `False` otherwise. The platform is detected once, when the module loads.

```tigr
from tigr_share import ShareContent, can_share

def main() -> None:
    c = ShareContent()
    c.text = "Hello"
    c.url = "https://example.com"
    print(can_share())    # True on Android, False elsewhere

main()
```

The import `share` re-exports the same two names. It is not part of release v0.1.1 and comes with the next one.

```tigr
from share import ShareContent, can_share

def main() -> None:
    c = ShareContent()
    c.title = "Subject"
    print(can_share())

main()
```

## What `can_share` means

It says whether the platform has a real share UI, not whether `share` will work.

| Import | `can_share()` |
|---|---|
| `share_android` | always `True` |
| `share_windows` | always `False`, although `share` can still write the clipboard |
| `share_stub` | always `False` |

## Other platforms

`share_stub` needs no other module. `share` returns `False` and does nothing, so you can handle the content yourself.

```tigr
from share_stub import share, can_share, ShareContent

def main() -> None:
    c = ShareContent()
    c.text = "Hello"
    print(can_share())    # False
    print(share(c))       # False

main()
```
