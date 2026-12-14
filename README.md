# tigr-share

Share text, a URL or a file from Tigr. Android gets the system send intent, Windows copies to the clipboard, and a stub returns `False` elsewhere. Ported from [`tauri-plugin-share`](https://github.com/tauri-apps/tauri-plugin-share) (MIT/Apache-2.0). The verified target is Windows x64.

## Install

```sh
daomai install tigr-share
```

## Quick start

This copies the text and URL to the Windows clipboard, replacing what is there.

```tigr
from share_windows import share, ShareContent

def main() -> None:
    c = ShareContent()
    c.text = "Hello from Tigr"
    c.url = "https://example.com"
    print(share(c))    # True when the clipboard was written

main()
```

Do not pass untrusted text to `share_windows`: some quote characters let it run PowerShell commands. See [Windows](share/docs/windows.md#untrusted-text).

## Imports

| Import | Gives | Page |
|---|---|---|
| `share_windows` | `share`, `can_share`, `ShareContent`: clipboard | [Windows](share/docs/windows.md) |
| `share_android` | `share`, `can_share`, `ShareContent`: `am start` (needs `tigr-posix`) | [Android](share/docs/android.md) |
| `share_stub` | `share`, `can_share`, `ShareContent`: always `False` | [Sharing](share/docs/sharing.md#other-platforms) |
| `tigr_share` | `ShareContent`, `can_share`: portable, no dependency | [Sharing](share/docs/sharing.md#portable-check) |
| `share` | the same as `tigr_share`; not in v0.1.1, comes with the next release | [Sharing](share/docs/sharing.md#portable-check) |

Full index: [share/docs/README.md](share/docs/README.md). Licence: [MIT](share/LICENSE-MIT) or [Apache-2.0](share/LICENSE-APACHE); upstream notice in [LICENSE-UPSTREAM](share/LICENSE-UPSTREAM).
