# 文明 VI 离线种子筛选器（Civ6 Offline Seed Finder）

无需启动《文明 VI》游戏本体、无需开图刷重开，直接调用本地《风云变幻》原版地图脚本运行库，在桌面端**多进程并发离线筛选**指定自然奇观与精确距离的开局地图种子，并支持**交互式六边形地图预览**。

> **直接下载（标准版）**：[点击下载 Civ6-Offline-Seed-Finder.exe（v2.2.6）](https://github.com/Loquacious-Q/civ6-offline-seed-finder/releases/latest/download/Civ6-Offline-Seed-Finder.exe)  
> **单奇观贴脸回滚版**：[点击下载 Civ6-Offline-Seed-Finder-Single-Adjacent.exe（v2.2.7）](https://github.com/Loquacious-Q/civ6-offline-seed-finder/releases/download/v2.2.7/Civ6-Offline-Seed-Finder-Single-Adjacent.exe)  
> **Beta 测试版（双奇观版）**：[点击下载 Civ6-Offline-Seed-Finder-Two-Wonders-Beta.exe（v2.3.4-beta）](https://github.com/Loquacious-Q/civ6-offline-seed-finder/releases/download/v2.3.4-beta/Civ6-Offline-Seed-Finder-Two-Wonders-Beta.exe) ｜ 前往 [Releases 发布页](https://github.com/Loquacious-Q/civ6-offline-seed-finder/releases) 查看全部版本。

---

## 核心特性

- **原版脚本离线还原**：直接调用本地游戏目录中的 `HavokScript_FinalRelease.dll`、XML 配置与规则数据库，筛出的「地图随机种子」与「游戏随机种子」和游戏内新建单人游戏结果一致。
- **精确奇观与距离筛选**：支持全官方自然奇观检索，可精确设定「移民到目标奇观距离」（支持「恰好」或「最多」`N 格`），支持「按奇观推荐排序」与命中难度预估，并可选「保留全部自然奇观」或「仅勾选目标奇观」。
- **双奇观筛选（Beta 版）**：支持勾选「首分城吃第二奇观」，设定第二目标奇观（或任意奇观）及距移民最大格数，自动校验首都陆地可达路线与合规首分城点位并在地图预览中标示。
- **单奇观贴脸回滚版**：锁定移民距离目标奇观恰好 1 格，界面极简，适合专注贴脸开局筛选的玩家。
- **完整开局条件配置**：
  - 支持《风云变幻》官方随机地图脚本（盘古大陆、大陆、群岛、岛屿板块、内海、千湖、镜像等）及对应地图尺寸。
  - 支持指定或随机电脑对手、城邦数量、启动位置（平衡 / 标准 / 传奇 / 镜像）、资源、世界纪元、温度、降雨量、海平面、灾害强度（0–4 级）、起始时代与官方游戏模式（天启、秘密结社、动荡时代、英雄与传奇、垄断与公司等）。
- **多进程并发 + 资源监控**：根据本机逻辑核心数与可用内存自动推荐并发进程数，实时显示试算次数、试算速率、CPU 与内存占用。
- **内置六边形地图预览**：命中后无需进游戏验图，直接在「地图预览」标签页查看全图地形、河流、湖泊、海岸、城市三环范围、移民/奇观/对手位置，鼠标悬停地块即可查看地形、地貌、资源与六项产出（粮/锤/金/科/文/信）。
- **一键复制与导出**：支持单独复制地图/游戏种子、一键复制完整开局设置，或导出为 `.txt` 备忘文件，并保留本次筛选历史记录方便对比切换。

---

## 运行环境与使用步骤

### 前置条件

1. **Windows 10 / 11（64 位）**。
2. 本机已安装 **Steam 版《席德·梅尔的文明 VI》**，并包含 **《风云变幻》（Gathering Storm）** 及官方 DLC（含玛雅与大哥伦比亚包）。
3. 至少使用《风云变幻》规则集进过一次游戏（确保本地已生成规则缓存数据库 `%LOCALAPPDATA%\Firaxis Games\Sid Meier's Civilization VI\Cache\DebugGameplay.sqlite`）。

### 使用方法

1. 下载并双击运行 `Civ6-Offline-Seed-Finder.exe`。
2. 程序会自动识别 Steam 游戏目录；若未自动识别，点击右上角 **「选择游戏目录」** 手动定位到 `Sid Meier's Civilization VI` 根目录。
3. 在左侧设置好玩家领袖、目标自然奇观、移民到奇观距离、地图与气候条件、并发计算进程数，点击 **「开始筛选」**。
4. 命中后可在右侧查看完整参数与 **「地图预览」**，点击 **「复制」** 或 **「导出文本」**，随后打开《文明 VI》→ 创建游戏 → 高级设置，按参数与两项种子填入即可开局。

---

## 注意事项

- 游戏内建图时请保持**关闭第三方模组**、**启用对应官方 DLC**，并核对导出设置中的奇观勾选状态（全选或仅勾选目标奇观）、启动位置、对手与城邦数等参数一致，以确保与离线预览结果完全吻合。
- 本工具为单文件打包的桌面端辅助工具，仅读取本地游戏文件与缓存数据库，不修改任何游戏本体文件，也不联网。
