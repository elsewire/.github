![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger by **Zero HQ**. Choose an instance, create an account and exchange direct text on Android, Linux or Windows.

### 0.7.0 · Voice calls

[Run a local instance](https://github.com/elsewire/standalone/tree/v0.7.0) · [Build for desktop](https://github.com/elsewire/desktop/tree/v0.7.0) · [Build for Android](https://github.com/elsewire/android/tree/v0.7.0) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v0.7.0) · [Component revisions](https://github.com/elsewire/standalone/releases/download/v0.7.0/components.json)

[Call a paired device](https://github.com/elsewire/standalone/tree/v0.7.0#voice-calls) from a Secret Chat. Verify both public cards through an independent channel and keep the chat in the foreground on both devices. Desktop must stay in focus.

Encrypted audio starts on your server’s relay. Only mutual voice contact consent allows the devices to share local IP addresses and try direct UDP on a compatible local network. Direct calls still need the server. Use headphones and expect interruptions on slow links.

Cloud remains the default. Use Android for files, groups and channels. Already self-hosting? [Back up and upgrade the stack](https://github.com/elsewire/standalone/tree/v0.7.0#upgrade-to-070) before calling.

| Component | Purpose |
| --- | --- |
| [Desktop](https://github.com/elsewire/desktop) | Chat and call on Linux and Windows with an encrypted local vault |
| [Android](https://github.com/elsewire/android) | Sign up, manage a profile, chat, call and share files |
| [libelsewire](https://github.com/elsewire/libelsewire) | Persist client state, retry transfers and synchronize messages |
| [Protocol](https://github.com/elsewire/protocol) | Define the Protobuf wire format |
| [Core](https://github.com/elsewire/server-core) | Route requests, limit traffic and relay voice packets |
| [Identity](https://github.com/elsewire/server-identity) | Manage credentials, sessions and recovery |
| [Messaging](https://github.com/elsewire/server-messaging) | Store messages, enforce room and file access and track delivery |

### Testing and security

This source preview includes no hosted instance, public APK or desktop binaries. Use synthetic accounts and test files on a private host. The operator can read cloud messages and attachments and sees Secret Chat routing metadata, timing and sizes. Secret Chat text lacks forward secrecy. Neither text nor voice has had an external security audit. See the [security limits](https://github.com/elsewire/standalone/tree/v0.7.0#secret-chats).

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
