# Android

`share_android` runs `am start` with the `android.intent.action.SEND` action. `am` must be on `PATH`. `share` returns `True` when `am` starts and exits with code 0; this does not tell you whether the user finished sharing. `can_share()` always returns `True`.

This backend has not been verified on an Android device.

## Extra modules

The backend uses `tigr-process`, whose Linux adapter imports `posix`, `posix_proc` and `posix_const` from [`tigr-posix`](https://github.com/conkiubebong/tigr-posix). `tigr-share` does not declare `tigr-posix` as a dependency, and `tigr-posix` lists no release yet. Build with a checkout of it on the search path:

```sh
daomai build app.tg -o app --target=linux --path path/to/tigr-posix
```

## Example

```tigr
from share_android import share, ShareContent

def main() -> None:
    c = ShareContent()
    c.text = "Hello from Tigr"
    c.title = "My subject"
    print(share(c))

main()
```

## What is sent

| Fields set | MIME type (`-t`) | Extras |
|---|---|---|
| `text`, `url` or both | `text/plain` | `android.intent.extra.TEXT`: text, a newline, then the URL (or just the one that is set) |
| `file_path` | from the extension | `android.intent.extra.STREAM`: `file://` followed by the path |

`title`, when set, is added as `android.intent.extra.SUBJECT`. A non-empty `file_path` takes priority, and `text` and `url` are then not sent. With none of the three, `share` returns `False` without running `am`.

The path is used as written, without URL encoding.

## MIME types

The extension is matched case-sensitively.

| Extension | MIME type |
|---|---|
| `png` | `image/png` |
| `jpg`, `jpeg` | `image/jpeg` |
| `gif` | `image/gif` |
| `pdf` | `application/pdf` |
| `txt` | `text/plain` |
| anything else | `application/octet-stream` |
