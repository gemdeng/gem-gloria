# QIU 秋 Codex Pet

一个以邓紫棋《启示录》世界观角色“秋（秋辰曦）”为灵感、面向 Codex Desktop 的动态桌面宠物。她佩戴启示镜与左腿膝下义肢，以重新站起来后的积极姿态陪伴创作。

[![许可：CC BY-NC-SA 4.0](https://img.shields.io/badge/许可-CC%20BY--NC--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> 本项目由邓紫棋粉丝独立创作，并非邓紫棋本人、其团队、版权方或 OpenAI 发布、授权或背书的官方项目。

## 设定依据与原创边界

项目参考《启示录》MV 世界观、官方小说《启示路》以及用户提供的官方周边形象资料。角色姓名、启示镜、康复后重新站立等叙事要素来自原作；左腿设定参考《启示路》电子书第十章目录“男友、左腿，和未来”。

- [《启示录》第十四章官方 MV](https://www.iamgem.com/video/g-e-m-dengziqitiankongmeiyoujixianguanfangmv-dishisizhang-qishilurevelation/)
- [《启示路》电子书与章节目录](https://www.airitibooks.com/Publication/Details?publicationID=P202508110170)
- [《启示路》作者官方发布](https://www.weibo.com/1705586121/PAqPQvBNA)

为适配 `192×208` 的桌面宠物单格，本项目原创补全了浅冷石灰色机能裤、义肢的具体视觉结构、鞋款以及九种状态动作。这些补全属于粉丝创作，不应理解为官方角色设定图或原作服装复刻。

## 视觉特点

- 约 2.5 头身的成年感精致动漫 Q 版，不采用幼儿式大头娃娃比例。
- 上半身保留白色翻边针织帽、黑色短发、黑色启示镜与黑色宽松连帽衫。
- 启示镜在所有状态与方向中始终佩戴；不绘制眼睛、瞳孔或眼神方向。
- 解剖学左腿为稳定可靠的膝下义肢，不使用轮椅、故障、断裂或武器化表现。
- 九种 Codex 状态动画，以及依靠头部与启示镜透视变化表达的十六方向注视。
- 根目录直接提供 Codex Desktop 所需的 `pet.json` 与 `spritesheet.webp`。

## 动画预览

| 待机 / 困倦扶帽 | 向右拖拽反抗 | 向左拖拽反抗 |
| --- | --- | --- |
| <img src="assets/previews/idle.gif" width="192" alt="秋待机动画"> | <img src="assets/previews/running-right.gif" width="192" alt="秋向右拖拽动画"> | <img src="assets/previews/running-left.gif" width="192" alt="秋向左拖拽动画"> |

| 挥手 | 拥抱天空式跳跃 | 安静抱膝哭泣 |
| --- | --- | --- |
| <img src="assets/previews/waving.gif" width="192" alt="秋挥手动画"> | <img src="assets/previews/jumping.gif" width="192" alt="秋跳跃动画"> | <img src="assets/previews/failed.gif" width="192" alt="秋失败状态动画"> |

| 等待回应 | 服装设计工作 | 翻阅作品集审阅 |
| --- | --- | --- |
| <img src="assets/previews/waiting.gif" width="192" alt="秋等待动画"> | <img src="assets/previews/running.gif" width="192" alt="秋工作动画"> | <img src="assets/previews/review.gif" width="192" alt="秋审阅动画"> |

## 状态设计

| 状态 | 表现 |
| --- | --- |
| `idle` | 安静呼吸、短暂困倦点头并扶正白色针织帽 |
| `running-right` | 被向右拖拽时身体反向后仰，一手按帽、双腿追赶 |
| `running-left` | 独立绘制的向左拖拽反抗动作，义肢与启示镜模块不换边 |
| `waving` | 从略显内敛的小幅挥手，过渡到抬头舒展 |
| `jumping` | 双腿蓄力，腾空时双臂呈高 V 字拥抱天空，随后稳定落地 |
| `failed` | 蹲下抱膝、把脸埋进手臂与膝间，肩膀轻颤地安静哭泣 |
| `waiting` | 轻触启示镜侧面模块、歪头倾听并向用户摊手等待 |
| `running` | 左臂托服装设计板，右手快速勾勒并检查设计 |
| `review` | 翻阅装订作品集，停在服装稿上俯身审阅并确认 |

## 安装

### PowerShell

下载或克隆本仓库，在仓库根目录执行：

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$petDir = Join-Path $codexHome "pets\gem-gloria-qiu"

New-Item -ItemType Directory -Path $petDir -Force | Out-Null
Copy-Item -LiteralPath ".\pet.json" -Destination (Join-Path $petDir "pet.json") -Force
Copy-Item -LiteralPath ".\spritesheet.webp" -Destination (Join-Path $petDir "spritesheet.webp") -Force
```

安装后重启 Codex Desktop，然后在“设置 → 外观（Appearance）→ Pets”中选择 `QIU 秋`。

### 手动安装

1. 找到 Codex 用户目录；未设置 `CODEX_HOME` 时，通常是用户主目录下的 `.codex`。
2. 创建 `pets/gem-gloria-qiu` 目录。
3. 将仓库根目录的 `pet.json` 和 `spritesheet.webp` 一起复制进去。
4. 重启 Codex Desktop 并选择 `QIU 秋`。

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
- `DESIGN_SPEC.md`：角色外观、动作语义、方向规则和图集结构说明。
- `assets/previews/`：仅用于项目页面展示，不参与 Codex Desktop 运行。

## 二次创作

欢迎在许可范围内非商业使用、分享和二次修改。发布修改版时请：

1. 注明原作者 `gemdeng`，并链接到你取得本项目的原始仓库页面。
2. 清楚标明修改内容，不得冒充原作者或官方版本。
3. 继续采用 `CC BY-NC-SA 4.0` 或兼容许可。
4. 为修改版更换独立宠物 ID，避免覆盖原版 `gem-gloria-qiu`。

不得把本项目原样包装后用于商业销售，也不得用于虚假代言、冒充官方或可能造成混淆的用途。图集结构要求见 [DESIGN_SPEC.md](DESIGN_SPEC.md)。

## AI 辅助创作

本项目由粉丝独立策划，角色图像使用生成式 AI 辅助创作，并经过人工参考筛选、造型设计、状态编排、动画制作与质量校验。

特别感谢 **GPT-5.6 Sol** 在角色研究、动作设计、图像生成编排、质量审查和文档整理中的协作。该致谢不代表 OpenAI 对本项目提供官方授权或背书。

## 声明

邓紫棋及相关作品中的姓名、肖像、角色、故事、标识等权利归相应权利人所有。本仓库只对 `gemdeng` 有权许可的原创表达适用下述许可，不授予任何第三方姓名、肖像、角色、商标或其他权利。使用者应自行确认具体使用方式所需的授权与法律合规性。

## 许可与作者

本项目由 [gemdeng](https://github.com/gemdeng) 创作，并采用 [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

© 2026 gemdeng
