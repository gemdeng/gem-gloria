# GLORIA Q Codex Pet

一个以邓紫棋舞台形象为灵感、面向 Codex Desktop 的精致 Q 版动态桌面宠物。

[![许可：CC BY-NC-SA 4.0](https://img.shields.io/badge/许可-CC%20BY--NC--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> 本项目由邓紫棋粉丝独立创作，并非邓紫棋本人、其团队或 OpenAI 发布、授权或背书的官方项目。

## 特色

- 以 `I AM GLORIA` 灰烬婚纱舞台造型为主要视觉灵感。
- 采用约 `2.5` 头身的成年动漫 Q 版比例，在可爱轮廓中保留自然杏眼、脸型、长卷发和舞台气质。
- 九种 Codex 状态动画，以及完整的十六方向注视动作。
- 金色麦克风贯穿所有状态；演唱、哭泣、跳跃和钢琴审阅均有独立动作设计。
- 左右拖拽都使用后仰、刹车小步和发纱滞后的反抗动作，并分别绘制以保证方向和边缘完整。
- 根目录直接提供 Codex Desktop 所需的 `pet.json` 与 `spritesheet.webp`。

## 动画预览

| 待机 / 打瞌睡 | 向右拖拽反抗 | 向左拖拽反抗 |
| --- | --- | --- |
| <img src="assets/previews/idle.gif" width="192" alt="待机动画"> | <img src="assets/previews/running-right.gif" width="192" alt="向右拖拽动画"> | <img src="assets/previews/running-left.gif" width="192" alt="向左拖拽动画"> |

| 挥手 | 跳跃 | 失败 / 瀑布泪 |
| --- | --- | --- |
| <img src="assets/previews/waving.gif" width="192" alt="挥手动画"> | <img src="assets/previews/jumping.gif" width="192" alt="跳跃动画"> | <img src="assets/previews/failed.gif" width="192" alt="失败哭泣动画"> |

| 等待用户 | 工作中 / 演唱 | 审阅 / 翻琴谱 |
| --- | --- | --- |
| <img src="assets/previews/waiting.gif" width="192" alt="等待动画"> | <img src="assets/previews/running.gif" width="192" alt="工作演唱动画"> | <img src="assets/previews/review.gif" width="192" alt="审阅动画"> |

## 安装

### PowerShell

下载或克隆本仓库，在仓库根目录执行：

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$petDir = Join-Path $codexHome "pets\gem-gloria-q"

New-Item -ItemType Directory -Path $petDir -Force | Out-Null
Copy-Item -LiteralPath ".\pet.json" -Destination (Join-Path $petDir "pet.json") -Force
Copy-Item -LiteralPath ".\spritesheet.webp" -Destination (Join-Path $petDir "spritesheet.webp") -Force
```

安装后重启 Codex Desktop，然后在“设置 → 外观（Appearance）→ Pets”中选择 `GLORIA Q`。

### 手动安装

1. 找到 Codex 用户目录；未设置 `CODEX_HOME` 时，通常是用户主目录下的 `.codex`。
2. 创建 `pets/gem-gloria-q` 目录。
3. 将仓库根目录的 `pet.json` 和 `spritesheet.webp` 一起复制进去。
4. 重启 Codex Desktop 并选择 `GLORIA Q`。

不要只复制其中一个文件；配置与图集必须成对存在。

## 仓库内容

```text
.
├─ README.md
├─ LICENSE
├─ DESIGN_SPEC.md
├─ pet.json
├─ spritesheet.webp
└─ assets/
   └─ previews/
      └─ 九种状态 GIF
```

- `pet.json`：宠物 ID、显示名称、描述、图集路径与精灵协议配置。
- `spritesheet.webp`：Codex Desktop 实际加载的透明动画图集。
- `DESIGN_SPEC.md`：角色外观、动作语义和图集结构的设计说明。
- `assets/previews/`：仅用于 GitHub 展示，不参与 Codex Desktop 运行。

## 二次创作

欢迎非商业使用、分享和二次修改。发布修改版时请：

1. 注明原作者 `gemdeng`，并链接到你取得本项目的原始仓库页面。
2. 清楚标明你做过哪些修改，不得冒充原作者或官方版本。
3. 继续采用 `CC BY-NC-SA 4.0` 许可。
4. 为修改版更换独立的宠物 ID，避免覆盖本版 `gem-gloria-q` 或普通比例版 `gem-gloria`。

图集必须保持 `1536×2288`、`8×11`、单格 `192×208`，并在 `pet.json` 中保留 `spriteVersionNumber: 2`。详细约束见 [DESIGN_SPEC.md](DESIGN_SPEC.md)。

## AI 辅助创作

本项目由粉丝独立策划，角色图像使用生成式 AI 辅助创作，并经过人工参考筛选、造型设计、状态编排、动画制作与质量校验。

特别感谢 **GPT-5.6 Sol** 在角色研究、动作设计、图像生成编排、质量审查和文档整理中的协作。该致谢不代表 OpenAI 对本项目提供官方授权或背书。

## 声明

邓紫棋的姓名、肖像及相关标识权利归相应权利人所有。本仓库只对 `gemdeng` 有权许可的原创表达适用下述许可，不授予任何第三方姓名、肖像、商标或其他权利。请勿将本项目用于商业销售、虚假代言、冒充官方或可能造成混淆的用途。

## 许可与作者

本项目由 [gemdeng](https://github.com/gemdeng) 创作，并采用 [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

© 2026 gemdeng
