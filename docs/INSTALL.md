# Installing carddown

## Homebrew (macOS & Linux)

```bash
brew install martintrojer/tap/carddown
```

## Debian / Ubuntu (APT)

```bash
curl -fsSL https://martintrojer.github.io/apt/martintrojer.gpg | sudo tee /usr/share/keyrings/martintrojer.gpg >/dev/null
cat <<'EOF' | sudo tee /etc/apt/sources.list.d/martintrojer.sources >/dev/null
Types: deb
URIs: https://martintrojer.github.io/apt
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/martintrojer.gpg
EOF
sudo apt update && sudo apt install carddown
```

## Arch Linux (Pacman)

```bash
curl -fsSL https://martintrojer.github.io/arch/martintrojer.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key 93E2ECB818B105C553936FE2D588210C663CD427
cat <<'EOF' | sudo tee -a /etc/pacman.conf >/dev/null

[martintrojer]
Server = https://martintrojer.github.io/arch/$arch
EOF
sudo pacman -Syu carddown
```

## Fedora / EPEL (Copr)

```bash
sudo dnf copr enable martintrojer/carddown
sudo dnf install carddown
```

## Cargo & mise

```bash
mise use github:martintrojer/carddown
cargo install carddown
```
