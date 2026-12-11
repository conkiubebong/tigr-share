# tigr-share

OS share sheet for Android, iOS and Windows.

Ported from [`tauri-plugin-share`](https://github.com/tauri-apps/tauri-plugin-share) (MIT/Apache-2.0).

## Install

```sh
daomai install tigr-share
```

## Import

Pick the backend for your target platform.

### Android (android-arm64, android-armv7)

```python
from share_android import share, can_share, ShareContent

c = ShareContent()
c.text = "Hello from Tigr"
c.title = "My subject"
ok = share(c)   # True when am start exits 0
print(can_share())   # True
```

### Windows (windows-x64)

```python
from share_windows import share, can_share, ShareContent

c = ShareContent()
c.text = "Hello from Tigr"
ok = share(c)   # copies to clipboard; prints "[share] Text copied to clipboard."
print(can_share())   # False — no native share sheet, clipboard only
```

### Platform-agnostic (struct + can_share only)

```python
from tigr_share import ShareContent, can_share

c = ShareContent()
c.text = "Hello"
c.url = "https://example.com"
print(can_share())   # True on Android, False elsewhere
```

### Linux / unknown (stub)

```python
from share_stub import share, can_share, ShareContent

c = ShareContent()
c.text = "Hello"
ok = share(c)        # always False
print(can_share())   # always False
```

## ShareContent fields

| Field | Type | Description |
|---|---|---|
| `text` | `str` | Plain text to share |
| `title` | `str` | Optional subject / title (Android: `EXTRA_SUBJECT`) |
| `url` | `str` | Optional URL (appended to text with a newline when both are set) |
| `file_path` | `str` | Optional file to share (Android only: `ACTION_SEND` + `EXTRA_STREAM`) |

## Platform notes

**Android**: fires `android.intent.action.SEND` via `am start`.  The `am`
activity-manager tool must be on PATH, which is always true for user-space
processes on AOSP.

**Windows**: there is no native command-line share sheet.  The module falls
back to copying the text (or file path) to the clipboard via
`powershell Set-Clipboard` and printing a notification line.
`can_share()` returns `False` on Windows to signal this.

**Linux**: stub only.  Returns `False` for every call.

## Origin

Ported from `tauri-plugin-share` (MIT/Apache-2.0).
See `LICENSE-UPSTREAM` for the upstream copyright notice.
