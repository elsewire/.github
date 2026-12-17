![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger by **Zero HQ**. Choose an instance, create an account and send direct text. Use Android for files, groups and channels.

### 1.0.0 · Single-host server pre-release

[Run a local instance](https://github.com/elsewire/standalone/tree/v1.0.0#start) · [Upgrade from 0.9.0](https://github.com/elsewire/standalone/tree/v1.0.0#upgrade-to-100) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v1.0.0) · [Component revisions](https://github.com/elsewire/standalone/releases/download/v1.0.0/components.json)

Build all three services from source and run them on one Linux host with Docker Compose. The upgrade keeps both database schemas. In the upgrade test, a [bot](https://github.com/elsewire/standalone/blob/v1.0.0/BOTS.md) retrieved an unconfirmed message after the switch and replied to the original Android session.

Both clients remain previews. The full Linux application exchanged cloud and Secret Chat messages with the Android emulator and reconnected a relay call after a server outage. The Windows worker under Wine exchanged text with both platforms. A full Windows application exchange and physical audio checks remain open.

| Source | Purpose |
| --- | --- |
| [Standalone 1.0.0](https://github.com/elsewire/standalone/tree/v1.0.0) | Set up, verify and recover a private instance |
| [Core 1.0.0](https://github.com/elsewire/server-core/tree/v1.0.0) | Route client and bot requests, limit traffic and relay voice packets |
| [Identity 1.0.0](https://github.com/elsewire/server-identity/tree/v1.0.0) | Manage credentials, sessions, bot ownership and recovery |
| [Messaging 1.0.0](https://github.com/elsewire/server-messaging/tree/v1.0.0) | Store messages and bot updates, enforce room and file access and track delivery |
| [Desktop 1.0.0](https://github.com/elsewire/desktop/tree/v1.0.0) | Build the Linux and Windows interface and local vault worker |
| [Android 0.7.0](https://github.com/elsewire/android/tree/v0.7.0) | Sign up, manage a profile, chat, call and share files |
| [libelsewire 0.7.0](https://github.com/elsewire/libelsewire/tree/v0.7.0) | Persist client state, retry transfers and synchronize messages |
| [Protocol 0.7.0](https://github.com/elsewire/protocol/tree/v0.7.0) | Define the Protobuf wire format |

### Testing and security

Use synthetic accounts and files on a private host. There is no hosted service or public binary. The operator can read cloud messages and attachments and sees Secret Chat routing metadata, timing and sizes. Secret Chat text lacks forward secrecy. Neither text nor voice has had an external security audit. See the [security limits](https://github.com/elsewire/standalone/tree/v1.0.0#secret-chats).

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
