![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger by **Zero HQ**. Choose an instance, create an account and exchange direct text on Android, Linux or Windows.

### 0.6.0 · Secret Chats

[Run a local instance](https://github.com/elsewire/standalone/tree/v0.6.0) · [Build for desktop](https://github.com/elsewire/desktop/tree/v0.6.0) · [Build for Android](https://github.com/elsewire/android/tree/v0.6.0) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v0.6.0) · [Component revisions](https://github.com/elsewire/standalone/releases/download/v0.6.0/components.json)

Pair two logins for end-to-end encrypted direct text. Exchange public cards in person or through an independently authenticated channel and verify both before sending. Each encrypted conversation stays separate from cloud history. Signing out, expiry or replacing the login ends access.

Cloud remains the default. Changing it affects new direct conversations only. Use Android for files, groups and channels. Already self-hosting? [Back up and upgrade the stack](https://github.com/elsewire/standalone/tree/v0.6.0#upgrade-to-060) before pairing.

| Component | Purpose |
| --- | --- |
| [Desktop](https://github.com/elsewire/desktop) | Send direct text on Linux and Windows with an encrypted local vault |
| [Android](https://github.com/elsewire/android) | Sign up, manage a profile, chat and share files |
| [libelsewire](https://github.com/elsewire/libelsewire) | Persist client state, retry transfers and synchronize messages |
| [Protocol](https://github.com/elsewire/protocol) | Define the Protobuf wire format |
| [Core](https://github.com/elsewire/server-core) | Route requests and limit traffic |
| [Identity](https://github.com/elsewire/server-identity) | Manage credentials, sessions and recovery |
| [Messaging](https://github.com/elsewire/server-messaging) | Store messages, enforce room and file access and track delivery |

### Testing and security

This source preview includes no hosted instance, public APK or desktop binaries. Use synthetic accounts and test files on a private host. The operator can read cloud messages and attachments and sees Secret Chat routing metadata, timing and sizes. Secret Chats have no external security audit or forward secrecy. See the [security limits](https://github.com/elsewire/standalone/tree/v0.6.0#secret-chats).

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
