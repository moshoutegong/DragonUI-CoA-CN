# 🐉 DragonUI · Conquest of Azeroth 版

## 📥 下载

- **[上游最新发布版](https://github.com/PentSec/DragonUI-CoA/releases/latest)**（推荐）。
- [上游 main 分支](https://github.com/PentSec/DragonUI-CoA/archive/refs/heads/main.zip)包含最新功能和修复，测试相对较少。

<div align="center">

<img alt="Conquest Of Azeroth" src="https://shieldcn.dev/badge/WoW-C.O.A.svg?logo=ri:GiCrossedSwords&amp;split=true&amp;color=fe7d37&amp;labelColor=3f3f46&amp;logoColor=fff&amp;labelTextColor=fff&amp;size=xs">
<a href="https://github.com/PentSec/DragonUI-CoA/releases/latest"><img alt="版本" src="https://shieldcn.dev/github/release/PentSec/DragonUI-CoA.svg?label=Version&amp;logo=ri:GoTag&amp;split=true&amp;color=94d82d&amp;labelColor=3f3f46&amp;logoColor=fff&amp;labelTextColor=fff&amp;size=xs"></a>
<a href="https://github.com/PentSec/DragonUI-CoA/releases"><img alt="下载次数" src="https://shieldcn.dev/github/downloads/PentSec/DragonUI-CoA.svg?label=Downloads&amp;logo=ri:GoDownload&amp;split=true&amp;color=a400ff&amp;labelColor=3f3f46&amp;logoColor=fff&amp;labelTextColor=fff&amp;valueTextColor=fff&amp;size=xs"></a>
<a href="https://discord.gg/C9PDJEr2uh"><img alt="Discord" src="https://shieldcn.dev/discord/members/C9PDJEr2uh.svg?label=Discord&amp;logo=discord&amp;split=true&amp;color=5865F2&amp;labelColor=3f3f46&amp;logoColor=fff&amp;labelTextColor=fff&amp;valueTextColor=fff&amp;size=xs"></a>
<a href="LICENSE"><img alt="许可证：MIT" src="https://shieldcn.dev/badge/License-MIT.svg?logo=ri:GoLaw&amp;split=true&amp;color=dfb317&amp;labelColor=3f3f46&amp;logoColor=fff&amp;labelTextColor=fff&amp;size=xs"></a>


<img width="1915" height="1018" alt="DragonUI CoA 版游戏截图" src="https://github.com/user-attachments/assets/41703dda-9d6b-4a33-8567-04fbf2ff8081" />
**面向 Conquest of Azeroth（CoA）服务器的模块化界面插件，采用《魔兽世界》正式服风格。**

发现问题？[到上游仓库提交 Issue](https://github.com/PentSec/DragonUI-CoA/issues).

</div>

### 🐉 基于 NeticSoul 开发的 DragonUI 3.3.5a 版

原项目是为《魔兽世界》3.3.5a（巫妖王之怒）制作的模块化界面插件，采用正式服风格。

<kbd><img alt="DragonUI 游戏内效果" src=".github/readme/cover.jpg"></kbd>

<details>
<summary><strong>查看更多截图（点击展开）</strong></summary>

<kbd><img alt="编辑模式" src=".github/readme/editor-mode.jpg"></kbd>

<kbd><img alt="另一种布局" src=".github/readme/layout.jpg"></kbd>

<kbd><img alt="设置" src=".github/readme/settings.jpg"></kbd>

</details>

## 📦 安装

1. 下载 ZIP 压缩包并解压。
2. 将 `DragonUI` 和 `DragonUI_Options` 两个文件夹复制到 `World of Warcraft/Interface/AddOns/`。
3. 启动游戏，在插件列表中确认这两个插件均已启用。
4. 输入 `/dui` 打开设置。

**从旧版本升级**

1. 删除 `Interface/AddOns/` 中旧版的 `DragonUI` 和 `DragonUI_Options` 文件夹。
2. 按上述步骤安装新版本。
3. 在游戏中输入 `/dui`，打开**配置文件（Profiles）**，点击**重置配置文件（Reset Profile）**以应用新版本的默认设置。**此操作会清除原有设置和框体位置。**

## ✨ 功能

### ⚙️ 核心界面

- 🧩 **模块化系统**：各主要界面组件均可独立启用或停用。
- 🎛️ **设置面板**：包含数百个选项，支持配置文件，可通过搜索直接跳转到对应设置。
- ✏️ **编辑模式**：几乎所有界面元素都能移动，支持实时显示 X/Y 坐标、逐像素微调，并可在框体旁直接调整其设置。
- 📋 **布局预设**：可保存和加载整套界面布局，也可通过分享码导入、导出。
- 👁️ **显示规则**：框体可设为鼠标悬停时显示、仅战斗中显示、战斗中隐藏或始终隐藏。
- 🔍 **自定义界面缩放**：范围为 0.40 至 1.15，超出暴雪默认设置的范围。
- 🌍 **多语言支持**：英语、西班牙语（西班牙和墨西哥）、德语、法语、葡萄牙语、俄语、韩语、简体中文和繁体中文。

### 🖼️ 框体与条形界面

- 💚 **单位框体**：玩家、目标、焦点、小队、宠物、目标的目标和焦点的目标框体支持正式服高清或 WoW Forever 风格，另有首领框体。
- 🐉 **单位框体扩展**：精英龙形装饰、职业与种族头像、加粗血条模式及隐藏头像模式（测试版）。
- 🩹 **单位框体叠层**：显示治疗预估、吸收护盾和掉血动画。
- 🏷️ **姓名板**：提供现代和经典两种风格，支持施法条、减益效果、仇恨颜色、任务及稀有怪物图标。友方姓名板可设为仅显示名字。
- 🎯 **动作条**：可配置网格布局、显示规则和按钮间距，另有姿态条、宠物条、图腾条、载具条和额外动作条。
- 🔮 **施法条**：支持玩家、目标和焦点，可切换简洁或详细模式，具有正式服风格的打断提示。玩家施法条还可显示延迟和公共冷却时间。
- 🔥 **连击点**：提供正式服和 WoW Forever 两种风格。
- ⏱️ **个人资源显示**和**平砍计时器**。
- 📊 **经验条和声望条**：提供两种风格，可独立移动。
- ✨ **增益与减益效果**：支持自定义边框、计时器和布局。

### 🪟 界面面板

- 🗺️ **世界地图**：带有任务日志侧栏。
- 🛡️ **角色面板**：可随天赋配置切换装备套装。
- 📖 **法术书**、**天赋与雕文**。
- 🔨 **专业技能**：支持收藏配方、筛选和搜索。
- 🐾 **宠物与坐骑**收藏界面。
- ❗ 正式服风格的**任务对话、商人、邮箱、飞行地图和拾取窗口**。
- 📦 Esc 菜单内的**插件管理器**。

### 🎒 物品管理与导航

- 👜 **背包**：可选择正式服风格皮肤或 **Bagster** 整合背包窗口。
- 🧹 **物品整理**：支持背包、银行和公会银行，可锁定物品格。
- 🧭 **小地图**：提供正式服和 WoW Forever 风格，可选圆形或方形（兼容 SexyMap），支持动态边框装饰、插件按钮收纳和采集模式。
- 📜 **任务追踪**：可直接点击任务物品，也可追踪配方。

### 🧰 实用功能

- 💬 **聊天增强**：支持界面皮肤、输入框位置与透明度调整、网址识别、聊天复制、链接鼠标提示和职业染色。
- 💎 **物品品质边框**及装备物品等级显示。
- 💡 **鼠标提示增强**：支持按职业显示边框颜色，另有**距离指示器**。
- 🌙 **深色模式**：提供三档强度预设，并支持自选颜色。
- 🤖 **自动化**：自动修理、出售垃圾、接受好友或公会成员的邀请，以及满级时自动选择贪婪或分解。
- ⌨️ **交互式按键绑定**和按下按键时施法。
- 🎉 **升级横幅**：显示当前等级新解锁的内容。
- 🖥️ 支持 **DirectX 9Ex**（`SET gxApi "d3d9ex"`）。

输入 `/dui` 打开设置面板，即可查看更多自定义选项。

## 🔧 命令

| 命令 | 功能 |
|------|------|
| `/dui` | 打开设置 |
| `/dui edit` | 切换编辑模式 |
| `/dui farm` | 切换小地图的采集模式 |
| `/dui help` | 列出所有命令 |
| `/sort` | 整理背包 |
| `/tt <message>` | 密语当前目标 |
| `/rl` | 重载界面 |

## 💬 社区

加入 Discord 社区，获取帮助、分享界面配置并关注开发进展。

<a href="https://discord.gg/C9PDJEr2uh"><img alt="加入 DragonUI Discord 社区" src="https://discord.com/api/guilds/381471631643639820/widget.png?style=banner2"></a>

## 🏆 荣誉榜

榜单展示提交 Issue 和拉取请求最多的用户，每月更新。

<!-- hall-of-fame:start -->
<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-head-dark.svg"><img width="49.9%" align="top" alt="Issue 提交榜前十名" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-head-light.svg"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-head-dark.svg"><img width="49.9%" align="top" alt="贡献者榜前十名" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-head-light.svg"></picture><br>
<a href="https://github.com/Marewick"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-1-dark.svg"><img width="49.9%" align="top" alt="Marewick" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-1-light.svg"></picture></a><a href="https://github.com/PentSec"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-1-dark.svg"><img width="49.9%" align="top" alt="PentSec" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-1-light.svg"></picture></a><br>
<a href="https://github.com/mikki33"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-2-dark.svg"><img width="49.9%" align="top" alt="mikki33" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-2-light.svg"></picture></a><a href="https://github.com/tje3d"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-2-dark.svg"><img width="49.9%" align="top" alt="tje3d" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-2-light.svg"></picture></a><br>
<a href="https://github.com/Vortikai"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-3-dark.svg"><img width="49.9%" align="top" alt="Vortikai" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-3-light.svg"></picture></a><a href="https://github.com/Andyk10"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-3-dark.svg"><img width="49.9%" align="top" alt="Andyk10" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-3-light.svg"></picture></a><br>
<a href="https://github.com/Flecked42"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-4-dark.svg"><img width="49.9%" align="top" alt="Flecked42" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-4-light.svg"></picture></a><a href="https://github.com/nadugi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-4-dark.svg"><img width="49.9%" align="top" alt="nadugi" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-4-light.svg"></picture></a><br>
<a href="https://github.com/ARxenon"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-5-dark.svg"><img width="49.9%" align="top" alt="ARxenon" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-5-light.svg"></picture></a><a href="https://github.com/Raz0r1337"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-5-dark.svg"><img width="49.9%" align="top" alt="Raz0r1337" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-5-light.svg"></picture></a><br>
<a href="https://github.com/kefirok"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-6-dark.svg"><img width="49.9%" align="top" alt="kefirok" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-6-light.svg"></picture></a><a href="https://github.com/sorcerer-merlin"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-6-dark.svg"><img width="49.9%" align="top" alt="sorcerer-merlin" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-6-light.svg"></picture></a><br>
<a href="https://github.com/Raz0r1337"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-7-dark.svg"><img width="49.9%" align="top" alt="Raz0r1337" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-7-light.svg"></picture></a><a href="https://github.com/akawula"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-7-dark.svg"><img width="49.9%" align="top" alt="akawula" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-7-light.svg"></picture></a><br>
<a href="https://github.com/TonyG-Bot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-8-dark.svg"><img width="49.9%" align="top" alt="TonyG-Bot" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-8-light.svg"></picture></a><a href="https://github.com/MarrowB83"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-8-dark.svg"><img width="49.9%" align="top" alt="MarrowB83" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-8-light.svg"></picture></a><br>
<a href="https://github.com/zacone33"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-9-dark.svg"><img width="49.9%" align="top" alt="zacone33" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-9-light.svg"></picture></a><a href="https://github.com/Ahmedrn"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-9-dark.svg"><img width="49.9%" align="top" alt="Ahmedrn" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-9-light.svg"></picture></a><br>
<a href="https://github.com/jimylima00-png"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-10-dark.svg"><img width="49.9%" align="top" alt="jimylima00-png" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/issuers-10-light.svg"></picture></a><a href="https://github.com/Stefan2102"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-10-dark.svg"><img width="49.9%" align="top" alt="Stefan2102" src="https://raw.githubusercontent.com/NeticSoul/DragonUI/hall-of-fame/rows/contributors-10-light.svg"></picture></a>
</p>
<!-- hall-of-fame:end -->

## 🙏 致谢与参考

DragonUI 使用或参考了以下插件作者与项目的原创成果、代码和设计思路。各项来源及用途见下表，许可证详见 [`THIRD_PARTY_NOTICES.md`](DragonUI/THIRD_PARTY_NOTICES.md)。

<details>
<summary><b>插件与参考项目（16 项）</b></summary>

| 项目 | 作者 | 贡献 |
|---------|--------|-------------|
| [Dragonflight UI (Classic)](https://github.com/Karl-HeinzSchneider/WoW-DragonflightUI) | Karl-HeinzSchneider | 主要设计参考，改编了部分代码与贴图（MIT） |
| [New Era](https://www.curseforge.com/wow/addons/new-era-retail-ui-in-classic) | Ashgaroth | DragonUI_NewEra 的上游项目。参考了天赋、法术书、商人、角色面板、世界地图及正式服风格姓名板的设计，并通过该项目获取天赋贴图（暴雪美术素材） |
| [DragonUI_NewEra](https://github.com/ghbset/DragonUI_NewEra) | ghbset, [LoneBrownie](https://github.com/LoneBrownie)及其他贡献者 | 参考了角色面板、天赋、商人、收藏界面和世界地图的美术与布局，并通过该项目获取暴雪贴图 |
| [pretty_actionbar](https://github.com/s0h2x/pretty_actionbar) / [pretty_minimap](https://github.com/s0h2x/pretty_minimap) | s0h2x | 动作条和小地图的最初灵感来源，部分贴图取自这两个项目（暴雪美术素材） |
| [RetailUI](https://github.com/a3st/RetailUI) | a3st (Dmitriy) | 改编了小地图、增益框体及 API 辅助代码和贴图（MIT） |
| [KPack](https://github.com/bkader/KPack) | bkader | 改编了聊天增强代码（MIT/X）。Bagster 中的 Combuctor 代码及 GearScoreLite 公式也来自该项目 |
| [Combuctor](https://github.com/Jaliborc/Combuctor) | Jason Greer (Tuller), João Cardoso (Jaliborc) | Bagster 的代码通过 KPack 改编自 Combuctor 4.2（MIT） |
| [NotPlater](https://github.com/RichSteini/NotPlater) | RichSteini | 改编了设置面板中法术筛选对话框的代码（MIT） |
| [SexyMap](https://github.com/funkydude/SexyMap) | funkydude | 经授权使用小地图边框预设与旋转辅助代码 |
| [GearScore / GearScoreLite](https://www.wowinterface.com/downloads/info14865-GearScoreLite.html) | Mirrikat45 | 角色面板中的装备评分公式 |
| [BankStack](https://github.com/kemayo/wow-bankstack) | kemayo | 背包整理功能的灵感来源 |
| [UnitFrameLayers](https://github.com/RomanSpector/UnitFrameLayers) | RomanSpector | 治疗预估与吸收叠层的灵感来源，并通过该项目获取叠层贴图（暴雪美术素材） |
| [SnowfallKeyPress](https://www.wowinterface.com/downloads/info15078-SnowfallKeyPress.html) | Dayn | 按下按键时施法的灵感来源 |
| [oGlow](https://github.com/haste) | haste | 物品品质边框的设计思路 |
| [ElvUI-WotLK](https://github.com/ElvUI-WotLK/) | ElvUI team | 参考了设置面板按需加载、斜杠命令和战斗队列的实现方式 |
| [Quartz](https://github.com/Nevcairiel/Quartz) | Hendrik Leppkes | 延迟指示器的设计思路 |

</details>

<details>
<summary><b>贡献者（20 位）</b></summary>

| 贡献者 | 名称 | 贡献 |
|---------|--------|-------------|
| [PentSec](https://github.com/PentSec) | PentSec | 协作开发。重做 Bagster，开发低血量警报和升级模块，加入界面语言切换与版本检查，修复聊天复制和宠物面板，并制作了拾取窗口皮肤、世界地图、法术书、天赋、商人模块及隐藏头像单位框体的初版，以及法术书美术素材 |
| [dadec666](https://github.com/dadec666) | dadec666 | 插件管理器、方形小地图样式、飞行地图与邮箱皮肤 |
| [tje3d](https://github.com/tje3d) | Moein Porkamel | 自动修理与出售垃圾、自动贪婪或分解、自动接受邀请、小地图采集模式、鼠标提示相对光标的偏移设置，以及公共冷却指示器 |
| [Andyk10](https://github.com/Andyk10) | Andyk | 在鼠标提示中显示法术 ID 和各角色的物品数量，显示已装备物品的修理费用，加入自动物品比较与拾取窗口自动隐藏，修复小号金币统计和引导法术跳数 |
| [sorcerer-merlin](https://github.com/sorcerer-merlin) | Sorcerer Merlin | 拾取窗口的自动拾取条目、小地图插件按钮间距，以及小地图编辑时的边界限制修复 |
| [manatactical](https://github.com/manatactical) | Manatactical | 仅显示当前目标姓名板的筛选功能 |
| [CrimsonHollow](https://github.com/CrimsonHollow) | CrimsonHollow | 参与开发加粗血条 |
| [RovBot](https://github.com/RovxBot) | RovBot | 动作条网格与预设系统 |
| [Marrow](https://github.com/MarrowB83) | Marrow (Pexie) | 参与开发微型菜单、施法条和单位框体 |
| [Andrew Kawula](https://github.com/akawula) | Andrew Kawula | 修复占领进度条的位置 |
| [WYPanda](https://github.com/1825679767) | WYPanda | 中文本地化，并修复小地图插件按钮收纳、寻求组队和小队高亮效果的问题 |
| [Štefan](https://github.com/Stefan2102) | Štefan | 新角色的默认配置文件、聊天链接鼠标提示，以及姓名板修复 |
| [yetanotherneuron](https://github.com/yetanotherneuron) | yetanotherneuron (yan) | 玩家增益布局选项、在鼠标提示中显示光环来源，以及姓名板名字修复 |
| [ZephZae](https://github.com/thezephyrsong) | ZephZae | 修复 AbsorbsMonitor 的区域判断和缩放，添加收藏界面微型按钮，并提供银行物品堆叠的实现参考 |
| [WillScarlettOhara](https://github.com/WillScarlettOhara) | WillScarlettOhara | 修复施法条的事件匹配 |
| [Ambitosis](https://github.com/Ambitosis) | Ambitosis | 修复 Questie 兼容性问题 |
| [5Buttons](https://github.com/5Buttons) | 5Buttons | 重构图集系统 |
| [Chill Guy](https://github.com/Chill-Guy-Hub) | Chill Guy | 为微型菜单和背包栏加入始终隐藏选项 |
| [Raz0r](https://github.com/Raz0r1337) | Raz0r (St0ny) | 德语本地化 |
| [nadugi](https://github.com/nadugi) | nadugi | 韩语本地化 |

</details>

名单有遗漏？[请告知原作者](https://github.com/PentSec/DragonUI-CoA/issues)。

感谢所有参与早期版本测试、反馈问题和翻译 DragonUI 的玩家，也感谢为本项目打下基础的开源插件社区。

## 📜 许可证

DragonUI 的原创代码采用 [MIT 许可证](LICENSE)。随附的库、字体以及改编自其他项目的代码各自沿用原许可证。SexyMap 边框预设经作者授权收录。详情请参阅 `DragonUI/` 插件文件夹内的 [`THIRD_PARTY_NOTICES.md`](DragonUI/THIRD_PARTY_NOTICES.md) 和 [`LICENSES/`](DragonUI/LICENSES/)。插件中收录的《魔兽世界》游戏美术素材（包括 `DragonUI/Textures/` 下的大部分贴图）版权归暴雪娱乐所有，不适用 MIT 许可证，仅限配合游戏使用。

## 📎 免责声明

DragonUI 是玩家制作的免费插件，不出售任何内容，也不提供游戏内优势。本插件与暴雪娱乐无关联，也未获得其背书。
