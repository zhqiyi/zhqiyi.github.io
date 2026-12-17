# 土豆姐（Lauren Tan @poteto）的 AGENTS.md / 规则瘦身方法论

> 来源：2026-12-15 整理自 poteto.fyi、flowlab.im、davidpetrie.com、tenten.co、segmentfault 等公开文章。
> 背景文章《AGENTS.md 越写越长，Agent 反而越笨？一线工程师删掉了它》即 David Petrie 用土豆姐的提示词删掉仓库 99.77% 文档的实测。

## 核心理念

- AGENTS.md/Rules/Skills 每次会话全文加载：越写越长 → 实时消耗上下文预算、摊薄模型注意力 → Agent 反而变笨。
- 停止假设文档有用：审计每一段面向 Agent 的非结构化文本，**能机械校验的全部转成 lint / 类型系统 / 测试**。
- 文字规则只保留"无法代码化的判断原则"。
- 金句："让正确的实现成为 Agent 最容易选择的实现"（反金字塔，而非每次出错加一条规则）。

## 四步瘦身提示词（X 上 12-03 发布、1.8 万赞的原版思路）

1. **盘点分类（Inventory）**：列出所有面向 Agent 的文档/规则/Skills 及字节数，逐条（细到每一句要求，不按整份文件）分三类：
   - 重述代码或类型的 → 直接删
   - 可机械化强制执行的 → 转成 linter/编译检查/类型化 API/测试，然后删掉散文
   - 不可简化的判断原则 → 候选保留（前提：够简洁）
2. **先立检查再删文字（Prune & enforce）**：可强制规则先迁进 CI/lint/测试；每项新检查必须先在真实违规案例上确认会失败，再删对应文字，绝不让"检查"与"重复散文"并存。
   - **硬红线**：在真实的强制代码写好并验证通过前，禁止凭推测删除运营/运行时/安全类规则。
   - 根目录 AGENTS.md 只留极简条目；任务专属判断原则移到按需加载的 skill 或路径限定规则。
3. **盲测消融实验（blinded ablation eval，预注册防挑数据）**：
   - 选 1–2 个代表性真实任务 + 客观评分规准 + 自动化探针测试
   - 跑之前先预注册淘汰门槛（例：较大文本组中位数不领先较小组 2 分以上就删）
   - 三条件各 3 次全新隔离重复（干净 commit，条件间只差受测文本）：A=完整指令 / B=仅领域相关 / C=极简根指令（0 skills 0 附加文档）
   - 审计 transcript 区分"实际打开读过"vs"只是挂在系统提示词里"；标记跨组泄漏（读 git 历史/相邻分支）
   - 盲评：剥掉分支名/SHA/备注，只用 diff + 构建产物，交独立裁判模型（另一家厂商）+ 探针测试打分；成对比较轮换顺序
4. **计分卡与删除（Report）**：列明从未被打开的文档、额外文本有害/有益之处、中位数与离散度、探针通过率、前后字节数；未达预注册门槛的一律删。**反复出现的失败模式转成测试或 lint，而不是新增散文。**

## 实测结果（David Petrie，游戏项目 Once Mortal Gods）

- 仓库累积 109 个 Markdown 共 2.51MB；其中 28 个专门面向 coding agent（784KB，含 8KB AGENTS.md、90KB 音频指南等）——多数是 agent 按 AGENTS.md 要求"自动维护文档"堆出来的。
- **25/28 份文档在全部 18 次运行中从未被打开过（0/18）**。
- 唯一被读的 90KB 音频指南：输入 token +31%（532k vs 407k）、延迟 +20 秒、得分零提升——agent 直接读代码反而更快拿到事实。
- 真正翻车的两个 bug（G 快捷键冲突、脆弱的音频测试耦合）在 9/9 次运行中 100% 复现，与有无文档无关——架构散文防不住。
- 结局：删掉 25 份失败文档（99.77%），AGENTS.md 缩到 6 条（只留 lint 推不出来的工作流边界），两个复现失败转成永久测试。
- 教训（Bitter Lesson）：散文文档不仅无用还贵——每轮都烧 token，且关键规则可能恰好在最重要的一次被漏掉；可执行检查本地跑、零 token、错了当场报可操作的错误。

## 配套理念（土豆姐 11 招中与本文相关的）

- **empirical 是提示词作弊码**（be empirical / prove empirically）：复现→记基线→修改→用实际运行/测试/数据对比验证，不许只凭推理宣布修好。
- **反金字塔投入优先级**（Agent 老犯同类错时）：① 代码架构/类型系统/API 设计 ② 静态分析/自动化测试/CI ③ 无法程序强制的 Rules/Skills ④ 人工 Code Review。
- **Token 花在实证与形式化验证**（复现、边界测试、属性测试、压测、状态机建模），而不是多 Agent 对抗式互审（易陷入抠细节与过度设计）。
- **先做原型再讨论方案**：Agent 已大幅降低原型成本，用实际运行结果代替开会。

## 附：原版英文提示词（可直接丢给 repo 里的 Agent）

```
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules,
architecture/spec markdown docs) and replace as much of it as possible with executable
code, types, lints, and tests. Then prove empirically what text actually earns its
context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each
   claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or
     test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)
2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead
   prose, and shrink root instructions to only what automated checks cannot catch.
3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and
     stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set
     unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in
     the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just
     sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes)
     using a separate judge model + automated probe tests.
4. Report the scorecard, which docs/skills were never opened, where extra text hurt or
   helped, and delete everything that fails the pre-registered prune rule. Turn any
   recurring failure modes into tests or lints, not new prose.
```

## 参考链接

- 原版提示词译解：https://poteto.fyi/prompts/audit-all-unstructured-agent-facing-text-four-step-prompt/
- 实测删 99.77% 文档：https://www.davidpetrie.com/blog/how-and-why-i-deleted-99-77-percent-of-our-repo-docs/
- 11 招合集（FlowLab 编译）：https://flowlab.im/articles/poteto-ai-coding-tips
- 四步瘦身中文详解：https://tenten.co/learning/lauren-tan-ai-agent-prompt-playbook/
