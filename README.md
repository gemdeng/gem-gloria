# GLORIA Codex Pet

一个以邓紫棋舞台形象为灵感、面向 Codex Desktop 的动态桌面宠物。

[![许可：CC BY-NC-SA 4.0](https://img.shields.io/badge/许可-CC%20BY--NC--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> 本项目由邓紫棋粉丝独立创作，并非邓紫棋本人、其团队或 OpenAI 发布、授权或背书的官方项目。

## 版本选择

本仓库使用分支保存可独立安装的不同造型。默认分支 `main` 同时承担经典版发布和版本目录；切换到目标分支后，分支根目录中的 `pet.json` 与 `spritesheet.webp` 就是该版本的完整运行包。

| 版本 | 分支 | 宠物 ID | 视觉特点 | 入口 |
| --- | --- | --- | --- | --- |
| 经典版 | `main` | `gem-gloria` | 正常成年动漫比例，强调舞台人物还原 | 当前页面 |
| Q 版 | `Q` | `gem-gloria-q` | 约 2.5 头身的成年精致 Q 版，保留灰烬婚纱、长卷发与金色麦克风 | [查看 Q 版与全部动画](https://github.com/gemdeng/gem-gloria/tree/Q) |
| QIU 秋 | `Qiu` | `gem-gloria-qiu` | 约 2.5 头身的成年精致 Q 版，以《启示录》世界观角色秋为核心，保留白帽、启示镜与黑色连帽衫 | [查看 QIU 秋与全部动画](https://github.com/gemdeng/gem-gloria/tree/Qiu) |

### Q 版预览

<p>
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Q/assets/previews/idle.gif" width="150" alt="GLORIA Q 待机打瞌睡动画">
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Q/assets/previews/failed.gif" width="150" alt="GLORIA Q 瀑布泪动画">
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Q/assets/previews/review.gif" width="150" alt="GLORIA Q 钢琴翻谱动画">
</p>

### QIU 秋预览

秋穿行于虚拟与现实之间，在爱与选择中寻找真实的自己，也陪你走出属于自己的启示之路。该分支使用独立设计的九种状态与十六方向动画，并始终保留启示镜造型。

<p>
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Qiu/assets/previews/idle.gif" width="150" alt="QIU 秋待机动画">
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Qiu/assets/previews/jumping.gif" width="150" alt="QIU 秋拥抱天空跳跃动画">
  <img src="https://raw.githubusercontent.com/gemdeng/gem-gloria/Qiu/assets/previews/running.gif" width="150" alt="QIU 秋工作动画">
</p>

### 后续版本管理约定

- 保留现有 `main`、`Q` 与 `Qiu` 分支；新增造型统一使用 `variant/<简短英文名>`，例如 `variant/pixel` 或 `variant/red-stage`。
- 每个版本分支的根目录都保持可直接安装，并使用独立宠物 ID：`gem-gloria-<版本名>`，这样多个版本可以同时存在。
- 每新增一个版本，都在本节版本表中增加入口、宠物 ID、特点和跨分支预览，确保 GitHub 默认页面始终能发现全部版本。
- 分支表示不同造型；Git 标签与 GitHub Release 只用于冻结具体发布版本，例如 `classic-v1.0.0`、`q-v1.0.0`、`qiu-v1.0.0`，不要拿标签代替版本目录。

## 特色

- 以 `I AM GLORIA` 灰烬婚纱舞台造型为主要视觉灵感。
- 正常成年动漫人物比例，不使用大头或幼态化设计。
- 九种 Codex 状态动画，以及完整的十六方向注视动作。
- 金色麦克风贯穿所有状态；演唱、哭泣、跳跃和钢琴审阅均有独立动作设计。
- `running-left` 与 `running-right` 使用严格镜像动作，拖拽反馈保持一致。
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
$petDir = Join-Path $codexHome "pets\gem-gloria"

New-Item -ItemType Directory -Path $petDir -Force | Out-Null
Copy-Item -LiteralPath ".\pet.json" -Destination (Join-Path $petDir "pet.json") -Force
Copy-Item -LiteralPath ".\spritesheet.webp" -Destination (Join-Path $petDir "spritesheet.webp") -Force
```

安装后重启 Codex Desktop，然后在“设置 → 外观（Appearance）→ Pets”中选择 `GLORIA`。

### 手动安装

1. 找到 Codex 用户目录；未设置 `CODEX_HOME` 时，通常是用户主目录下的 `.codex`。
2. 创建 `pets/gem-gloria` 目录。
3. 将仓库根目录的 `pet.json` 和 `spritesheet.webp` 一起复制进去。
4. 重启 Codex Desktop 并选择 `GLORIA`。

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
4. 为修改版更换独立的宠物 ID，避免覆盖原版 `gem-gloria`。

图集必须保持 `1536×2288`、`8×11`、单格 `192×208`，并在 `pet.json` 中保留 `spriteVersionNumber: 2`。详细约束见 [DESIGN_SPEC.md](DESIGN_SPEC.md)。

## AI 辅助创作

本项目由粉丝独立策划，角色图像使用生成式 AI 辅助创作，并经过人工参考筛选、造型设计、状态编排、动画制作与质量校验。

特别感谢 **GPT-5.6 Sol** 在角色研究、动作设计、图像生成编排、质量审查和文档整理中的协作。该致谢不代表 OpenAI 对本项目提供官方授权或背书。

## 声明

邓紫棋的姓名、肖像及相关标识权利归相应权利人所有。本仓库只对 `gemdeng` 有权许可的原创表达适用下述许可，不授予任何第三方姓名、肖像、商标或其他权利。请勿将本项目用于商业销售、虚假代言、冒充官方或可能造成混淆的用途。

## 许可与作者

本项目由 [gemdeng](https://github.com/gemdeng) 创作，并采用 [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

© 2026 gemdeng
