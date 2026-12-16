![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger by **Zero HQ**. Choose an instance, create an account and exchange direct text on Android, Linux or Windows.

### 0.5.0 · Desktop

[Run a local instance](https://github.com/elsewire/standalone/tree/v0.5.0) · [Build for desktop](https://github.com/elsewire/desktop/tree/v0.5.0) · [Build for Android](https://github.com/elsewire/android/tree/v0.4.0) · [Release notes](https://github.com/elsewire/standalone/releases/tag/v0.5.0) · [Component revisions](https://github.com/elsewire/standalone/releases/download/v0.5.0/components.json)

The new desktop client works with existing 0.4.0 servers and Android accounts. Find a username, send a message and retry pending text after reconnecting. Use Android for files, private groups and channels.

We tested all six directions between an Android emulator, Ubuntu 26.04 on X11 under KVM and a Windows GNU build under Wine 10. The [Windows x64 workflow](https://github.com/elsewire/desktop/actions/runs/49917639656) passed 30 tests and built the MSVC client. Interactive testing on native Windows is still pending.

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

This source preview includes no hosted instance, public APK or desktop binaries. Use synthetic accounts and test files on a private host. The operator can read messages and attachments. There is no end-to-end encryption or production push delivery.

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
