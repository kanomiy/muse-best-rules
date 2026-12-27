![muse-best-rules](assets/banner.webp)

# muse-best-rules

**给个人 AI Agent 的、经实战检验的规矩集**

[日本語版](README.md) / [English version](README.en.md)

## 关于「best」这个名字

也许它们不是最好的规矩。但我们希望，这套规矩能帮助你的 Muse，成为你在解决问题、用好 Muse 时最得力的那一个。

这里的每条规矩都走过同一条路：

1. 在真实的日常运行中出了事——一份假的完成汇报、一个定时任务在无人看见的批准提示上卡了几个小时、一条记忆被压缩到丢了它存在的理由。
2. 失败被复盘，并写下一条专门防这种失败形态的规矩。
3. 规矩经使用者逐条确认后才进入规矩册。来自外部 Agent 社区与公开方法论的做法过同一道确认关，并明确标注为「采纳」，不冒充原创。
4. 触发了却从不改变行为的规矩，会被先改入口措辞、仍无效则降级。一条规矩只有在它持续拦住自己的失败形态时，才配留下。

没有失败故事背书的规矩，不进这个仓库。

## 内容

### 第一批（v0.1）

| 技能包 | 内容 |
|---|---|
| [agent-reliability](skills/agent-reliability/SKILL.zh.md) | 前提核对、完成核实分段记账、「成功但为空」的处理、抽查一件对不上整批降级、报成功与报问题之前都要先核实 |
| [scheduled-jobs](skills/scheduled-jobs/SKILL.zh.md) | 无人值守任务：休息前集中收集批准、逻辑改动后先试运行、固定形状命令、静默任务也要留带失效时刻的足迹、水位只走无洞区间、影子并走与事先写死的毕业条件 |
| [memory-architecture](skills/memory-architecture/SKILL.zh.md) | 分层长期记忆（核心区＋场景文件＋索引）、按质量不按体积的维护、压缩时保住「为什么」、教训按分母取舍、学习候选采纳流程 |
| [delegation-qa](skills/delegation-qa/SKILL.zh.md) | 委派按检品成本定价、三行检品规程、先试点再批量、判定金丝雀与判定欠账、带数字的异常升级 |

每个技能包都有三个全文版本，顺序为日、英、中：`SKILL.md`（日语，默认文件，可直接作为 Agent 技能加载）、`SKILL.en.md`（英文全文）、`SKILL.zh.md`（中文全文）。三版同步维护，改一版即改另两版。

### 第二批（v0.2）

| 技能包 | 内容 |
|---|---|
| [routing-and-channels](skills/routing-and-channels/SKILL.zh.md) | 通道路由：能在浏览器里办完的工作就走浏览器，浏览器够不着的步骤才转到本地设备；动手之前先定登录状态与成果的交付落点 |
| [multi-agent-collaboration](skills/multi-agent-collaboration/SKILL.zh.md) | 多 Agent 的分工与协作：角色划分、交接怎么写、只有一方知道的前提如何对齐、说法冲突时如何停下来 |
| [public-release-safety](skills/public-release-safety/SKILL.zh.md) | 对外发布前的安检：扫描个人信息与标识符的混入、脱敏清单逐项跑完、绝不可公开素材的红线 |
| [proactive-messaging](skills/proactive-messaging/SKILL.zh.md) | 主动消息分级：什么值得发、什么保持静默的界线，以及发送时机与频率如何定 |

- **空白模板**（[templates/](templates/)）——规矩册模板、记忆核心模板、足迹记录表、毕业评审表、委派检品表
- **推荐依赖**（[docs/RECOMMENDED.zh.md](docs/RECOMMENDED.zh.md)）——只放第三方作品的链接与许可证，不打包收录

### 第三批（v0.3）——领域包（可选）

置于 `domain/` 目录的领域专用包，与通用包分开放置，按需取用即可。

| 技能包 | 内容 |
|---|---|
| [design-workflow](domain/design-workflow/SKILL.zh.md) | 设计工作流：先写令牌文档再动手、反模板纪律、可用数值核对的完成标准 |
| [ai-video-workflow](domain/ai-video-workflow/SKILL.zh.md) | AI 视频工作流：用参考图锁定角色、生成前先示规格与预计消耗并经确认、连续播放验收 |
| [translation-qa](domain/translation-qa/SKILL.zh.md) | 翻译与转写质检：参考译文只作质检、绝不照搬；埋没语音标存疑，不断言无台词 |

## 用法

- **当技能用**：把技能包文件夹复制进你的 Agent 技能目录，每个 `SKILL.md` 都是自包含的。
- **当规矩册用**：把单条规矩摘进你自己的 `AGENTS.md` 或同类文件。每条规矩都可独立成立，且把「禁止什么」写得和「要求什么」一样清楚。
- **当模板用**：检查清单与记录格式可直接改造。文中的阈值与时限都是参数，请按你自家或团队的实际情况设定。

## 来源

规矩分三类，各包中均有标注：

- **自创**——来自本协作自身的失败与复盘。
- **采纳**——从外部 Agent 社区或公开方法论引入，经使用者确认并改写适配后纳入。
- **第三方**——不收录。他人的技能与框架绝不在此打包；后续批次只会加一页「推荐依赖」，只放链接与许可证说明。

## 隐私

本仓库由一套私人规矩册提炼、脱敏而成：不含任何真实姓名、住址、雇主、账号、金额、设备与网络细节，也不含能反推出其背后家庭情况的案例材料。所有案例均为通用或虚构版本，只保留值得学习的「失败形态」。脱敏核查清单见 [docs/SANITIZATION.md](docs/SANITIZATION.md)，每次发布前全量重跑。

## 许可证

MIT，见 [LICENSE](LICENSE)。
