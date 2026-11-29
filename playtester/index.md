# 虚拟玩家智能体参考

与实验室主线（[examples/quanttide-game-lab](https://github.com/quanttide/quanttide-game-lab)：玩家档案 → 游玩轨迹 → 证据步可校验评判）同思路或可对照的 GitHub 开源项目。星数、许可证、语言、最近推送查证自 GitHub API，项目做法查证自各仓 README，查证日期 2026-11-29。

结论先说：**有同类，但没有大体量成熟项目**。档案驱动的试玩智能体一簇全是 0–2 星的小型实现（多为 2025–2026 年的个人项目与黑客松作品）；没有一家做齐 lab 的三件套——玩家档案、证据步可校验评判、游戏与模型双可换插件，各家只占其中一角。星数过百的两簇都与 lab 相反：一簇拿模型当评估对象，一簇只在对局里当玩家、不评游戏。

## 精读拆解

四个入选项目的逐篇拆解（定位、读什么、可借鉴机制、注意）：

- [playtest-lab](./playtest-lab.md)：复现门禁与 bot/persona 双轨分工
- [synthetic-playtest](./synthetic-playtest.md)：植入缺陷答案键，给评判打分
- [ai-game-playtester](./ai-game-playtester.md)：预期/情绪/操作/截图/费用的步记录与账本
- [game-test-agent](./game-test-agent.md)：分析员跨步读轨迹，模型判 bug 的范本

## 档案驱动的试玩智能体（直接同类）

扮演玩家把游戏玩一遍、产出报告的项目：

| 项目 | 数据（查证 2026-11-29） | 做法与 lab 的对应 |
|------|------------------------|-------------------|
| [miandbits/playtest-lab](https://github.com/miandbits/playtest-lab) | 1★ · MIT · JavaScript · 2026-10 | 确定性 bot 管「坏没坏」，AI persona 管「清楚吗、好玩吗」：按 rubric 打分（10 秒/60 秒清晰度、能动性、张力、重玩意愿）并强制列出最没底的时刻；persona 报的问题未复现不入报告——复现门禁与证据步校验同思路 |
| [KARTIK-PANDEY-KP/synthetic-playtest](https://github.com/KARTIK-PANDEY-KP/synthetic-playtest) | 0★ · MIT · JavaScript · 2026-09 | persona 舰队专找困惑、无聊、不公平这类**主观**缺陷（多数同类只找崩溃）；自建植入缺陷的答案键（`ledger.json`），可算查准查全——「评判可校验」的另一条实现 |
| [iyan-tc/AI-Game-Playtester](https://github.com/iyan-tc/AI-Game-Playtester) | 0★ · MIT · Python · 2026-11 | 玩家有可配置的目标、耐心与退出意愿，每步记录预期、情绪、操作、前后截图与费用，persona 可恢复、带预算上限——逐步情绪记录与 lab 的 `Finding.emotion` 同型 |
| [xionghuazhou/game-test-agent](https://github.com/xionghuazhou/game-test-agent) | 0★ · MIT · Python · 2026-11 | 计划 → 执行 → 分析三 agent：分析员跨步比对游戏状态判 bug，出结构化报告（严重度、推理、截图、知识库引用）；内置植 3 个 bug 的 demo RPG——分析员即 lab 的 `judge`，跨步状态即轨迹证据 |
| [soilrist/muse-playtester](https://github.com/soilrist/muse-playtester) | 0★ · 无许可证 · Python · 2026-11 | 看屏幕、按键，像人一样玩；模型报 bug 之外有固定规则兜底（按键屏没动、玩家卡死）与引擎日志归档，报告可复现——规则兜底与 `build_judgment` 的规则归因同思路 |
| [TianWenzzzh/playtest-ai-playtester](https://github.com/TianWenzzzh/playtest-ai-playtester) | 0★ · MIT · Python · 2026-11 | 中文「AI 试玩员」：自动试玩找卡关，把缺陷固化成可确定性重放的复现包（种子 + 动作序列 + 哈希），修完原样重放复验——「可重放的轨迹」与 lab 的轨迹回放器方向一致 |
| [gmy0150/game-player-personas](https://github.com/gmy0150/game-player-personas) | 1★ · 无许可证 · — · 2026-10 | 按题材（RPG/FPS/沙盒…）展开一组品味不同的虚拟玩家（战斗流、构筑流、探索流…），agent 先检查真实游戏，再各按视角评手感、进度、上手——`PlayerProfile` 的品味分型版 |
| [ResInferrer/Game-Agnostic-Cognitive-Player](https://github.com/ResInferrer/Game-Agnostic-Cognitive-Player) | 2★ · MIT · Python · 2026-06 | 只靠屏幕感知与最小动作空间，不知规则从零学、形成内部世界模型，换游戏只换 I/O 适配器——「游戏可换插件」的极端版；是学习研究，不产评判 |

## 数字玩家（对局里当人，不评游戏）

| 项目 | 数据 | 说明 |
|------|------|------|
| [fuxiAIlab/CivAgent](https://github.com/fuxiAIlab/CivAgent) → 现址 [asdqsczser/CivAgent](https://github.com/asdqsczser/CivAgent) | 原仓 169★ / 现址 9★ · MPL-2.0 · Python · 2025-03 后无更新 | LLM 类人智能体在策略游戏 Unciv 里当数字玩家（论文 arXiv 2502.20807），解决玩家找不到真人对局、攒数据飞轮；原仓 README 声明已迁移，两仓并存 |
| [oil-oil/wolfcha](https://github.com/oil-oil/wolfcha) | 754★ · Apache-2.0 · TypeScript · 2026-11 活跃 | AI 狼人杀：真人占一个座位，LLM 玩家填其余——LLM 玩家当玩伴的成熟产品 |
| [niveck/LLMafia](https://github.com/niveck/LLMafia) | 27★ · MIT · Python · 2025-11 | LLM 异步与人类玩狼人杀 |

## 同题不同路：不模拟玩家的游戏测试

| 项目 | 数据 | 说明 |
|------|------|------|
| [Yanjieij/GameGuard-public](https://github.com/Yanjieij/GameGuard-public) | 11★ · MIT · Python · 2026-05 | 中文 LLM Agent QA 流水线：读策划文档 → 抽机器可验证不变式 → 生成用例 → 双沙箱执行 → 差分回归出 Bug 单；spec-driven，全程不模拟玩家，README 自己把「RL Agent 玩游戏」与「Spec-driven LLM Agent」列为行业两条路 |

## 反方向：拿模型当评估对象（用游戏考 LLM，不是用 LLM 考游戏）

| 项目 | 数据 | 说明 |
|------|------|------|
| [lmgame-org/GamingAgent](https://github.com/lmgame-org/GamingAgent) | 1015★ · MIT · Python · 2025-11 | ICLR 2026 的 LMGame Bench：用一列电子游戏评 LLM/VLM，附提升模型游戏表现的 harness |
| [Farama-Foundation/ChatArena](https://github.com/Farama-Foundation/ChatArena) | 1573★ · Apache-2.0 · Python · 2025-08 | 多智能体语言游戏环境，目标是发展模型的交流协作能力 |
| [microsoft/SmartPlay](https://github.com/microsoft/SmartPlay) | 145★ · CC-BY-4.0 · Python · 2024-04 起停更、已归档 | 用多种游戏测 LLM 能力的基准，评估对象是模型 |

## 文献入口

- [git-disl/awesome-LLM-game-agent-papers](https://github.com/git-disl/awesome-LLM-game-agent-papers)（979★ · 2026-06）：ACM CSUR 综述《A Survey on Large Language Model-Based Game Agents》的论文清单，追同类研究从这里进。

## 出处

- 各项目元数据（星数、许可证、语言、最近推送）：GitHub API `repos/{owner}/{repo}`，2026-11-29 逐仓查证
- 各项目做法：对应仓库 README（同日读取），表中描述均由 README 原文核对
- 检索关键词：`LLM player agent game`、`game playtesting agent`、`AI playtester`、`playtest agent LLM`、`persona playtest`、`simulated player`、`游戏测试 LLM`、`试玩 agent` 等，按星数排序复核
