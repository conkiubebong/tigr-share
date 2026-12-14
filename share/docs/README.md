# tigr-share documentation

| Page | Contents |
|---|---|
| [Sharing](sharing.md) | choosing a backend, `ShareContent`, the portable check, other platforms |
| [Windows](windows.md) | clipboard behaviour, messages, untrusted text |
| [Android](android.md) | the intent that is sent, MIME types, extra modules needed |

## Platforms

| Platform | Backend | State |
|---|---|---|
| Windows x64 | `share_windows` | verified target |
| Android (arm64, armv7) | `share_android` | not verified on a device |
| Linux and others | `share_stub` | always returns `False` |

There is no iOS backend.
