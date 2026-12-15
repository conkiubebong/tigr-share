# Module map

## Capabilities

Distribution `tigr_share` exposes the following import names.

| Import | Capability | Platform |
|---|---|---|
| `share` | re-export of `tigr_share` (main folder; also holds licences and docs) | all |
| `tigr_share` | `ShareContent` struct; `can_share()` platform test | all |
| `share_android` | `share()`, `can_share()`, `ShareContent` via `am start` | android-arm64, android-armv7 |
| `share_windows` | `share()`, `can_share()`, `ShareContent` via clipboard | windows-x64 |
| `share_stub` | `share()` (always False), `can_share()` (always False), `ShareContent` | linux-x64, all |

## Public API

```python
class ShareContent:
    text: str       # plain text to share
    title: str      # optional subject / title
    url: str        # optional URL (appended to text when both set)
    file_path: str  # optional file to share (Android: ACTION_SEND + EXTRA_STREAM)

def share(content: ShareContent) -> bool   # True when am start / clipboard write exits 0
def can_share() -> bool                    # True on Android; False on Windows/Linux
```

`share()` exists only in the three backend modules, and each declares its own `ShareContent`.

## Source ownership

Ported from `tauri-plugin-share` (MIT/Apache-2.0).
See [LICENSE-UPSTREAM](LICENSE-UPSTREAM) for the upstream copyright notice.

## Dependencies

- `share`, `tigr_share`: none (only `fs` standard library)
- `share_android`: `tigr_process` (proc_command, proc_linux), which imports `tigr_posix` (not declared in update.json)
- `share_windows`: `tigr_process` (proc_command, proc_windows)
- `share_stub`: none
