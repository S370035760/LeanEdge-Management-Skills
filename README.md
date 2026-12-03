# LeanEdge-Management-Skills

> 把世界顶级管理学经典、领导力心理学与一线生产运营方法论，**蒸馏为可安装、可运行、陪伴型的开源 AI 技能（Agent Skills）与交互式高管沙盘**。

由公众号 **LeanEdge**（专注 AI 时代的组织治理、领导力与管理学实战）与工业实测号 **leanstart** 联合维护。

---

## 🏭 工业 AI 自助工具 & 厂房车间布局 / 产能复核直通车

如果你是**工厂老板、供应链/仓储总监、生产经理或 IE 工程师**，除了下方的管理沟通沙盘，可直接选用主理人（**17 年供应链与生鲜物流运营经验 · 曾管全国 35 个配送中心**）在实战中沉淀的工业级工具与快交服务：

### 1️⃣ 扣子（Coze）官方自助 AI 技能（即订即用）
- 📐 **[2D平面图转3D效果图专业版（¥28/月）](https://www.coze.cn/skills?skill_share_pid=7640904637083664434)**：上传 CAD 截图或平面草图，不挪门窗确定性生成等轴测/鸟瞰 3D 汇报效果图。
- 🏗️ **[工厂智能布局设计助手 v4.6（¥88/月）](https://www.coze.cn/skills?skill_share_pid=7597450318019903551)**：内置几何防穿机与防交叉校验，一次直出「2D 平面 + 3D 彩色线稿 + 3D 写实」汇报三件套。
- ⚙️ **[工厂精益全能包｜SMED·5S·OEE（¥88/月）](https://www.coze.cn/skills?skill_share_pid=7706985970083627034)**：13 大精益模块全走 Python 确定性算账（换模甘特图、OEE 临界点、产线平衡），绝不瞎编收益。
- 🌐 **在线实测案例与样图门户**：[https://www.angetlean.com/layout/](https://www.angetlean.com/layout/) ｜ 微信搜公众号 **【leanstart】** 看每周车间实跑报告。

### 2️⃣ 不想自己折腾软件？一对一人工代出图 & 布局产能诊断（¥199 起）
- **¥199｜单张草图转 3D 汇报效果图 + 3 处动线避坑批注**（24h 内快交，内部汇报神器）
- **¥499｜新场地/改造车间「2D 分区单向流线图 + 3D 效果图」双件套**（冷链/果切/食品/仓储/装配厂适用）
- **¥999～¥1,999｜整仓/车间布局深度复核 + 峰值产能瓶颈与定岗人数核算报告**
- 📲 **直接对接主理人微信**：`lifewithlove88`（添加请备注 **「布局诊断」**，发场地长宽 + 用途 + 草图即可快速评估；概念与运营汇报方案，不替代设计院签章施工图）。

---

## 为什么做这个开源库？

市面上绝大多数职场 AI 工具只教你“怎么写周报、怎么润色邮件”，却极少解决管理者真正夜不能寐的难题：
- 面对重大决策，AI 顺着你的话阿谀奉承（**AI Sycophancy 谄媚症**），没人敢给你泼冷水；
- 团队出现跨部门甩锅、核心骨干情绪低落、绩效谈话怕谈崩，缺少一个懂人性的**陪伴型教练**；
- 车间或业务现场反复出现异常，复盘会永远停留在“加强责任心”，找不到真正的系统根因。

**LeanEdge-Management-Skills** 的目标很简单：把**彼得·德鲁克、哈佛商业评论（HBR）、NLP 教练技术、丰田精益 A3 与 DBS 管理体系**蒸馏成开箱即用的标准化 AI Skill——极客可以直接装进 AI Agent，非技术管理者可以直接复制通用 Prompt 放进任意大模型立刻使用。

---

## 仓库目录结构

```text
LeanEdge-Management-Skills/
├── skills/          # 23+ 开源 AI 管理与领导力技能（每个含 SKILL.md + 通用 PROMPT_UNIVERSAL.md）
├── decks/           # 21+ 份高管咨询实战交互式 HTML PPT（下载后浏览器直接打开演示）
├── visuals/         # 2× Retina 手机超清管理思维导图 / 因果循环图 / 10 秒决策流程图
├── LICENSE          # MIT 开源协议
└── README.md        # 技能与资料总索引（持续随公众号文章同步更新）
```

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
| [`strategic-subtraction-coach`](./skills/strategic-subtraction-coach/) | 山姆会员店 260 元门槛与 4000 窄 SKU 哲学 + 《选择的悖论》认知心理学 | **砍掉 80% 伪需求打造高信任爆品团队**：货架瘦身提炼 3 大单品与《不做清单》、演练“需求门票费”体面拦截杂活、生成进一必出一作战看板 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`unit-efficiency-architect`](./skills/unit-efficiency-architect/) | 蜜雪冰城 6.4 万店刹车保单店效益 + 30 秒防呆 SOP + 《人月神话》布鲁克斯法则 | **终结盲目堆人头扩编稀释人效**：30 秒废活工时体检、演练把“要编制”谈成“提单产分红”、生成《3天上手防呆SOP与人效账本》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`candid-leader-listener`](./skills/candid-leader-listener/) | 雷军直播自曝缺点 80 万交付 + 心理学“出丑效应” + 《谦逊领导力》 | **戒掉“死不认错”完美权威陷阱**：周会被当众泼冷水 2 轮接刺对练、把挑刺骨干收编为铁杆智囊、生成《48小时整改致谢公告》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`metric-gaming-auditor`](./skills/metric-gaming-auditor/) | Meta“Claudeonomics”刷榜事件 + 古德哈特定律 + 《指标陷阱》 | **终结“把油耗当里程”的刷分式假考核**：AI 扮演老油条模拟钻空子刷分路径，剔除过程伪指标，重构“产出÷成本+质量否决锁”双约束考核卡 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`change-alignment-translator`](./skills/change-alignment-translator/) | 腾讯“一半陆军变海军”传成裁员50%乌龙 + 组织传话畸变 + 《瞬变》 | **防住战略动员传成裁员恐慌**：AI 化身最焦虑一线员工排雷模糊比喻，补齐“三张兜底船票”与防走样 FAQ 声明 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`sop-theater-detox`](./skills/sop-theater-detox/) | 茶颜悦色“空店口播+监控扣分”热议 + 表演式合规陷阱 + 《清单革命》 | **砍掉演给领导和监控看的“表演税”**：测出 SOP 表演含税率，把 20 条死板木偶剧本砍成 3 条真价值交付清单 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`system-over-hero-builder`](./skills/system-over-hero-builder/) | 瑞幸 3.89 万店 ONE SYSTEM 系统底座 + 《系统之美》+ 防呆清单 | **戒掉“超级骨干硬撑”的人治脆弱**：演练破解老兵“怕教会徒弟饿死师傅”防备，把隐性手感萃取为 1 页防呆检查表 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`zombie-process-slayer`](./skills/zombie-process-slayer/) | 马斯克五步工作法（实名要求+10%错删线+最后自动化）+ 《埃隆·马斯克传》 | **清理无主“僵尸流程”与伪自动化**：实名溯源专杀部门名义下的废表废审批，演练接住“出事你负责”阻力并启动两周灰度断奶 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`trust-ledger-architect`](./skills/trust-ledger-architect/) | Costco 1.5美元热狗40年不涨价 + 93%续卡率 + 《无限的游戏》 | **根治“防贼式抠小钱”流失内伤**：算清显性省钱与隐性寒心账，设计团队专属“热狗锚点”与200元免审抽检制 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`zero-frills-efficiency`](./skills/zero-frills-efficiency/) | 奥乐齐 ALDI 带箱上架与精兵通岗制 + 《精益思想》 | **砍掉客户不买单的“拆纸箱式面子工程”**：剥离内部雕花PPT与折返浪费，落地1专多能通岗涨薪与单品打穿 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`workbuddy-agent-workflows`](./skills/workbuddy-agent-workflows/) | 腾讯 WorkBuddy 桌面智能体实测（Ask/Plan/Craft + @本地目录） | **批量洗 30 份烂表/扒百份合同与防幻觉验算**：沙盒文件夹安全准则 + 交叉求和校验锁 + 企微定时 Skill 模板 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`local-qwen9b-office-pack`](./skills/local-qwen9b-office-pack/) | 阿里千问 Qwen3.5-9B GGUF（Q4_K_M 5.4GB）本地断网部署 | **普通笔记本断网零成本审机密合同与底价表**：`--reasoning-budget 0` 提速5倍一键启动脚本 + 离线法务/财务指令集 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`comfy-doubao-visual-workflow`](./skills/comfy-doubao-visual-workflow/) | 字节豆包工作 × 2026新版 ComfyUI（内置 Qwen3.5 视觉节点） | **免写英文提示词烂图变大片与 2D转3D 视觉流**：参考图自动反推大师级摄影 Prompt + 豆包宣发脚本组合拳 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`gemba-truth-walk`](./skills/gemba-truth-walk/) | 格力直播“提前备好咖啡”热议 + 《丰田生产方式》现地现物（Gemba Walk） | **拆掉“样板间迎检”与防翻车假样本**：扫描零容错造假风险、演练拆穿下属“提前垫底”、生成《真现场免责巡检三步单》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`chaotic-flow-architect`](./skills/chaotic-flow-architect/) | 亚马逊仓库“乱序存储（Chaotic Storage）” + 高德拉特《目标》约束理论 | **砍掉“假整齐税”打造高流转系统**：X光扫描面子秩序内耗、对练怕乱套的强迫症主管、生成《唯一编码+热频前置+随手微盘一页纸方案》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`friction-cut-architect`](./skills/friction-cut-architect/) | 惠州工厂 WMS “37步砍成2次物理按键” + 唐·诺曼《设计心理学》 | **砍掉逼疯一线的“系统摩擦力”**：X光扫出电子镣铐废步骤、对练怕丢数据的IT/内控、生成《≤3步盲操与后台自动关联一页纸改造卡》 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`qwenwork-office-autopilot`](./skills/qwenwork-office-autopilot/) | 阿里千问办公 2.0（10款模型池 + Qwen4-Max 持续交付 + 组织级 Skill） | **对话直接交出可编辑 PPTX / 透视 Excel / 钉钉定时播报**：多模型按需路由 + Python 代码对账锁 + 电商/空间视觉联动 | Agent Skill (`SKILL.md`) / 通用 Prompt |
| [`doubao-work-virtual-desktop`](./skills/doubao-work-virtual-desktop/) | 字节豆包工作（Windows 独立虚拟桌面 + 云电脑 24h + 全桌面录制 Skill） | **主屏回微信副屏沙箱填老ERP不抢鼠标**：GUI 视觉跨软件操作 + 边点边说录制技能 + 手机摇操云电脑与防白烧 Token 锁 | Agent Skill (`SKILL.md`) / 通用 Prompt |

---

## 配套交互式高管实战 HTML PPT（共 21 份，浏览器直接打开）

- [`2026-11-27_高绩效刺头治理与边界立规_咨询实战PPT`](./decks/2026-11-27_%E9%AB%98%E7%BB%A9%E6%95%88%E5%88%BA%E5%A4%B4%E6%B2%BB%E7%90%86%E4%B8%8E%E8%BE%B9%E7%95%8C%E7%AB%8B%E8%A7%84_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-27_能力惩罚与公平派工机制_咨询实战PPT`](./decks/2026-11-27_%E8%83%BD%E5%8A%9B%E6%83%A9%E7%BD%9A%E4%B8%8E%E5%85%AC%E5%B9%B3%E6%B4%BE%E5%B7%A5%E6%9C%BA%E5%88%B6_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-27_破除团队伪和谐与假共识_咨询实战PPT`](./decks/2026-11-27_%E7%A0%B4%E9%99%A4%E5%9B%A2%E9%98%9F%E4%BC%AA%E5%92%8C%E8%B0%90%E4%B8%8E%E5%81%87%E5%85%B1%E8%AF%86_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-27_无指责复盘与公正文化_咨询实战PPT`](./decks/2026-11-27_%E6%97%A0%E6%8C%87%E8%B4%A3%E5%A4%8D%E7%9B%98%E4%B8%8E%E5%85%AC%E6%AD%A3%E6%96%87%E5%8C%96_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-26_项目延期与坏消息向上汇报_咨询实战PPT`](./decks/2026-11-26_%E9%A1%B9%E7%9B%AE%E5%BB%B6%E6%9C%9F%E4%B8%8E%E5%9D%8F%E6%B6%88%E6%81%AF%E5%90%91%E4%B8%8A%E6%B1%87%E6%8A%A5_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-26_薪酬倒挂与激励相容机制_咨询实战PPT`](./decks/2026-11-26_%E8%96%AA%E9%85%AC%E5%80%92%E6%8C%82%E4%B8%8E%E6%BF%80%E5%8A%B1%E7%9B%B8%E5%AE%B9%E6%9C%BA%E5%88%B6_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-25_核心骨干留才与离职预警_咨询实战PPT`](./decks/2026-11-25_%E6%A0%B8%E5%BF%83%E9%AA%A8%E5%B9%B2%E7%95%99%E6%89%8D%E4%B8%8E%E7%A6%BB%E8%81%8C%E9%A2%84%E8%AD%A6_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-25_招聘识人与防面霸X光追问_咨询实战PPT`](./decks/2026-11-25_%E6%8B%9B%E8%81%98%E8%AF%86%E4%BA%BA%E4%B8%8E%E9%98%B2%E9%9D%A2%E9%9C%B8X%E5%85%89%E8%BF%BD%E9%97%AE_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-24_空降主管前90天着陆_咨询实战PPT`](./decks/2026-11-24_%E7%A9%BA%E9%99%8D%E4%B8%BB%E7%AE%A1%E5%89%8D90%E5%A4%A9%E7%9D%80%E9%99%86_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-24_向上说不与优先级置换_咨询实战PPT`](./decks/2026-11-24_%E5%90%91%E4%B8%8A%E8%AF%B4%E4%B8%8D%E4%B8%8E%E4%BC%98%E5%85%88%E7%BA%A7%E7%BD%AE%E6%8D%A2_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-24_30分钟高效周会改造_咨询实战PPT`](./decks/2026-11-24_30%E5%88%86%E9%92%9F%E9%AB%98%E6%95%88%E5%91%A8%E4%BC%9A%E6%94%B9%E9%80%A0_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-23_跨部门破墙与非职权影响力_咨询实战PPT`](./decks/2026-11-23_%E8%B7%A8%E9%83%A8%E9%97%A8%E7%A0%B4%E5%A2%99%E4%B8%8E%E9%9D%9E%E8%81%8C%E6%9D%83%E5%BD%B1%E5%93%8D%E5%8A%9B_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-23_年底绩效面谈与彻底坦诚_咨询实战PPT`](./decks/2026-11-23_%E5%B9%B4%E5%BA%95%E7%BB%A9%E6%95%88%E9%9D%A2%E8%B0%88%E4%B8%8E%E5%BD%BB%E5%BA%95%E5%9D%A6%E8%AF%9A_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-23_从骨干到管理者_FromDoerToLeader_咨询实战PPT`](./decks/2026-11-23_%E4%BB%8E%E9%AA%A8%E5%B9%B2%E5%88%B0%E7%AE%A1%E7%90%86%E8%80%85_FromDoerToLeader_%E5%92%A8%E8%AF%A2%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-22_AgentAutoloop与授权边界_高管实战PPT`](./decks/2026-11-22_AgentAutoloop%E4%B8%8E%E6%8E%88%E6%9D%83%E8%BE%B9%E7%95%8C_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-21_精致工作废品与职场垃圾税_高管实战PPT`](./decks/2026-11-21_%E7%B2%BE%E8%87%B4%E5%B7%A5%E4%BD%9C%E5%BA%9F%E5%93%81%E4%B8%8E%E8%81%8C%E5%9C%BA%E5%9E%83%E5%9C%BE%E7%A8%8E_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-21_破除好学生陷阱与财富阶层跃迁_高管实战PPT`](./decks/2026-11-21_%E7%A0%B4%E9%99%A4%E5%A5%BD%E5%AD%A6%E7%94%9F%E9%99%B7%E9%98%B1%E4%B8%8E%E8%B4%A2%E5%AF%8C%E9%98%B6%E5%B1%82%E8%B7%83%E8%BF%81_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-21_员工用外挂被开除判赔与团队红绿灯宪章_高管实战PPT`](./decks/2026-11-21_%E5%91%98%E5%B7%A5%E7%94%A8%E5%A4%96%E6%8C%82%E8%A2%AB%E5%BC%80%E9%99%A4%E5%88%A4%E8%B5%94%E4%B8%8E%E5%9B%A2%E9%98%9F%E7%BA%A2%E7%BB%BF%E7%81%AF%E5%AE%AA%E7%AB%A0_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-21_代理式安全感与NLP高情商沟通_高管实战PPT`](./decks/2026-11-21_%E4%BB%A3%E7%90%86%E5%BC%8F%E5%AE%89%E5%85%A8%E6%84%9F%E4%B8%8ENLP%E9%AB%98%E6%83%85%E5%95%86%E6%B2%9F%E9%80%9A_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-20_空心金字塔危机_高管实战PPT`](./decks/2026-11-20_%E7%A9%BA%E5%BF%83%E9%87%91%E5%AD%97%E5%A1%94%E5%8D%B1%E6%9C%BA_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)
- [`2026-11-20_AI谄媚与德鲁克决策_高管实战PPT`](./decks/2026-11-20_AI%E8%B0%84%E5%AA%9A%E4%B8%8E%E5%BE%B7%E9%B2%81%E5%85%8B%E5%86%B3%E7%AD%96_%E9%AB%98%E7%AE%A1%E5%AE%9E%E6%88%98PPT.html)

---

## 2× Retina 咨询级管理逻辑图谱（`visuals/`）

### `anti-penalty-scorecard`
- [01_出错归因思维导图](./visuals/anti-penalty-scorecard/01_%E5%87%BA%E9%94%99%E5%BD%92%E5%9B%A0%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_罚款死循环vs积分正循环逻辑图](./visuals/anti-penalty-scorecard/02_%E7%BD%9A%E6%AC%BE%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E7%A7%AF%E5%88%86%E6%AD%A3%E5%BE%AA%E7%8E%AF%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_员工出错10秒决策流程图](./visuals/anti-penalty-scorecard/03_%E5%91%98%E5%B7%A5%E5%87%BA%E9%94%9910%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI安准卡教练实测演示](./visuals/anti-penalty-scorecard/04_AI%E5%AE%89%E5%87%86%E5%8D%A1%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `team-backbone-shield`
- [01_下属挨骂3种主管结局思维导图](./visuals/team-backbone-shield/01_%E4%B8%8B%E5%B1%9E%E6%8C%A8%E9%AA%823%E7%A7%8D%E4%B8%BB%E7%AE%A1%E7%BB%93%E5%B1%80%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_讨好塌方vs安全圈铁军飞轮逻辑图](./visuals/team-backbone-shield/02_%E8%AE%A8%E5%A5%BD%E5%A1%8C%E6%96%B9vs%E5%AE%89%E5%85%A8%E5%9C%88%E9%93%81%E5%86%9B%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_下属被骂10秒护短决策流程图](./visuals/team-backbone-shield/03_%E4%B8%8B%E5%B1%9E%E8%A2%AB%E9%AA%8210%E7%A7%92%E6%8A%A4%E7%9F%AD%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI硬气挡刀实测演示](./visuals/team-backbone-shield/04_AI%E7%A1%AC%E6%B0%94%E6%8C%A1%E5%88%80%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)
### `strategic-subtraction-coach`
- [01_大卖场式团队死穴思维导图](./visuals/strategic-subtraction-coach/01_%E5%A4%A7%E5%8D%96%E5%9C%BA%E5%BC%8F%E5%9B%A2%E9%98%9F%E6%AD%BB%E7%A9%B4%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_大杂烩过载vs窄SKU爆品逻辑图](./visuals/strategic-subtraction-coach/02_%E5%A4%A7%E6%9D%82%E7%83%A9%E8%BF%87%E8%BD%BDvs%E7%AA%84SKU%E7%88%86%E5%93%81%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_新需求10秒山姆门槛决策流程图](./visuals/strategic-subtraction-coach/03_%E6%96%B0%E9%9C%80%E6%B1%8210%E7%A7%92%E5%B1%B1%E5%A7%86%E9%97%A8%E6%A7%9B%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI战略减法教练实测演示](./visuals/strategic-subtraction-coach/04_AI%E6%88%98%E7%95%A5%E5%87%8F%E6%B3%95%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `metric-gaming-auditor`
- [01_指标异化三大陷阱思维导图](./visuals/metric-gaming-auditor/01_%E6%8C%87%E6%A0%87%E5%BC%82%E5%8C%96%E4%B8%89%E5%A4%A7%E9%99%B7%E9%98%B1%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_过程刷榜死循环vs价值锚定飞轮逻辑图](./visuals/metric-gaming-auditor/02_%E8%BF%87%E7%A8%8B%E5%88%B7%E6%A6%9C%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E4%BB%B7%E5%80%BC%E9%94%9A%E5%AE%9A%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_考核指标10秒防刷分决策流程图](./visuals/metric-gaming-auditor/03_%E8%80%83%E6%A0%B8%E6%8C%87%E6%A0%8710%E7%A7%92%E9%98%B2%E5%88%B7%E5%88%86%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI指标排雷教练实测演示](./visuals/metric-gaming-auditor/04_AI%E6%8C%87%E6%A0%87%E6%8E%92%E9%9B%B7%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `change-alignment-translator`
- [01_战略传话畸变思维导图](./visuals/change-alignment-translator/01_%E6%88%98%E7%95%A5%E4%BC%A0%E8%AF%9D%E7%95%B8%E5%8F%98%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_恐慌口号死循环vs船票换道飞轮逻辑图](./visuals/change-alignment-translator/02_%E6%81%90%E6%85%8C%E5%8F%A3%E5%8F%B7%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E8%88%B9%E7%A5%A8%E6%8D%A2%E9%81%93%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_战略讲话10秒防走样决策流程图](./visuals/change-alignment-translator/03_%E6%88%98%E7%95%A5%E8%AE%B2%E8%AF%9D10%E7%A7%92%E9%98%B2%E8%B5%B0%E6%A0%B7%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI战略译码教练实测演示](./visuals/change-alignment-translator/04_AI%E6%88%98%E7%95%A5%E8%AF%91%E7%A0%81%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `sop-theater-detox`
- [01_门店车间表演式合规思维导图](./visuals/sop-theater-detox/01_%E9%97%A8%E5%BA%97%E8%BD%A6%E9%97%B4%E8%A1%A8%E6%BC%94%E5%BC%8F%E5%90%88%E8%A7%84%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_监控扣分演戏死循环vs价值交付飞轮](./visuals/sop-theater-detox/02_%E7%9B%91%E6%8E%A7%E6%89%A3%E5%88%86%E6%BC%94%E6%88%8F%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E4%BB%B7%E5%80%BC%E4%BA%A4%E4%BB%98%E9%A3%9E%E8%BD%AE.png)
- [03_SOP巡检防表演10秒决策流程图](./visuals/sop-theater-detox/03_SOP%E5%B7%A1%E6%A3%80%E9%98%B2%E8%A1%A8%E6%BC%9410%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI一线SOP排毒教练实测演示](./visuals/sop-theater-detox/04_AI%E4%B8%80%E7%BA%BFSOP%E6%8E%92%E6%AF%92%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `unit-efficiency-architect`
- [01_盲目扩编三大暗伤思维导图](./visuals/unit-efficiency-architect/01_%E7%9B%B2%E7%9B%AE%E6%89%A9%E7%BC%96%E4%B8%89%E5%A4%A7%E6%9A%97%E4%BC%A4%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_堆人头稀释vs单兵人效逻辑图](./visuals/unit-efficiency-architect/02_%E5%A0%86%E4%BA%BA%E5%A4%B4%E7%A8%80%E9%87%8Avs%E5%8D%95%E5%85%B5%E4%BA%BA%E6%95%88%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_团队忙到冒烟10秒扩编决策流程图](./visuals/unit-efficiency-architect/03_%E5%9B%A2%E9%98%9F%E5%BF%99%E5%88%B0%E5%86%92%E7%83%9F10%E7%A7%92%E6%89%A9%E7%BC%96%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI单兵人效教练实测演示](./visuals/unit-efficiency-architect/04_AI%E5%8D%95%E5%85%B5%E4%BA%BA%E6%95%88%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `candid-leader-listener`
- [01_完美权威三大死穴思维导图](./visuals/candid-leader-listener/01_%E5%AE%8C%E7%BE%8E%E6%9D%83%E5%A8%81%E4%B8%89%E5%A4%A7%E6%AD%BB%E7%A9%B4%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_捂嘴辩解vs听劝改错逻辑图](./visuals/candid-leader-listener/02_%E6%8D%82%E5%98%B4%E8%BE%A9%E8%A7%A3vs%E5%90%AC%E5%8A%9D%E6%94%B9%E9%94%99%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_下属当众挑刺10秒接招流程图](./visuals/candid-leader-listener/03_%E4%B8%8B%E5%B1%9E%E5%BD%93%E4%BC%97%E6%8C%91%E5%88%BA10%E7%A7%92%E6%8E%A5%E6%8B%9B%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI听劝型领导力实测演示](./visuals/candid-leader-listener/04_AI%E5%90%AC%E5%8A%9D%E5%9E%8B%E9%A2%86%E5%AF%BC%E5%8A%9B%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### system-over-hero-builder
- [01_人治风险思维导图](./visuals/system-over-hero-builder/01_%E4%BA%BA%E6%B2%BB%E9%A3%8E%E9%99%A9%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_超人人治死循环vs系统托底飞轮逻辑图](./visuals/system-over-hero-builder/02_%E8%B6%85%E4%BA%BA%E4%BA%BA%E6%B2%BB%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E7%B3%BB%E7%BB%9F%E6%89%98%E5%BA%95%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_老兵手感变系统10秒决策流程图](./visuals/system-over-hero-builder/03_%E8%80%81%E5%85%B5%E6%89%8B%E6%84%9F%E5%8F%98%E7%B3%BB%E7%BB%9F10%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI系统托底教练实测演示](./visuals/system-over-hero-builder/04_AI%E7%B3%BB%E7%BB%9F%E6%89%98%E5%BA%95%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### zombie-process-slayer
- [01_僵尸流程诊断思维导图](./visuals/zombie-process-slayer/01_%E5%83%B5%E5%B0%B8%E6%B5%81%E7%A8%8B%E8%AF%8A%E6%96%AD%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_叠床架屋死循环vs先删后优飞轮逻辑图](./visuals/zombie-process-slayer/02_%E5%8F%A0%E5%BA%8A%E6%9E%B6%E5%B1%8B%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E5%85%88%E5%88%A0%E5%90%8E%E4%BC%98%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_旧规矩实名剪枝10秒决策流程图](./visuals/zombie-process-slayer/03_%E6%97%A7%E8%A7%84%E7%9F%A9%E5%AE%9E%E5%90%8D%E5%89%AA%E6%9E%9D10%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI僵尸流程清理教练实测演示](./visuals/zombie-process-slayer/04_AI%E5%83%B5%E5%B0%B8%E6%B5%81%E7%A8%8B%E6%B8%85%E7%90%86%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `gemba-truth-walk`
- [01_样板间迎检症思维导图](./visuals/gemba-truth-walk/01_%E6%A0%B7%E6%9D%BF%E9%97%B4%E8%BF%8E%E6%A3%80%E7%97%87%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_零容错死循环vs真现场飞轮逻辑图](./visuals/gemba-truth-walk/02_%E9%9B%B6%E5%AE%B9%E9%94%99%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E7%9C%9F%E7%8E%B0%E5%9C%BA%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_真现场巡检10秒决策流程图](./visuals/gemba-truth-walk/03_%E7%9C%9F%E7%8E%B0%E5%9C%BA%E5%B7%A1%E6%A3%8010%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
- [04_AI真现场巡检教练实测演示](./visuals/gemba-truth-walk/04_AI%E7%9C%9F%E7%8E%B0%E5%9C%BA%E5%B7%A1%E6%A3%80%E6%95%99%E7%BB%83%E5%AE%9E%E6%B5%8B%E6%BC%94%E7%A4%BA.png)

### `chaotic-flow-architect`
- [00_高CTR封面_越乱反而越快](./visuals/chaotic-flow-architect/00_%E9%AB%98CTR%E5%B0%81%E9%9D%A2_%E8%B6%8A%E4%B9%B1%E5%8F%8D%E8%80%8C%E8%B6%8A%E5%BF%AB.png)
- [01_假整齐税三大代价思维导图](./visuals/chaotic-flow-architect/01_%E5%81%87%E6%95%B4%E9%BD%90%E7%A8%8E%E4%B8%89%E5%A4%A7%E4%BB%A3%E4%BB%B7%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_面子整齐死循环vs乱序流转飞轮](./visuals/chaotic-flow-architect/02_%E9%9D%A2%E5%AD%90%E6%95%B4%E9%BD%90%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E4%B9%B1%E5%BA%8F%E6%B5%81%E8%BD%AC%E9%A3%9E%E8%BD%AE.png)
- [03_去伪秩序10秒决策流程图](./visuals/chaotic-flow-architect/03_%E5%8E%BB%E4%BC%AA%E7%A7%A9%E5%BA%8F10%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)

### `friction-cut-architect`
- [00_高CTR封面_系统别变镣铐](./visuals/friction-cut-architect/00_%E9%AB%98CTR%E5%B0%81%E9%9D%A2_%E7%B3%BB%E7%BB%9F%E5%88%AB%E5%8F%98%E9%95%A3%E9%93%90.png)
- [01_高摩擦系统三大代价思维导图](./visuals/friction-cut-architect/01_%E9%AB%98%E6%91%A9%E6%93%A6%E7%B3%BB%E7%BB%9F%E4%B8%89%E5%A4%A7%E4%BB%A3%E4%BB%B7%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_控制死循环vs减阻飞轮逻辑图](./visuals/friction-cut-architect/02_%E6%8E%A7%E5%88%B6%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E5%87%8F%E9%98%BB%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_流程减阻10秒决策流程图](./visuals/friction-cut-architect/03_%E6%B5%81%E7%A8%8B%E5%87%8F%E9%98%BB10%E7%A7%92%E5%86%B3%E7%AD%96%E6%B5%81%E7%A8%8B%E5%9B%BE.png)

### `trust-ledger-architect`
- [01_小账精明症三大内伤思维导图](./visuals/trust-ledger-architect/01_%E5%B0%8F%E8%B4%A6%E7%B2%BE%E6%98%8E%E7%97%87%E4%B8%89%E5%A4%A7%E5%86%85%E4%BC%A4%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_防贼死循环vs信任复利飞轮逻辑图](./visuals/trust-ledger-architect/02_%E9%98%B2%E8%B4%BC%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E4%BF%A1%E4%BB%BB%E5%A4%8D%E5%88%A9%E9%A3%9E%E8%BD%AE%E9%80%BB%E8%BE%91%E5%9B%BE.png)
- [03_小钱该卡还是放10秒分流树](./visuals/trust-ledger-architect/03_%E5%B0%8F%E9%92%B1%E8%AF%A5%E5%8D%A1%E8%BF%98%E6%98%AF%E6%94%BE10%E7%A7%92%E5%88%86%E6%B5%81%E6%A0%91.png)

### `zero-frills-efficiency`
- [01_面子工程三大死穴思维导图](./visuals/zero-frills-efficiency/01_%E9%9D%A2%E5%AD%90%E5%B7%A5%E7%A8%8B%E4%B8%89%E5%A4%A7%E6%AD%BB%E7%A9%B4%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
- [02_伪降本死循环vs砍废活精益飞轮](./visuals/zero-frills-efficiency/02_%E4%BC%AA%E9%99%8D%E6%9C%AC%E6%AD%BB%E5%BE%AA%E7%8E%AFvs%E7%A0%8D%E5%BA%9F%E6%B4%BB%E7%B2%BE%E7%9B%8A%E9%A3%9E%E8%BD%AE.png)
- [03_干货还是折腾10秒精益检验树](./visuals/zero-frills-efficiency/03_%E5%B9%B2%E8%B4%A7%E8%BF%98%E6%98%AF%E6%8A%98%E8%85%BE10%E7%A7%92%E7%B2%BE%E7%9B%8A%E6%A3%80%E9%AA%8C%E6%A0%91.png)

### `qwenwork-office-autopilot`
- [00_高CTR封面_对话直接交成品](./visuals/qwenwork-office-autopilot/00_%E9%AB%98CTR%E5%B0%81%E9%9D%A2_%E5%AF%B9%E8%AF%9D%E7%9B%B4%E6%8E%A5%E4%BA%A4%E6%88%90%E5%93%81.png)
- [01_网页聊天框vs千问办公2_0架构降维图](./visuals/qwenwork-office-autopilot/01_%E7%BD%91%E9%A1%B5%E8%81%8A%E5%A4%A9%E6%A1%86vs%E5%8D%83%E9%97%AE%E5%8A%9E%E5%85%AC2_0%E6%9E%B6%E6%9E%84%E9%99%8D%E7%BB%B4%E5%9B%BE.png)
- [02_千问办公三大脏活实操流水线](./visuals/qwenwork-office-autopilot/02_%E5%8D%83%E9%97%AE%E5%8A%9E%E5%85%AC%E4%B8%89%E5%A4%A7%E8%84%8F%E6%B4%BB%E5%AE%9E%E6%93%8D%E6%B5%81%E6%B0%B4%E7%BA%BF.png)
- [03_10款模型切换与防翻车选型决策树](./visuals/qwenwork-office-autopilot/03_10%E6%AC%BE%E6%A8%A1%E5%9E%8B%E5%88%87%E6%8D%A2%E4%B8%8E%E9%98%B2%E7%BF%BB%E8%BD%A6%E9%80%89%E5%9E%8B%E5%86%B3%E7%AD%96%E6%A0%91.png)

### `doubao-work-virtual-desktop`
- [00_高CTR封面_桌面分身干活](./visuals/doubao-work-virtual-desktop/00_%E9%AB%98CTR%E5%B0%81%E9%9D%A2_%E6%A1%8C%E9%9D%A2%E5%88%86%E8%BA%AB%E5%B9%B2%E6%B4%BB.png)
- [01_单桌面抢鼠vs豆包工作双沙箱架构图](./visuals/doubao-work-virtual-desktop/01_%E5%8D%95%E6%A1%8C%E9%9D%A2%E6%8A%A2%E9%BC%A0vs%E8%B1%86%E5%8C%85%E5%B7%A5%E4%BD%9C%E5%8F%8C%E6%B2%99%E7%AE%B1%E6%9E%B6%E6%9E%84%E5%9B%BE.png)
- [02_豆包工作三大脏活实操流水线](./visuals/doubao-work-virtual-desktop/02_%E8%B1%86%E5%8C%85%E5%B7%A5%E4%BD%9C%E4%B8%89%E5%A4%A7%E8%84%8F%E6%B4%BB%E5%AE%9E%E6%93%8D%E6%B5%81%E6%B0%B4%E7%BA%BF.png)
- [03_双沙箱10秒选型与避坑红线卡](./visuals/doubao-work-virtual-desktop/03_%E5%8F%8C%E6%B2%99%E7%AE%B110%E7%A7%92%E9%80%89%E5%9E%8B%E4%B8%8E%E9%81%BF%E5%9D%91%E7%BA%A2%E7%BA%BF%E5%8D%A1.png)

---

## 快速使用方式

### 方式一：AI Agent / CLI 用户（Antigravity / Claude Code / Cursor 等）
直接将 `skills/<skill-name>/` 目录复制到你的全局或项目 `skills/` 目录中，即可在对话中直接唤起对应的管理学专家技能。

### 方式二：零代码职场管理者（任意大模型通用）
打开任意技能目录下的 `PROMPT_UNIVERSAL.md`，全文复制粘贴到 ChatGPT / Claude / DeepSeek / 豆包 / Kimi 等对话窗口，发送你的真实管理难题即可开启陪伴式推演。

---

## 关注作者
微信公众号：**LeanEdge**（简单、有趣、有价值 —— 创造价值、享受价值、传播分享价值；物质低配，认知高配）  
后台回复 **【资料】** 即可获取全套飞书管理资料总库与无水印超清图包。欢迎 Star、提交 Issue 或 PR，一起共建面向 AI 时代的开源管理学兵器库！