<div align="center">
<h1>nix-home-manager</h1>
</div>

---

<a id="features"></a>

## ✨ 特性

- **跨平台统一**：一套配置覆盖 Linux、macOS 与 WSL2。
- **声明式环境**：基于 Nix Flakes，环境可复现、可版本控制。
- **Home Manager**：集中管理 Shell、Git、工具链与 dotfiles。
- **自动 Host 生成**：运行一条脚本即可在 `~/.config/nix-home-manager/host.nix` 生成属于你的本地配置。
- **分领域包管理**：AI、Python、Java、C++、嵌入式、容器、IDE 按需启用。
- **内置维护工具**：`nix fmt` 格式化、`bin/update-flake` 更新依赖。

---

<a id="verified-platforms"></a>

## ✅ 已验证平台

| 系统               | 状态      | 说明                                                           |
| ------------------ | --------- | -------------------------------------------------------------- |
| `x86_64-linux`   | ✅ 已验证 | 主流 Linux 桌面/服务器（Debian、Ubuntu 已验证）                |
| WSL2               | ✅ 已验证 | Windows Subsystem for Linux 2（Debian、Ubuntu、Deepin 已验证） |
| `aarch64-darwin` | ✅ 已验证 | Apple Silicon Mac（M2/M3）                                     |
| `aarch64-linux`  | ⏳ 未验证 | ARM Linux，理论上支持                                          |
| `x86_64-darwin`  | ⏳ 未验证 | Intel Mac，理论上支持                                          |

> `aarch64-linux`和`x86_64-darwin`尚未实测，欢迎反馈

---

<a id="toc"></a>

## 📋 目录

- [✨ 特性](#features)
- [✅ 已验证平台](#verified-platforms)
- [🎬 效果预览](#preview)
- [🚀 快速开始](#quick-start)
- [🔄 日常维护](#daily-ops)
- [❓ 常见问题速查](#faq)
- [📖 更多参考](#more-docs)
- [📜 许可证与反馈](#license)

---

<a id="preview"></a>

## 🎬 效果预览

<p align="center">
  <img src="docs/show.gif" alt="nix-home-manager 演示动画">
</p>

---

<a id="quick-start"></a>

## 🚀 快速开始

> **预计时间**：3 分钟
> **前置条件**：已安装 `git`，终端可以访问外部网络（Nix 官方缓存），并且当前用户具有 `sudo` 权限。

### 第一步：安装 Nix

#### Linux (Debian / Ubuntu)

1. 安装 Nix 包：

   ```sh
   sudo apt install nix
   ```
2. 检查 Nix daemon 是否可访问：

   ```sh
   nix --extra-experimental-features nix-command store info
   ```

   如果命令成功，直接进入第二步，无需手动编辑 `/etc/nix/nix.conf`。项目初始化脚本会再次检查 daemon，并自动在用户级 `~/.config/nix/nix.conf` 中开启 Flakes。
3. **仅当上述命令提示 daemon socket 权限不足，且系统使用 `nix-users` 组时**，将当前用户加入该组：

   ```sh
   sudo usermod -aG nix-users $(whoami)
   newgrp nix-users
   ```

   在新 Shell 中重新执行检测命令，成功后继续。也可以注销并重新登录使组权限生效；可通过 `id` 确认输出包含 `nix-users`。如果系统没有该组或 daemon 未运行，请参阅[高级安装与排障指导](docs/OPERATIONS.md#2-高级-nix-安装与配置指导)，不要直接执行上述命令。

#### macOS (Apple Silicon)

```sh
curl -L https://nixos.org/nix/install | sh -s -- --daemon
```

> 官方安装器会自动配置 `nix-daemon` 和系统级 `nix.conf`。后续初始化脚本会检查 daemon，并在用户级配置中开启 Flakes，无需执行 Linux 的 `nix-users` 用户组修复。

> 若遇网络问题或需要设置代理，请参阅 [高级 Nix 安装与配置指导](docs/OPERATIONS.md#2-高级-nix-安装与配置指导)。

### 第二步：配置初始化与应用

在克隆好的本仓库根目录下直接运行：

```sh
bin/home-manager-setup
```

脚本会交互式完成：

1. **检查依赖**：确认 Nix、Git 与 Nix daemon 可访问。
2. **开启 Flakes**：自动配置 `~/.config/nix/nix.conf`。
3. **生成本地专属配置文件**：根据当前系统用户名和平台，在 `~/.config/nix-home-manager/host.nix` 创建配置，并**自选启用的 profile**（core/Python/Java/C++/AI/嵌入式/容器，默认全部不启用，清单解析自 `home/packages.nix`）。
4. **使用 `--impure` 应用**：脚本会带 `--impure` 运行 home-manager，使 flake 能够读取仓库外的本地配置。
5. **直接应用**：一键应用所有用户包与环境配置。

> 重复运行脚本时：已有 `host.nix` 会询问是否重新选择 profile（默认保持）；旧配置缺少 profiles 块会引导自选补齐。

非交互模式（适合脚本化/自动化装机）：

```sh
bin/home-manager-setup --profiles core,python --git-name "你的名字" --git-email you@example.com
```

完整参数见 `bin/home-manager-setup --help`；`--git-name/--git-email` 仅在首次生成 `host.nix` 时生效。

### 第三步：更换默认 Shell

要享受所有 Nix 软件与 Fish 别名，需将终端 Shell 切换为 Home Manager 管理的 Fish：

- **Fish 路径**：

  - Linux: `/home/<username>/.nix-profile/bin/fish`
  - macOS: `/Users/<username>/.nix-profile/bin/fish`
- **WSL2 推荐做法**：直接将其设为登录 Shell：

  ```sh
  sudo sh -c "echo $(realpath ~/.nix-profile/bin/fish) >> /etc/shells"
  chsh -s ~/.nix-profile/bin/fish
  ```

  退出后执行 `wsl --shutdown`，重新进入 WSL 即可生效。

> 具体终端如 Konsole、iTerm2 或 VS Code 终端的切换步骤，请参考 [终端 Shell 设置指导](docs/OPERATIONS.md#3-终端-shell-设置指导)。

---

<a id="daily-ops"></a>

## 🔄 日常维护

| 目的                              | 命令                                                                     | 说明                                                          |
| --------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------- |
| **格式化配置**              | `nix fmt`                                                              | 格式化所有 Nix 文件                                           |
| **升级所有依赖**            | `bin/update-flake`                                                     | 更新 `flake.lock` 并创建备份                                |
| **应用更新（Linux/macOS）** | `nix run "nixpkgs#home-manager" -- switch --flake .#<system> --impure` | 修改配置后重新应用，如 `#x86_64-linux`、`#aarch64-darwin` |
| **检查 Flake 结构**         | `nix flake check --no-build`                                           | 验证配置语法与结构                                            |
| **查看所有配置名**          | `nix flake show`                                                       | 列出 flake 提供的所有 outputs                                 |
| **查看 Home Manager 新闻**  | `home-manager news`                                                    | 查看更新日志与提示                                            |

---

<a id="faq"></a>

## ❓ 常见问题速查

| 问题                                                           | 快速解决                                                                 | 详情                                                                                                 |
| -------------------------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Nix 提示找不到本地 host 文件                                   | 确认 `~/.config/nix-home-manager/host.nix` 存在，且命令带 `--impure` | [OPERATIONS.md §10.1](docs/OPERATIONS.md#101-nix-提示找不到本地-host-文件)                           |
| `nix fmt` 报错 `does not provide attribute 'formatter...'` | 确认 `flake.nix` 的 `systems` 包含当前架构                           | [OPERATIONS.md §10.2](docs/OPERATIONS.md#102-运行-nix-fmt-报错-does-not-provide-attribute-formatter) |

---

<a id="more-docs"></a>

## 📖 更多参考

- 项目结构、高级定制、如何新增软件包或用户：➡️ [操作手册 (docs/OPERATIONS.md)](docs/OPERATIONS.md)

---

<a id="license"></a>

## 📜 许可证与反馈

<img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">

如有问题、建议或发现 bug，欢迎通过仓库 issue 反馈。
