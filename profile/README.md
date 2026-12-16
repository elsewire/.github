![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger for Android by **Zero HQ**. Choose a server, create a profile and exchange messages and files with other accounts on that instance.

### 0.2.0 · Media, files and synchronization

[Run a local instance](https://github.com/elsewire/standalone) · [Build for Android](https://github.com/elsewire/android) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v0.2.0)

Try it with two Android emulators and the local test mailbox. Find the other account by username, tap the paperclip and choose a file. Sign in on another device with the same account to catch up and save a copy. Photos and videos travel as documents.

| Component | Purpose |
| --- | --- |
| [Android](https://github.com/elsewire/android) | Sign up, manage a profile, chat and share files |
| [libelsewire](https://github.com/elsewire/libelsewire) | Persist client state, retry transfers and synchronize messages |
| [Protocol](https://github.com/elsewire/protocol) | Define the Protobuf wire format |
| [Core](https://github.com/elsewire/server-core) | Route requests and limit traffic |
| [Identity](https://github.com/elsewire/server-identity) | Verify email addresses and manage sessions |
| [Messaging](https://github.com/elsewire/server-messaging) | Store messages, check file access and track delivery |

### Testing and security

This source preview includes no hosted instance or public APK. Use synthetic accounts and test files on a private host. The operator can read messages and attachments. The app synchronizes in the foreground and has no end-to-end encryption or production push delivery.

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
