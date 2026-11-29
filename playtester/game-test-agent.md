# game-test-agent 精读

[xionghuazhou/game-test-agent](https://github.com/xionghuazhou/game-test-agent) · 0★ · MIT · Python · 最近推送 2026-11-26（数据查证 2026-11-29）

## 定位

三 agent 分工的游戏测试系统：master 规划测试路径 → executor 实际操作游戏 → analyzer **跨步比对游戏状态**判是不是 bug，出结构化报告（严重度、推理、知识库引用、网页证据、截图，同根因自动去重）。内置一个植了 3 个 bug 的 demo RPG，开箱跑通全环；切一个配置开关改用 PyAutoGUI 控真实游戏窗口。

## 为何入选

ROADMAP「用模型替换 `build_judgment` 的规则归因与情感字段」需要一个范本：**分析员该怎么读整条轨迹**。它的跨步推理提示词是现成答案——「历史伤害 5/11/9，这步掉 78 且 HP 转负」，即拿轨迹证据说话。它的报告结构（严重度/归因/证据/去重）也是 lab `Judgment` 升级的对照物。

## 读什么（按序）

1. `README.md`（有中文版 `README.zh-CN.md`）——架构图与特性表
2. `backend/app/agents/analyzer_agent.py`——**重点**：跨步状态怎么比、推理怎么落成结构化报告
3. `backend/app/agents/master_agent.py`（计划）、`executor_agent.py`（执行）——看三者分工的接口
4. `backend/app/workflow/`——编排；`backend/app/services/` 与 `automation/`——游戏控制与状态采集
5. demo RPG 与 3 个植入 bug 的位置（README 演示段）——对照 lab 的 `tests/fixtures/story.json`

## 可借鉴的机制

- **跨步状态推理的提示词**：把轨迹证据（历史值 vs 本步值）喂给分析员，让归因有据
- **LLM 挂掉时的确定性兜底**：负 HP、NaN、无响应状态即使模型失败也照报——lab 的规则 `build_judgment` 应继续当这个兜底
- **同根因去重**：多步现象合成一条 finding，对应 lab 按轨迹归纳 findings

## 注意

0★；窗口模式（PyAutoGUI）与 lab 的进程内适配器无关；RAG 知识库与联网搜索是它的扩展项，lab 不需要。
