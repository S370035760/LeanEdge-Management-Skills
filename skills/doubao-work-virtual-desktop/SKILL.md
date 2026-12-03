---
name: doubao-work-virtual-desktop
description: Practical playbook, sandbox routing rules, and copy-ready prompts for ByteDance Doubao Work (豆包工作) Windows Virtual Desktop (GUI computer-use without mouse hijacking), 24h Cloud VM, full-desktop voice-narrated Skill recording, and Coze Vibe Workflow integration.
---

# Doubao Work Virtual Desktop（豆包工作双沙箱与全桌面录制实战包）

## 核心定位
专为需要让 AI **直接动手操作老旧无 API 软件、跨软件批量录入、下班合盖云端继续跑** 的职场人、运营与项目主管打造的双沙箱工作流技能包。
依托 **字节跳动「豆包工作（Doubao Work）」** 的 **Windows 独立虚拟桌面（人机并行不抢鼠标）**、**云电脑 24h 虚拟机**、**全桌面边操作边口述录制 Skill** 与 **手机远程遥控**，彻底告别“AI 一动鼠标人就得干瞪眼”和“没有 API 接口就瘫痪”的传统困局。

## 什么时候唤起本技能？
1. 需要跨无 API 的老旧 ERP、网页后台、本地表格批量搬运数据，同时希望主屏继续回微信、写方案互不干扰（路由 `Windows 独立虚拟桌面`）；
2. 每周要重复点几十次的固定网页下载、文件改名、写入飞书多维表格动作，想零代码录成个人可复用技能（路由 `全桌面录制 + 语音口述` 或搭配 `扣子 Vibe Workflow`）；
3. 下班通勤或离座后需要长时间跑竞品巡检、门店评论抓取等重任务（路由 `云电脑虚拟机 + 手机遥控`）。

## 四大避坑铁律（实测血泪总结）
- **铁律 1（防白烧 Token 额度）**：豆包工作按实际搜索、读文件与推理步数消耗 Token，**任务失败或中途中断同样扣额度**！跑全量批量任务前，必须先拿 2 个样本在副本目录试跑验证。
- **铁律 2（本地模式合盖必断）**：手机遥控本机或跑本地虚拟桌面时，物理电脑必须保持开机联网；下班离座或合盖长跑务必显式切去「云电脑」模式。
- **铁律 3（严禁开“全部允许”）**：风险授权必须设为 **「按需确认风险操作」**，凡涉及文件删除、付款转账、正式点击提交按钮前，强制暂停等待人工确认。
- **铁律 4（机密数据本地分流）**：凡含未脱敏员工薪资、核心财务底价或商业机密的文档，绝不进云端，切回本地断网运行的 `Qwen3.5-9B GGUF` 处理。

## 配套资源
- 通用复制即用指令模板：[`PROMPT_UNIVERSAL.md`](./PROMPT_UNIVERSAL.md)
- 2× Retina 超清架构与避坑图谱：`visuals/doubao-work-virtual-desktop/`
