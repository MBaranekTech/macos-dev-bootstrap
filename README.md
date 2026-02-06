# macOS Dev Setup with Ansible for Apple Silicon (M1–M4)

Minimal, opinionated Ansible setup for provisioning a macOS development machine on **Apple Silicon (M1–M4)**.

**From zero to dev-ready macOS** — declarative developer environment automation.

## Goals

- No bloat
- Safe to run multiple times (idempotent)
- Only essential developer tooling
- Easy to understand and modify

---

## What This Setup Installs

### Xcode
- Xcode Command Line Tools (automatically)
- Full Xcode (optional, disabled by default)

### CLI & Developer Tools (via Homebrew)
- git
- gh (GitHub CLI)
- jq
- ripgrep
- fzf
- wget
- tree

### Runtimes
- Node.js
- Python 3.12

### Kubernetes Tooling
- kubectl
- helm

### Infrastructure as Code
- terraform
- terragrunt

---

## Supported Platform

- macOS on Apple Silicon (arm64)
- Tested on M-series Macs (M1–M4)
- Homebrew installed in `/opt/homebrew`

---

## Requirements

- macOS (Apple Silicon)
- sudo access
- Internet connection
- Apple ID **only if** you enable full Xcode installation

---

## Quick Start

### First Run (Bootstrap)
```bash
./bin/bootstrap
```

The bootstrap script will:
1. Install Xcode Command Line Tools (if not present)
2. Install pipx
3. Install Ansible via pipx
4. Install required Ansible collections
5. Run the Ansible playbook

**You'll be prompted for your sudo password** during installation (for Homebrew and system changes).

**Note:** If the Xcode installer UI appears, complete it and run `./bin/bootstrap` again.

---

## Apply Changes Again

After editing configuration:
```bash
./bin/apply
```

Safe to run anytime. Already installed tools will be skipped automatically.

---

## Customization

Edit `group_vars/all.yml` to:
- Add or remove Homebrew packages
- Add GUI apps (casks)
- Enable full Xcode installation

Example:
```yaml
---
install_full_xcode: true  # Set to true to install full Xcode

brew_packages:
  - git
  - gh
  - your-package-here

brew_casks:
  - visual-studio-code
  - docker
```

**Note:** Installing full Xcode requires you to be logged into the Mac App Store.

---

## Troubleshooting

### "command not found: ansible-galaxy" or "command not found: pipx"

The bootstrap script handles this automatically, but if you encounter PATH issues in a new terminal:
```bash
# For zsh (default on modern macOS)
echo 'export PATH="$HOME/.local/bin:$HOME/Library/Python/3.9/bin:$HOME/.local/pipx/venvs/ansible/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# For bash
echo 'export PATH="$HOME/.local/bin:$HOME/Library/Python/3.9/bin:$HOME/.local/pipx/venvs/ansible/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Sudo Password Required

The playbook requires sudo access to install Homebrew packages and make system changes. You'll be prompted once at the beginning.

### Clean Slate / Start Over
```bash
# Remove Ansible installation
pipx uninstall ansible

# Remove pipx
python3 -m pip uninstall pipx

# Run bootstrap again
./bin/bootstrap
```

### Dry Run (Check What Would Change)
```bash
ansible-playbook playbook.yml --check
```

---

## Repository Structure
```
.
├── ansible.cfg              # Ansible configuration
├── inventory                # Ansible inventory (localhost)
├── playbook.yml            # Main playbook
├── requirements.yml        # Ansible collections
├── group_vars/
│   └── all.yml            # Configuration variables
├── roles/
│   ├── xcode_cli_tools/   # Xcode installation role
│   │   └── tasks/main.yml
│   └── homebrew/          # Homebrew role
│       └── tasks/main.yml
├── bin/
│   ├── bootstrap          # First-run setup script
│   └── apply              # Re-run playbook script
└── README.md
```

---

## Design Principles

- **Idempotent**: run it multiple times without breaking your system
- **Minimal**: only core dev tools, no opinionated extras
- **Transparent**: everything is readable YAML, no magic
- **Reliable**: proper error handling and PATH management

---

## When This Is NOT Enough

If you later need:
- Multiple Node/Python versions per project
- Docker / Colima
- Advanced Kubernetes tooling
- Dotfiles management

This repo is intentionally small so those can be added cleanly later.

---

## Contributing

Issues and pull requests welcome! Please ensure:
- Changes work on fresh macOS installs
- Scripts remain idempotent
- Documentation is updated

---

## Acknowledgments

Inspired by the need for a minimal, reliable macOS dev setup that just works on Apple Silicon.