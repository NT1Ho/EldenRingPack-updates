# 艾尔登法环整合包更新器

一键安装和更新联机整合包，并带着 MOD 启动游戏。适用于 Steam 正版，游戏版本 1.17.2。

**[下载更新器](https://github.com/NT1Ho/EldenRingPack-updates/releases/latest)**

## 使用方法

1. 用 Steam 装好艾尔登法环。
2. 把下载的 EXE 放进 `ELDEN RING\Game` 文件夹（和 `eldenring.exe` 在一起），双击运行。
3. 打开 Steam，点“启动联机版”。第一次会让你填联机密码，和朋友填同一个。

联机道具在赐福点休息后获得，名字是英文：房主用 Tiny Great Pot 开房，其他人用 Effigy of Malenia 加入，离开时每个人都用 Separating Mist。

联机存档和原版存档是分开的。**不要把联机存档改回原版存档，可能会被封号。** 想玩原版，直接从 Steam 启动。

## 包含的 MOD

更新器从作者的官方地址下载 MOD，并核对 SHA-256。只有 Transmogrify Armor 存放在本仓库，它的 MIT 许可证允许分发，安装包原样保留并附带许可证。

| MOD | 作用 | 获取方式 |
|---|---|---|
| [Seamless Co-op](https://www.nexusmods.com/eldenring/mods/510) | 全程联机 | 自动 |
| [Unlock the framerate](https://www.nexusmods.com/eldenring/mods/216) | 解除 60 帧上限 | 自动 |
| [RadialMenu](https://github.com/LorenzoFerri/RadialMenu) | 魔法和道具轮盘 | 自动 |
| [小地图](https://github.com/kubilaiswf/kubilaiswf-minimap) | 右上角小地图，只显示捡过地图碎片的地方；F10 开关，F11 缩放 | 自动 |
| [Remove vignette](https://www.nexusmods.com/eldenring/mods/177) | 去掉画面暗角 | 自动 |
| [Elden Ring DLSS](https://github.com/masonpetrosky/EldenRingDLSS) | 可选，仅 RTX 显卡，勾选后启用，默认质量档 | 自动 |
| [QuestPath](https://www.nexusmods.com/eldenring/mods/10363) | 记录已遇到的 NPC 任务，默认不剧透 | 可选，见下 |
| [Transmogrify Armor](https://www.nexusmods.com/eldenring/mods/3596) | 盔甲幻化 | 自动 |
| [Better Camera](https://www.nexusmods.com/eldenring/mods/10664) | 大型敌人自动拉远镜头 | 可选，见下 |

标“可选”的两个 MOD，作者只允许在 Nexus 下载。想用的话自己从 Nexus 下载，不用解压，更新器会自动识别。不装不影响联机。

由 [me3](https://github.com/garyttierney/me3) 加载，DLSS 使用 [ReShade](https://reshade.me)。所有 MOD 的版权归各自作者。
