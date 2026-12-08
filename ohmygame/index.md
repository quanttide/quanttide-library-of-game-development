# OhMyGame 调研

用 AI 做游戏的开源工作室：[WhiteTowerAI/ohmygame](https://github.com/WhiteTowerAI/ohmygame)。查证日期 2026-12-08，出处见文末。

结论先说：**它是「做游戏的」，不是「评游戏的」**。你描述一句话，agent 起草设计文档、做美术、写代码、自己玩一遍确认能跑通，再发布成一个浏览器链接。试玩只是制作闭环里顺手验的一环——评判方和制作方是同一个 agent，没有玩家档案、没有独立复核、发现不带可重放的证据，与 `playtester/` 的实验室主线正交。对本仓的价值是选型参照。

## 项目数据

GitHub API 2026-12-08 查证：

- 5854★ · 671 fork · Apache-2.0（名称与标志不在授权内）· TypeScript · 开放 issue 33
- 创建 2026-08-11，最近推送 2026-12-08（查证当天仍在推）
- 34 个 release 全是 prerelease：v0.0.0-beta.1（2026-10-05）→ v0.0.0-beta.5.14（2026-12-04），两个月 34 版
- 出品方 White Tower（组织 2024-11 创建，8 个公开仓），配套仓 ohmygame-skills / ohmygame-plugins / ohmygame-examples
- 桌面应用只发 macOS（Apple 芯片）与 Windows x64，Intel Mac 与 Linux 在 roadmap（README 自陈）；源码构建要 Bun 1.4.5+、Node 22.19+

## 怎么工作

主链路（README 原文核对）：

1. 你描述想做的游戏 → agent 起草设计文档、生成美术、写代码
2. 实时预览里跑起来，agent 亲自上手玩（工具 `game_use`：open / inspect / act / capture / close），发现问题就修
3. 发布成一个链接：谁都能在浏览器里玩，游戏进社区；多人游戏的房间、玩家登录、存档、排行榜随发布一起上线
4. 设计文档、图片、视频、3D、音频和代码放在同一块画布上，不在五六个工具间倒腾

模型不内置：用 Claude Code、Codex、OpenCode 这类已有的编程 agent 驱动，或接 README 自陈的 40 多家模型服务商、用自己的 key（不按次收费）；反过来也行——走 MCP 让你自己的 agent 使用它的画布、媒体生成与试玩能力。daemon 拥有 Pi sessions，它构建在 Pi agent 上（仓库 topics 标 `pi-agent`）。

README 展示团队用它做的三款游戏：互动电影、岛屿建造、卡牌构筑 Roguelike。

## 试玩这一环

对 `playtester/` 主线有参照价值的三点：

- **动作接口**：`game_use` 的 open / inspect / act / capture / close，配截图与录屏（`recordStart` / `recordStop`，最长 60 秒）——agent 玩一局的最小动作面
- **分档检查**：配套 Game Playtest skill 按 smoke / feature / bug regression / visual / performance 选检查面，不默认全量跑
- **边界自陈**：skill 原文「A build or one screenshot is not a full playtest; automated metrics do not prove enjoyment, sound quality, balance or retention」——构建通过或一张截图不算试玩，自动化指标证明不了好玩、音质、平衡、留存

它缺的正是 lab 在补的：无玩家档案、无第三方评判、发现不带可重放的证据。

## 对本仓的用途

- **选型**：apps/ 要不要借 AI 工作室做，看它——开源免费、自带 key、可源码构建（源码构建版无遥测；正式版的使用数据与崩溃报告可在设置关掉；项目与密钥留本机，提示词直发所选服务商）
- **引擎与平台覆盖面**：预装插件覆盖 Godot、Unity、Unreal、Blender、Aseprite、Tiled，以及微信小游戏、抖音小游戏——对照本仓选型
- **发布形态**：网页游戏（Phaser、Three.js、React Three Fiber）最顺，General Game 不限引擎；多人联机免自己架服务器

## 注意

- 版本 0.0.0-beta，README 自陈 Beta 阶段「难免有粗糙的地方」
- Apache-2.0 不含名称与标志
- Windows 版未代码签名，首次安装 SmartScreen 会警告

## 出处

- 元数据（星数、fork、许可证、语言、创建与推送时间、release、topics）：GitHub API `repos/WhiteTowerAI/ohmygame` 与 `releases`，2026-12-08
- 主链路、功能、隐私、构建：仓库 `README.md` / `README.zh-CN.md`（同日读取）
- 架构入口与 `game_use` 落点：`docs/README.md`、`docs/external-agents.md`
- 试玩细则与边界原文：WhiteTowerAI/ohmygame-skills 的 `collections/web-game-studio/game-playtest/SKILL.md`
