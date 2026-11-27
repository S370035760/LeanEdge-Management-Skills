# LeanEdge-Management-Skills

> 把世界顶级管理学经典、领导力心理学与一线生产运营方法论，**蒸馏为可安装、可运行、陪伴型的开源 AI 技能（Agent Skills）与交互式高管沙盘**。

由公众号 **LeanEdge**（专注 AI 时代的组织治理、领导力与管理学实战）发起并持续开源维护。

---

## 为什么做这个开源库？

市面上绝大多数职场 AI 工具只教你“怎么写周报、怎么润色邮件”，却极少解决管理者真正夜不能寐的难题：
- 面对重大决策，AI 顺着你的话阿谀奉承（**AI Sycophancy 谄媚症**），没人敢给你泼冷水；
- 团队出现跨部门甩锅、核心骨干情绪低落、绩效谈话怕谈崩，缺少一个懂人性的**陪伴型教练**；
- 车间或业务现场反复出现异常，复盘会永远停留在“加强责任心”，找不到真正的系统根因。

**LeanEdge-Management-Skills** 的目标很简单：把**彼得·德鲁克、哈佛商业评论（HBR）、NLP 教练技术、丰田精益 A3 与 DBS 管理体系**蒸馏成开箱即用的标准化 AI Skill——极客可以直接装进 AI Agent，非技术管理者可以直接复制通用 Prompt 放进任意大模型立刻使用。

---

## 开源技能目录（持续更新）

| 技能 ID | 蒸馏源头 | 核心解决场景 | 适用形态 |
| :--- | :--- | :--- | :--- |
| [`drucker-executive-coach`](./skills/drucker-executive-coach/) | 彼得·德鲁克《卓有成效的管理者》+ 斯隆反面意见原则 | **破解 AI 谄媚症**：重大决策前强制触发反面质询、边界条件核查、事前验尸与有效决策五要素审计 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`nlp-leadership-companion`](./skills/nlp-leadership-companion/) | NLP 理解层次 + 检定语言模式 + GROW 教练模型 | **陪伴型高管教练**：1对1绩效面谈预演、处理刺头/老油条员工、缓解管理者情绪内耗 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`lean-a3-problem-solver`](./skills/lean-a3-problem-solver/) | 丰田精益生产（TPS）+ 5Why 根因分析 + 防呆设计 | **生产与业务问题诊断**：拒绝表面敷衍复盘，通过苏格拉底式 5Why 追问输出标准 A3 改善报告 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`boss-framing-translator`](./skills/boss-framing-translator/) | 商业经营算账 + 向上管理博弈论 + A/B 拍板框架 | **破除“好学生汇报”陷阱**：30 秒把被动苦劳流水账重构为带 ROI 账本、止损红线与追问底牌的老板视角方案 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`team-ai-charter-builder`](./skills/team-ai-charter-builder/) | 组织边界治理 + 劳动合规风控 + 团队共创激励 | **破解“偷用AI被开除判赔”困局**：30 秒定制一页《团队红绿灯协同宪章》，兼顾商业保密与团队提效 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`workslop-dehydrator`](./skills/workslop-dehydrator/) | 信息经济学信号理论 + 认知负荷心理学 + 3-2-1 极简压缩 | **根治“精致工作废品（Workslop）”垃圾税**：30 秒测出文档含水率，榨干为 200 字内硬核决策卡片 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`delegation-boundary-card`](./skills/delegation-boundary-card/) | 任务式指挥 + 委托代理 + 借鉴开源项目 Agent Autoloop 的请示机制 | **终结“事事请示”与“你看着办”**：一页纸写清自己办 / 办完告知 / 必须请示三层边界，附带选项的标准请示卡与熔断规则 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`doer-to-leader-coach`](./skills/doer-to-leader-coach/) | 咨询公司案例工作坊 + 角色扮演陪练 + 《From Doer to Leader》30天转型法 | **戒掉“算了放着我来”的保姆式管理**：10 分钟用自己手头的真实业务跟 AI 对练 3 关，把静态管理图变成明天就能用的带人能力 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`courageous-review-spar`](./skills/courageous-review-spar/) | 《彻底坦诚》框架 + FBI 战术共情 + 咨询式角色扮演排练 | **攻克年底低绩效面谈硬仗**：进会议室前花 10 分钟跟 AI 预演老员工反扑并打分改话术，生成一页纸底牌与 90 天翻盘契约 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`cross-dept-ally-builder`](./skills/cross-dept-ally-builder/) | 博弈论激励相容 + 《非职权影响力》职场货币交换 + 透明升级机制 | **破除跨部门推诿与部门墙**：开口前 10 分钟透视平行部门账本、模拟对练“走流程”推诿话术，生成共赢提案卡与升级预案 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`upward-tradeoff-navigator`](./skills/upward-tradeoff-navigator/) | 经济学机会成本 + 系统动力学资源瓶颈 + 《精要主义》取舍原则 | **中层体面向老板说“不”**：老板临时加急或朝令夕改时，10 分钟降温算账、对练高压老板，生成 A/B 优先级置换回复与留痕话术 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`first-90-days-landing`](./skills/first-90-days-landing/) | 组织权力动力学 + 差序格局 + 《最初90天》速赢着陆法 | **避免空降主管烧错“三把火”**：10 分钟摸清隐形山头、对练老副手泼冷水，生成前 90 天速赢着陆卡 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`high-impact-meeting-reset`](./skills/high-impact-meeting-reset/) | 帕金森定律 + 异步红绿灯协作 + 《深度工作》时间保护 | **把两小时流水账周会砍到 30 分钟**：会前 1 分钟榨干周报生成红绿灯卡，只攻红灯卡点与拍板闭环 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`retention-radar-coach`](./skills/retention-radar-coach/) | 自我决定理论（SDT）+ 离职预警雷达 + 季度留任访谈 | **提前 3 个月守住核心骨干**：扫描 6 大静默滑坡信号，模拟递辞职信探真因对练，生成季度《留任访谈五问卡》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`star-interview-xray`](./skills/star-interview-xray/) | 信息不对称柠檬市场 + 行为事件四层追问 + 15分钟微作业 | **面试防“面霸”识人利器**：30 秒扫描简历包装水分，生成 4 层连环 X 光追问与真实业务微测试题 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`comp-equity-designer`](./skills/comp-equity-designer/) | 博弈论机制设计 + 激励相容原理 + 华为分钱三权分立哲学 | **破解新老员工薪酬倒挂内耗**：诊断骨干替代成本与军心外溢，老骨干当面质问模拟对练，生成向上申报调薪《ROI商业算账单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`bad-news-framing-coach`](./skills/bad-news-framing-coach/) | 危机公关心理学 + 归因理论 + 结构思考力金字塔原理 | **项目延期与坏消息向上汇报**：克服瞒报甩锅陷阱，高压老板拍桌模拟对练，生成带止损底线与A/B方案的《1页纸破局决策单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`anti-penalty-scorecard`](./skills/anti-penalty-scorecard/) | 美团取消超时扣款「安准卡」机制 + 行为经济学正反馈原理 | **废除“以罚代管/乐捐”懒政**：体检误伤型罚单，一键改造为“30天新人免罚 + 扣分可回血 + 异常停表免责”正向积分制 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`team-backbone-shield`](./skills/team-backbone-shield/) | 胖东来人格尊严保护机制 + 《领导者最后吃》安全圈理论 | **戒掉“劝下属先忍忍”软骨病**：外部霸凌下属现场挡刀对练，一键生成《团队不可踩红线公约》与周会撑腰脚本 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`blameless-postmortem-coach`](./skills/blameless-postmortem-coach/) | 《黑匣子思维》开环纠偏 + 心理安全感 + 公正文化 (Just Culture) | **终结“复盘变批斗会”死循环**：开场词指责排雷、换人测试分流、防御甩锅对练，生成带硬核防呆动作的《一页纸无指责复盘纠偏单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`productive-conflict-coach`](./skills/productive-conflict-coach/) | 《团队协作的五大障碍》建设性冲突 + 群体思维反制 + “不同意但承诺” | **破除“一团和气、会后敷衍”的伪和谐**：会议开场词排雷、礼貌敷衍骨干对练、10秒真假共识分流，生成《真共识承诺与异议记录卡》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`toxic-star-boundary-coach`](./skills/toxic-star-boundary-coach/) | 哈佛“毒性员工”隐性成本账 + 《关键对话》破除傻瓜选择 + 双轨契约 | **治理业绩第一却破坏规则的“刺头”**：算清团队隐性流失账、模拟刺头拿离职要挟对练、生成《高绩效边界契约与单点备份清单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`workload-fairness-coach`](./skills/workload-fairness-coach/) | 杜克“责任重负”研究 + 《给予与索取》慷慨耗竭边界 + Kerr 激励对齐 | **破解“能者多劳”能力惩罚与逆向淘汰**：审计计划外救火负荷、演练骨干沉默抗议止损对话、生成《公平派工与负荷止损单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |

---

## 配套交互式高管实战 HTML PPT（浏览器直接打开）

- [`decks/2026-11-20_AI谄媚与德鲁克决策_高管实战PPT.html`](./decks/2026-11-20_AI谄媚与德鲁克决策_高管实战PPT.html) — 《为什么 AI 越顺从你，决策越危险？HBR × 德鲁克反面意见实战演示》
- [`decks/2026-11-20_空心金字塔危机_高管实战PPT.html`](./decks/2026-11-20_空心金字塔危机_高管实战PPT.html) — 《AI 降本背后的“空心金字塔”危机与反向学徒制》

---

## 快速使用方式

### 方式一：AI Agent / CLI 用户（Antigravity / Claude Code / Cursor 等）
直接将 `skills/<skill-name>/` 目录复制到你的全局或项目 `skills/` 目录中，即可在对话中直接唤起对应的管理学专家技能。

### 方式二：零代码职场管理者（任意大模型通用）
打开任意技能目录下的 `PROMPT_UNIVERSAL.md`，全文复制粘贴到 ChatGPT / Claude / DeepSeek / 豆包 / Kimi 等对话窗口，发送你的真实管理难题即可开启陪伴式推演。

---

## 关注作者
微信公众号：**LeanEdge**（每周拆解 AI 时代的组织治理、管理学实战与开源领导力技能）
欢迎提交 Issue 或 PR，一起共建面向 AI 时代的开源管理学兵器库！
