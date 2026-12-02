---
name: qwenwork-office-autopilot
description: Practical multi-model routing playbook, Live Delivery prompt templates, and deterministic verification locks for Alibaba QwenWork 2.0 (千问办公 2.0 — 10-model pool including Qwen4-Max, DeepSeek, Kimi, GLM) to directly output editable PPTX, pivot-ready Excel, DingTalk scheduled reports, and e-commerce cross-platform BI without copy-paste friction.
---

# QwenWork Office Autopilot（千问办公 2.0 多模型路由与成品直出工作流）

## 核心定位
专为希望告别「网页聊天框复制粘贴苦力」的职场人、运营主管、电商团队与项目经理打造的 **多模型调度与办公成品直出技能包**。
依托 **千问办公 2.0（QwenWork）** 整合的 **10 款顶流大模型池**（Qwen4-Max 100万上下文、DeepSeek、Kimi、GLM、MiniMax、Step 等）、**Live Delivery 持续交付引擎** 与 **组织级 Skill 定时沉淀**，实现“一句话下达 → 并行拆解 → 直接交出可编辑 PPTX / Excel / 钉钉播报”。

## 什么时候唤起本技能？
1. 需要把多份长 PDF 研报/合同直接做成 **可二次编辑的汇报 PPTX**（路由 `Qwen4-Max` / `Kimi`）；
2. 需要清洗跨平台杂表并生成带图表的 **Excel 透视算账表**，同时附带防幻觉代码对账锁（路由 `DeepSeek`）；
3. 需要把跑顺的每周数据汇总与巡检动作打包为 **组织级 Skill + 钉钉每周定时播报**；
4. 电商运营利用千问办公电商版（跨淘宝/京东/拼多多/抖音/1688）算账，或联动主理人扣子 **2D 平面图转 3D 效果图** 交付汇报方案。

## 四大铁律（避坑与安全红线）
- **铁律 1（保密分流）**：凡涉及未脱敏底价表、员工薪资或核心源码，绝不传云端，切回本地断网部署的 `Qwen3.5-9B GGUF`。
- **铁律 2（按任务切模型）**：长文档/PPT 持续交付选 `Qwen4-Max` 或 `Kimi`，复杂公式/Python 清洗选 `DeepSeek`，轻量化纪要选 Flash 档省积分。
- **铁律 3（算账必加脚本锁）**：任何汇总金额必须在提示词末尾强制写入“用 Python 脚本逐行核对分表总和 == 汇总表总和”。
- **铁律 4（警惕两处真实局限）**：① 超重型定制网页任务耗时偏长，勿在死线前卡点等待；② 团队云端知识库增量更新需定期人工核对同步状态。

## 配套资源
- 通用复制即用指令模板：[`PROMPT_UNIVERSAL.md`](./PROMPT_UNIVERSAL.md)
- 2× Retina 超清架构与选型图谱：`visuals/qwenwork-office-autopilot/`
