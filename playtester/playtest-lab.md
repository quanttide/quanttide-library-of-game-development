# playtest-lab 精读

[miandbits/playtest-lab](https://github.com/miandbits/playtest-lab) · 1★ · MIT · JavaScript · 最近推送 2026-10-04（数据查证 2026-11-29）

## 定位

一份试玩小组：确定性 bot 管「坏没坏」（崩溃、规则破坏、软锁、难度曲线，免费跑几千次），AI persona 管「清楚吗、好玩吗」（上手、困惑、手感、重玩意愿，约 $0.40–1.30/次），两路结果写进同一份分级报告 `playtest-report.json` + `report.md`。

## 为何入选

lab 的悬而未决问题是「模型产的 findings 怎么才算数」。它的答案是**复现门禁**：persona 报的问题一律标未复现、踢出结论，bot 的发现因按种子可复现而直接计入——这是 lab `judge.validate` 的升级方向（现在只校验步号存在，还管不了「这条发现能不能重放出来」）。双轨分工也对应 lab 规则评判与模型评判的分界（ROADMAP「用模型替换 build_judgment」）。

## 读什么（按序）

1. `README.md` 的 **Personas** 与 **Report builder** 两节——打分量表与门禁规则的原文
2. `personas/` 五张 persona 卡：`first-timer`、`casual-mobile`、`completionist`、`speedrunner`、`accessibility`——lab `PlayerProfile` 字段的外部参照，看别人把玩家分型分到什么粒度
3. `lab/bots.js`（种子化确定性跑批）与 `lab/classify.js`、`lab/check.js`（问题分级与回归检查）——「可复现所以可信」的实现
4. `CONTRACT.md`——适配器契约，对照 lab 的 `Game` 协议
5. `LESSONS.md`——作者自己的踩坑记录
6. `SKILL.md`——它作为 Claude Code skill 的封装方式

## 可借鉴的机制

- **复现门禁**：未复现的主观发现不入结论，可复现的机器发现直接计入
- **强制 rubric**：persona 必须给 10 秒/60 秒清晰度、能动性、张力、奖励、重玩意愿打分，并点名「最没底的三个时刻」——不许只说好话
- **失败运行存 trace，`lab.js replay <trace>` 原样重放**，`--expect fixed` 验证修复——对应 ROADMAP 的轨迹回放器
- **`baseline set` / `check` 回归门禁**：指标漂移超容差即退出码 1

## 注意

它的引擎桥走 localhost 换行 JSON + 固定步进（保证种子确定性），与 lab 的进程内适配器不同构；persona 打分是主观量表，与 lab 的结构化 `Finding` 不是一回事，抄门禁不抄量表。
