# Pleb Client
> **This project is no longer maintained.** Development stopped in December 2025. For a maintained native Linux Nostr client, use [Gossip](https://github.com/mikedilger/gossip). Existing releases remain available on the [Releases](https://github.com/PlebOne/Pleb-Client/releases) page.


A native Nostr client for Linux built with Qt/QML and Rust.

## Features

- **Feeds**: Following, replies, and global timeline with reply/repost counts
- **Reads**: Long-form articles (NIP-23) with rich content formatting
- **Article Composer**: Full-featured editor with drafts, zen mode, and markdown support
- **Direct Messages**: NIP-04 encrypted conversations with categorized inbox
- **Notifications**: Mentions, replies, zaps, and follows with polling updates
- **Search**: Find users and notes with fuzzy matching and time range filtering (24h/7d/30d/90d)
- **Profiles**: View and edit your profile, see followers/following
- **Relays**: Manage relay connections with outbox model support
- **Zaps**: Send zaps via Nostr Wallet Connect (NWC)
- **Media**: Embedded images, video playback, link previews, and animated GIFs
- **GIF Support**: Search Tenor for GIFs with privacy-preserving re-upload to NIP-96 servers
- **Keyboard Navigation**: Navigate feeds with j/k keys, vim-style shortcuts

## Installation

### Binary

Download the latest release from the [releases page](https://github.com/PlebOne/Pleb-Client/releases).

**Tarball**
```bash
tar xzf pleb-client-0.1.3-linux-x86_64.tar.gz
./pleb_client_qt
```

**Debian/Ubuntu**
```bash
sudo dpkg -i pleb-client_0.1.3_amd64.deb
```

**Fedora/RHEL**
```bash
sudo dnf install pleb-client-0.1.3-1.fc43.x86_64.rpm
```

**Flatpak**
```bash
flatpak install one.pleb.PlebClient-0.1.3.flatpak
```

### Building from Source

Requirements:
- Rust 1.70+
- Qt 6.x development libraries
- Clang/LLVM

```bash
git clone https://github.com/PlebOne/Pleb-Client.git
cd Pleb-Client
cargo build --release
./target/release/pleb_client_qt
```

#### Fedora Build Dependencies

```bash
sudo dnf install qt6-qtbase-devel qt6-qtdeclarative-devel qt6-qtmultimedia-devel clang-devel
```

#### Ubuntu Build Dependencies

```bash
sudo apt install qt6-base-dev qt6-declarative-dev qt6-multimedia-dev libclang-dev
```

## Usage

### Login

Enter your nsec (private key) and set a password to encrypt it locally. The key is stored in your system keyring.

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| j / Down | Next post |
| k / Up | Previous post |
| Enter | Open thread |
| Escape | Back / Clear search |
| r | Refresh feed |
| n | New post |
| / | Focus search |
| ? | Show shortcuts |

### Wallet Connect

To enable zaps, go to Settings and paste your NWC connection string from a compatible wallet (Alby, Mutiny, etc).

## Configuration

Config files are stored in:
- `~/.config/pleb-client/` (settings)
- `~/.local/share/pleb-client/` (database)

## Links

- Website: https://pleb.one
- Bug Reports: https://pleb.one/projects.html?id=e9ce79cf-6f96-498e-83fa-41f55a01f7aa
- Donations: https://pleb.one/donations.html

## License

MIT
