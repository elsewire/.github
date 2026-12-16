![Elsewire](./elsewire.svg)

**Elsewire** is a self-hosted messenger for Android by **Zero HQ**. Run an instance, invite a friend to the same server and exchange direct messages.

### Awakening · 0.1.0 source preview

[Run a local instance](https://github.com/elsewire/standalone) · [Build for Android](https://github.com/elsewire/android) · [Explore the protocol](https://github.com/elsewire/protocol)

Start with two Android emulators. Create two accounts using the local test mailbox, choose usernames and look up the other account. Send a message while the recipient is offline, then reconnect to check delivery.

| Component | Purpose |
| --- | --- |
| [Android](https://github.com/elsewire/android) | Sign up, manage a profile and chat |
| [libelsewire](https://github.com/elsewire/libelsewire) | Persist client state, retry sends and synchronize messages |
| [Core](https://github.com/elsewire/server-core) | Route requests and limit traffic |
| [Identity](https://github.com/elsewire/server-identity) | Verify email addresses and manage sessions |
| [Messaging](https://github.com/elsewire/server-messaging) | Store direct messages and track delivery |

### Testing and security

Use synthetic accounts on a private host. The server operator can read messages. This preview has no end-to-end encryption or production push delivery.

[Report a vulnerability privately](https://github.com/elsewire/.github/security/advisories/new). Please keep sensitive details out of public issues.
