<div align="center">
<h1>nix-home-manager</h1>

<p>A cross-platform development environment with one configuration, synchronized everywhere</p>

<p><strong>English</strong> | <a href="README.md">简体中文</a></p>

<p>
  <img src="https://img.shields.io/badge/Nix-Flakes-5277C3?logo=nixos&logoColor=white" alt="Nix Flakes">
  <img src="https://img.shields.io/badge/Home%20Manager-enabled-6AB04C?logo=nixos&logoColor=white" alt="Home Manager">
  <img src="https://img.shields.io/badge/Platforms-x86__64--linux%20%7C%20aarch64--linux%20%7C%20x86__64--darwin%20%7C%20aarch64--darwin-lightgrey" alt="Supported Platforms">
  <a href="docs/OPERATIONS.md"><img src="https://img.shields.io/badge/Docs-OPERATIONS.md-orange" alt="Docs"></a>
</p>
</div>

---

<a id="features"></a>
## ✨ Features

- **Unified across platforms**: Use one configuration across Linux, macOS, and WSL2.
- **Declarative environment**: Built on Nix Flakes for reproducible, version-controlled environments.
- **Home Manager**: Centrally manage your shell, Git, toolchains, and dotfiles.
- **Automatic host configuration**: Run one script to generate your local configuration at `~/.config/limac/host.nix`.
- **Domain-specific package management**: Enable AI, Python, Java, C++, embedded, container, and IDE tools as needed.
- **System-level GUI installation**: Install Docker, Chrome, VSCode, and WeChat with Ansible (Linux only).
- **Built-in maintenance tools**: Format with `nix fmt` and update dependencies with `bin/update-flake`.

---

<a id="verified-platforms"></a>
## ✅ Verified Platforms

| System | Status | Notes |
|---|---|---|
| `x86_64-linux` | ✅ Verified | Mainstream Linux desktops and servers (tested on Debian and Ubuntu) |
| WSL2 | ✅ Verified | Windows Subsystem for Linux 2 (tested on Debian, Ubuntu, and Deepin) |
| `aarch64-darwin` | ✅ Verified | Apple Silicon Macs (M2/M3) |
| `aarch64-linux` | ⏳ Not verified | ARM Linux; expected to work |
| `x86_64-darwin` | ⏳ Not verified | Intel Macs; expected to work |

> `aarch64-linux` and `x86_64-darwin` have not been tested yet. Feedback is welcome.

---

<a id="toc"></a>
## 📋 Table of Contents
- [✨ Features](#features)
- [✅ Verified Platforms](#verified-platforms)
- [🎬 Preview](#preview)
- [🚀 Quick Start](#quick-start)
- [🛠️ System-level Installation (Optional, Linux Only)](#system-install)
- [🔄 Routine Maintenance](#daily-ops)
- [❓ FAQ](#faq)
- [📖 Further Reading](#more-docs)
- [📜 License and Feedback](#license)

---

<a id="preview"></a>
## 🎬 Preview

<p align="center">
  <img src="docs/show.gif" alt="nix-home-manager demo">
</p>

---

<a id="quick-start"></a>
## 🚀 Quick Start

> **Estimated time**: 3 minutes  
> **Prerequisites**: `git` is installed, your terminal can access external networks (the official Nix cache), and the current user has `sudo` privileges.

### Step 1: Install Nix

#### Linux (Debian / Ubuntu)

1. Install the Nix package:
    ```sh
    sudo apt install nix
    ```

2. Edit `/etc/nix/nix.conf` and add the following basic configuration (**replace `your_username` with your actual username**, which you can find by running `whoami`):
    ```ini
    sandbox = true
    experimental-features = nix-command flakes
    trusted-users = root your_username
    build-users-group = nixbld
    ```

3. Add the current user to the `nix-users` group, then **restart your computer** for the group change to take effect:
    ```sh
    sudo usermod -aG nix-users $(whoami)
    ```

    > After restarting, run `id` and confirm that its output includes `nix-users`. To continue temporarily without restarting, run `newgrp nix-users` in the current terminal.

#### macOS (Apple Silicon)

```sh
curl -L https://nixos.org/nix/install | sh -s -- --daemon
```

> If you encounter network issues or need to configure a proxy, see the [advanced Nix installation and configuration guide](docs/OPERATIONS.md#2-高级-nix-安装与配置指导) (Chinese).

### Step 2: Initialize and Apply the Configuration

From the root directory of your cloned repository, run:

```sh
bin/home-manager-setup
```

The script interactively completes the following steps:

1. **Check dependencies**: Verify that Nix and Git are installed and the Nix daemon is accessible.
2. **Enable Flakes**: Automatically configure `~/.config/nix/nix.conf`.
3. **Generate your local configuration**: Create `~/.config/limac/host.nix` based on the current username and platform, and **let you choose which profiles to enable** (core/Python/Java/C++/AI/embedded/containers; all are disabled by default, and the list is parsed from `home/packages.nix`).
4. **Apply with `--impure`**: Run Home Manager with `--impure` so the flake can read the local configuration outside the repository.
5. **Apply directly**: Apply all user packages and environment configuration in one step.

> When you run the script again, it will ask whether you want to reselect profiles if `host.nix` already exists (the default is to keep your current selection). If an older configuration has no `profiles` block, the script will guide you through adding one.

Non-interactive mode for scripted or automated setup:

```sh
bin/home-manager-setup --profiles core,python --git-name "Your Name" --git-email you@example.com
```

Run `bin/home-manager-setup --help` for all options. `--git-name` and `--git-email` only take effect when `host.nix` is first generated.

### Step 3: Change Your Default Shell

To use all Nix packages and Fish aliases, switch your terminal shell to the Fish installation managed by Home Manager:

- **Fish path**:
  - Linux: `/home/<username>/.nix-profile/bin/fish`
  - macOS: `/Users/<username>/.nix-profile/bin/fish`

- **Recommended for WSL2**: Set it directly as your login shell:
  ```sh
  sudo sh -c "echo $(realpath ~/.nix-profile/bin/fish) >> /etc/shells"
  chsh -s ~/.nix-profile/bin/fish
  ```
  After exiting WSL, run `wsl --shutdown` and reopen WSL for the change to take effect.

> For terminal-specific instructions covering Konsole, iTerm2, and the VS Code terminal, see the [terminal shell setup guide](docs/OPERATIONS.md#3-终端-shell-设置指导) (Chinese).

---

<a id="system-install"></a>
## 🛠️ System-level Installation (Optional, Linux Only)

To install system-level GUI tools (Docker, Chrome, VSCode, and WeChat), run:

```sh
bin/install-via-ansible
```

---

<a id="daily-ops"></a>
## 🔄 Routine Maintenance

| Purpose | Command | Description |
|---|---|---|
| **Format configuration** | `nix fmt` | Format all Nix files |
| **Upgrade all dependencies** | `bin/update-flake` | Update `flake.lock` and create a backup |
| **Apply updates (Linux/macOS)** | `nix run "nixpkgs#home-manager" -- switch --flake .#<system> --impure` | Reapply after changing the configuration, such as `#x86_64-linux` or `#aarch64-darwin` |
| **Check the Flake structure** | `nix flake check --no-build` | Validate configuration syntax and structure |
| **List all configuration names** | `nix flake show` | List all outputs provided by the flake |
| **Read Home Manager news** | `home-manager news` | View update logs and notices |

---

<a id="faq"></a>
## ❓ FAQ

| Problem | Quick Fix | Details |
|---|---|---|
| Nix cannot find the local host file | Make sure `~/.config/limac/host.nix` exists and the command includes `--impure` | [OPERATIONS.md §11.1](docs/OPERATIONS.md#111-nix-提示找不到本地-host-文件) (Chinese) |
| `nix fmt` reports `does not provide attribute 'formatter...'` | Make sure `systems` in `flake.nix` includes the current architecture | [OPERATIONS.md §11.2](docs/OPERATIONS.md#112-运行-nix-fmt-报错-does-not-provide-attribute-formatter) (Chinese) |
| Docker still requires `sudo` after installation | Run `newgrp docker` or log in again | [OPERATIONS.md §11.3](docs/OPERATIONS.md#113-docker-安装后仍需要-sudo) (Chinese) |
| WeChat has missing dependencies after installation | Run `sudo apt --fix-broken install` | [OPERATIONS.md §11.4](docs/OPERATIONS.md#114-微信安装后缺少依赖) (Chinese) |

---

<a id="more-docs"></a>
## 📖 Further Reading

- Project structure, advanced customization, and adding packages or users: ➡️ [Operations Manual (docs/OPERATIONS.md)](docs/OPERATIONS.md) (Chinese)

---

<a id="license"></a>
## 📜 License and Feedback

<img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">

Questions, suggestions, and bug reports are welcome through the repository's issue tracker.
