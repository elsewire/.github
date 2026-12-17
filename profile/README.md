![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger by **Zero HQ**. Choose an instance, create an account and send direct text. Use Android for files, groups and channels.

### 0.9.0 · Stability and recovery

[Run a local instance](https://github.com/elsewire/standalone/tree/v0.9.0) · [Build for Android](https://github.com/elsewire/android/tree/v0.7.0) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v0.9.0) · [Component revisions](https://github.com/elsewire/standalone/releases/download/v0.9.0/components.json)

[Upgrade from 0.8.0](https://github.com/elsewire/standalone/tree/v0.9.0#upgrade-to-090) without changing database schemas. In the upgrade test, a bot picked up an unconfirmed Android message and replied. The reply reached the original session without another sign-in. [Try the Bot API](https://github.com/elsewire/standalone/blob/v0.9.0/BOTS.md) on your own instance.

[Desktop](https://github.com/elsewire/desktop/tree/v0.9.0) uses less memory when opening large vaults and can retry cloud messages while the Secret Chat inbox is offline. The preview adapts Telegram Desktop 7.5.3 to Elsewire with a local Rust worker. The Linux worker sent text to Android. The full Windows application and physical audio remain unverified.

| Component | Purpose |
| --- | --- |
| [Desktop](https://github.com/elsewire/desktop) | Native interface and encrypted local vault for Linux and Windows |
| [Android](https://github.com/elsewire/android) | Sign up, manage a profile, chat, call and share files |
| [libelsewire](https://github.com/elsewire/libelsewire) | Persist client state, retry transfers and synchronize messages |
| [Protocol](https://github.com/elsewire/protocol) | Define the Protobuf wire format |
| [Core](https://github.com/elsewire/server-core) | Route client and bot requests, limit traffic and relay voice packets |
| [Identity](https://github.com/elsewire/server-identity) | Manage credentials, sessions, bot ownership and recovery |
| [Messaging](https://github.com/elsewire/server-messaging) | Store messages and bot updates, enforce room and file access and track delivery |

### Testing and security

This source preview includes no hosted instance, public APK or desktop binaries. Use synthetic accounts and files on a private host. The operator can read cloud messages and attachments and sees Secret Chat routing metadata, timing and sizes. Secret Chat text lacks forward secrecy. Neither text nor voice has had an external security audit. See the [security limits](https://github.com/elsewire/standalone/tree/v0.9.0#secret-chats).

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
