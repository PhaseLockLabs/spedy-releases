# SPEdy Releases

Public release artifacts for **spedyctl**, the SPEdy 100 command-line configuration tool.

[View releases →](https://github.com/PhaseLockLabs/spedy-releases/releases)

## Install

### Homebrew (macOS)

```bash
brew install PhaseLockLabs/tap/spedyctl
```

### APT (Ubuntu 22.04+, Debian bookworm+)

```bash
curl -fsSL https://phaselocklabs.github.io/spedy-releases/spedy-archive-key.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/spedy-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/spedy-archive-keyring.gpg] https://phaselocklabs.github.io/spedy-releases stable main" \
  | sudo tee /etc/apt/sources.list.d/spedy.list
sudo apt update
sudo apt install spedyctl
```

## Verify

```bash
spedyctl --version
```
