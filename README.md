# Sword of Moonlight（月光大剑引擎）游戏简体中文汉化合集

[![Release](https://img.shields.io/github/v/release/worldwordsziv-a11y/sword-of-moonlight-zh?style=flat-square)](https://github.com/worldwordsziv-a11y/sword-of-moonlight-zh/releases)
[![Games](https://img.shields.io/badge/Patches-19%20SoM%20%2B%201%20Bonus-2EA44F?style=flat-square)](#首批收录清单共-20-份补丁)
[![Launcher](https://img.shields.io/badge/Launcher-Sword%20Master%20v1.2.1.0%20%2B%20DDrawCompat-0078D6?style=flat-square)](#重要安装注意事项必读)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

> FromSoftware 经典地牢制作工具 **Sword of Moonlight（月光大剑引擎）** 社区游戏系列简体中文汉化补丁整合仓库（首批发布 **19 款 SoM 引擎游戏 + 1 款附赠作品**，后续持续补充与润色）。
>
> **原版游戏下载目录**：[https://www.swordofmoonlight.com/games/](https://www.swordofmoonlight.com/games/)

> **⚠️ 版权声明（请先阅读）**：本仓库及 GitHub Releases **不包含任何原版游戏本体文件**，仅分发独立汉化补丁安装器、说明文档及同版本纯净 SOM 启动器（不含任何游戏文件）。使用前请先从 [Sword of Moonlight 官网](https://www.swordofmoonlight.com/games/) 或原发布页自行下载原版游戏。

---

## ⚠️ 重要安装注意事项（必读）

### 1. 必须先用 SOM 启动器打 `DDrawCompat` 兼容补丁，再打汉化！
所有 **Sword of Moonlight 引擎游戏**（共 19 款）的汉化补丁均以 **SOM 启动器修补后的文件哈希** 为基准进行 SHA-256 严格校验，请务必严格按以下顺序操作：

1. **下载纯净原版游戏**（[swordofmoonlight.com/games/](https://www.swordofmoonlight.com/games/)），放入 SOM 启动器的 `SoM Games` 目录。
2. **先运行 SOM 启动器（Sword Master v1.2.1.0）**：在兼容方案中选择 **`DDrawCompat`** 启动一次游戏，确认能进入画面后**关闭游戏**。
3. **再运行对应的简体中文汉化补丁 `.exe`**：选择该游戏目录（包含 `GAME.EXE` / 游戏主程序），点击 **「安装汉化」**。
4. **打完汉化后，请勿再用启动器重新覆盖/重打 `GAME.EXE`**，正常启动游玩即可。

> **📌 关于 SOM 启动器版本匹配**：
> - **强烈建议直接使用本仓库 [Releases 页面](https://github.com/worldwordsziv-a11y/sword-of-moonlight-zh/releases) 随附的同版本纯净启动器 `Sword-of-Moonlight-Game-Launcher.rar`**（`Sword Master v1.2.1.0` + `DDrawCompatForSoM`，不含任何游戏本体）。
> - **国内备用分流（百度网盘）**：[点击下载 SOM 启动器](https://pan.baidu.com/s/1kn5JNUoHVDEcZBRurKfEDg?pwd=rt3a)（提取码：`rt3a`）。
> - 启动器社区官方页面：[swordofmoonlight.com/how-to-play/](https://www.swordofmoonlight.com/how-to-play/)（仅供来源参考；**官网后续新版启动器可能导致 `GAME.EXE` 哈希不匹配**，如遇校验失败，请换回本仓库提供的同版本启动器）。

### 2. 其他通用说明
- **零侵入 & 一键撤回**：所有补丁均**无需切换 Windows 系统区域**、**无需在系统内全局安装字体**、**不修改存档与注册表**。安装时会自动在游戏目录内生成原版备份文件夹（如 `.*-backup` 或 `*ZH_Backup`），**请保留该备份文件夹**；如需恢复原版，关闭游戏后再次运行同一补丁 `.exe` 点击 **「撤回汉化」** 即可完整还原。
- **附赠作品例外**：附赠的 **`Maleficia -Nekomimi's Field-`** 不是 Sword of Moonlight 引擎作品，**无需经过 SOM 启动器**，直接对游戏目录运行补丁即可。

---

## 📦 首批收录清单（共 20 份补丁）

> 所有补丁安装包均可在右侧 **[GitHub Releases](https://github.com/worldwordsziv-a11y/sword-of-moonlight-zh/releases)** 下载，完整校验值见 [`SHA256SUMS.txt`](SHA256SUMS.txt)。

### 一、Sword of Moonlight 引擎游戏（19 款）

| # | 游戏名称 | 补丁安装包文件名（Release） | 说明与预览 | 当前状态 |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **King's Field (SoM Remake)**《国王密令》 | `KingsField-简体中文补丁-v1.exe` | [说明](games/kings-field/README.md) | 正式版 v1 |
| 2 | **Ex Libris**《藏书铭》 | `ExLibris-ZH-v1.0.exe` | [说明](games/ex-libris/README.md) | 正式版 v1.0 |
| 3 | **Heir of Granatyki**《格拉纳提基的继承者》 | `格拉纳提基的继承者-简体中文补丁.exe` | [说明](games/heir-of-granatyki/README.md) | GUI 正式版 |
| 4 | **Return to Melanat**《重返梅拉纳特》 | `Melanat-ZH-T03.exe` | [说明](games/return-to-melanat/README.md) | 测试版 T03 |
| 5 | **Dark Destiny 1.07**《黑暗命运》 | `Dark-Destiny-ZH-T02.exe` | [说明](games/dark-destiny/README.md) | 测试版 T02 |
| 6 | **Diadem of Maunstraut 1.41**《蒙斯特劳特之冠》 | `Diadem-1.41-ZH-0.1-test.exe` | [说明](games/diadem-of-maunstraut/README.md) | 测试版 0.1 |
| 7 | **Bane of Oakenshade 2.3**《橡荫之祸》 | `Bane-2.3-ZH-0.1-test.exe` | [说明](games/bane-of-oakenshade/README.md) | 测试版 0.1 |
| 8 | **Below The Oak 1.1**《橡树之下》 | `Below-The-Oak-1.1-ZH-0.1-test.exe` | [说明](games/below-the-oak/README.md) | 测试版 0.1 |
| 9 | **Beneath The Tyrant 1.3**《暴君之下》 | `Beneath-The-Tyrant-1.3-ZH-0.1-test.exe` | [说明](games/beneath-the-tyrant/README.md) | 测试版 0.1 |
| 10 | **Angel Tower**《天使之塔》 | `天使之塔_简体中文补丁_v1.0.exe` | [说明](games/angel-tower/README.md) | v1.0-fix1 |
| 11 | **Berserker**《狂战士》 | `Berserker_简体中文补丁_v1.0.exe` | [说明](games/berserker/README.md) | 正式版 v1.0 |
| 12 | **Grand Croce**《大十字》 | `GrandCroce_简体中文补丁_v1.0.exe` | [说明](games/grand-croce/README.md) | 正式版 v1.0 |
| 13 | **The Tower of Babel 1.03**《巴别塔》 | `Babel_简体中文补丁_v1.0.exe` | [说明](games/tower-of-babel/README.md) | 正式版 v1.0 |
| 14 | **Hearts Collide**《心灵碰撞》 | `HeartsCollide_简体中文汉化.exe` | [说明](games/hearts-collide/README.md) | 正式版 v1.1 |
| 15 | **Fall of Verdite**《维迪特的陨落》 | `FallOfVerdite_简体中文汉化.exe` | [说明](games/fall-of-verdite/README.md) | 正式版 v1.0 |
| 16 | **Mystic: Prelude**《秘术师：序章》 | `MysticPrelude_简体中文汉化.exe` | [说明](games/mystic-prelude/README.md) | 正式版 v1.0 |
| 17 | **Neo Under**《新地底》 | `NeoUnder-简体中文补丁-v1.exe` | [说明](games/neo-under/README.md) | 正式版 v1.1 |
| 18 | **Trismegistus（原版）**《特里斯墨吉斯忒斯》 | `Trismegistus-ZH.exe` | [说明](games/trismegistus/README.md) | 正式版（附中文手册） |
| 19 | **REgret 1.2** | `REgret-1.2-ZH.exe` | [说明](games/regret/README.md) | 正式版 |

### 二、附赠作品（非 SoM 引擎，无需 SOM 启动器）

| # | 游戏名称 | 补丁安装包文件名（Release） | 说明与预览 | 当前状态 |
| :-: | :--- | :--- | :---: | :---: |
| Bonus | **Maleficia -Nekomimi's Field-**《恶咒－猫耳的领域－》 | `Maleficia_简体中文补丁_v1.0.exe` | [说明](bonus/maleficia/README.md) | v1.0-fix1 |

---

## 📸 部分作品预览

| King's Field（隶书标题） | Ex Libris《藏书铭》 |
| :---: | :---: |
| ![King's Field](games/kings-field/previews/KingsField-隶书标题预览.png) | ![Ex Libris](games/ex-libris/previews/汉化菜单预览.png) |

| Diadem of Maunstraut 1.41 | The Tower of Babel 1.03 |
| :---: | :---: |
| ![Diadem](games/diadem-of-maunstraut/previews/标题修正版预览.png) | ![Tower of Babel](games/tower-of-babel/previews/Babel_主标题预览.png) |

| Hearts Collide《心灵碰撞》 | Mystic: Prelude《秘术师：序章》 |
| :---: | :---: |
| ![Hearts Collide](games/hearts-collide/previews/标题预览.png) | ![Mystic Prelude](games/mystic-prelude/previews/标题预览.png) |

---

## 🗺️ 后续补充计划

- **待优化后补充**：*Lunacid – Tears of the Moon*（当前效果仍需进一步润色与修复，暂未收入首批 Release）。
- **持续打磨**：欢迎在 Issues 反馈上述测试版（`0.1-test` / `T02` / `T03`）或其他作品的错译、排版、图片细节问题，后续版本会陆续更新补丁。

---

## 📁 仓库结构

```text
sword-of-moonlight-zh/
├── README.md                 # 合集总览、安装必读与补丁清单
├── SHA256SUMS.txt            # 全部 Release 安装包与启动器校验清单
├── CHANGELOG.md              # 版本更新日志
├── LICENSE                   # 本项目原创文档与脚本许可（MIT）
├── THIRD_PARTY_LICENSES.md   # 启动器、字体与原版游戏版权声明
├── games/                    # 19 款 SoM 游戏说明、手册与预览图
├── bonus/
│   └── maleficia/            # 附赠作品 Maleficia 说明文档
└── releases/                 # 本地 Release 打包暂存（已由 .gitignore 忽略，走 GitHub Releases 分发）
```
