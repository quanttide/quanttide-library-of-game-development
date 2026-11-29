# synthetic-playtest 精读

[KARTIK-PANDEY-KP/synthetic-playtest](https://github.com/KARTIK-PANDEY-KP/synthetic-playtest) · 0★ · MIT · JavaScript · 最近推送 2026-09-08（数据查证 2026-11-29）

## 定位

persona 舰队像真人 beta 测试员一样玩你的游戏，专找**困惑、无聊、不公平**这类主观缺陷——多数同类只找崩溃。因为游戏是它自己建的、植入了已知缺陷（`ledger.json` 答案键），所以能公布查准/查全分数，还能用诱饵测假阳性。

## 为何入选

lab 的核心未验证问题是「10 组档案跑出来的评判差异，哪份更对」。它给了唯一硬办法：**答案键**——先植入缺陷，再算 persona 报告命中了多少、误报了多少。ROADMAP「按档案分组出校准报告」要的打分办法就在这里。

## 读什么（按序）

1. `docs/GAME.md`——答案键本体：植入了哪些缺陷、放在哪
2. `docs/PLAN-PLATFORM.md`——orchestrator、verifier、报告与记分卡的设计
3. `packages/persona-mcp/`——**persona 强制执行住在感官门里，不在提示词里**：`brief.mjs`（档案注入）、`tools.mjs`（工具白名单）、`proof-redaction.mjs`（证据脱敏）、`session.mjs`（会话）
4. `packages/analysis/`——报告聚类与对照 `ledger.json` 打分
5. `spikes/`——实验记录（含视觉能力验证），看它怎么先证明「agent 能看见」再搭系统

## 可借鉴的机制

- **答案键评估**：植入缺陷 ↔ 报告命中 → 查准、查全、诱饵假阳性——给评判管线打分
- **档案放感官门**：persona 的约束由中间层控制它「能看见什么、能动什么」，而不是靠提示词嘱咐——lab 换档案时的行为一致性可以借这招

## 注意

0★ 单人黑客松项目，**读方法不读代码**；全链路绑定 `gpt-6-astra` via Codex CLI，别指望开箱复用。
