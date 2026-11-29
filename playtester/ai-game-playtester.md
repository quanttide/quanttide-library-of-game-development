# AI-Game-Playtester 精读

[iyan-tc/AI-Game-Playtester](https://github.com/iyan-tc/AI-Game-Playtester) · 0★ · MIT · Python · 最近推送 2026-11-26（数据查证 2026-11-29）

## 定位

用真实浏览器画面驱动网页游戏试玩：玩家有可配置的目标、耐心与退出意愿，每次决策留下预期、情绪、操作、前后截图与费用；persona 可断点恢复，跑批受预算上限约束。中文文档，仓库自带原创 Canvas 游戏验证整条链路。

## 为何入选

它的**步记录字段**是 lab `StepRecord`（观察/动作/反应）的超集，多出的两样 lab 迟早要：**预期 vs 实际**（「我以为会怎样、实际怎样」的落差是 finding 的天然素材）与**逐步费用**（ROADMAP 的 10 组档案批量回放跑真模型，没有费用账本就不敢跑）。每步带情绪记录，也是「给 `Finding.emotion` 补证据来源」的现成结构。

## 读什么（按序）

1. `README.md` 的 **多模态模型** 与 **并发与费用** 两节——价目、预扣、并发的口径
2. `playtester/models.py`——步记录与 persona 的 Pydantic schema，先看数据结构
3. `playtester/agent.py`（单步决策）与 `playtester/llm_client.py`、`providers.py`（三家供应商接法，对照 lab 的 `ChatProvider`）
4. `playtester/budget.py`——调用前原子预扣最高费用、响应后按实际结算、超时占用预留
5. `playtester/memory.py`——persona 断点恢复（checkpoint），对应 ROADMAP 轨迹回放的续跑需求
6. `playtester/fleet.py`、`parallel.py`——多 persona 批量与预算均分
7. `games/demo/personas/` 角色卡样例、`config/models.yaml` 模型价目表

## 可借鉴的机制

- **步 schema**：预期、情绪、操作、前后截图、费用五件套
- **原子预扣-结算账本**：每次调用先扣最高价、按实结算、未知费用留待下一次——批量回放的费用纪律
- **persona checkpoint**：断了能续，批量跑不怕中断

## 注意

它走真实浏览器 + 视觉识别，lab 是进程内适配器，识别部分用不上；README 含私有部署、加密归档、GitHub Actions 调度等章节，与研究无关，跳过。
