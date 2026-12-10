# 无人值守 · unattended

> 让 AI 脱离人工管理自动运行：人不在电脑前，活照样往前推；真需要人的事，攒成一批一次清完。
> Let your AI run without babysitting: work keeps moving while you're away from the computer, and the few things that truly need a human are batched and cleared in one go.

## 这是什么

跟 AI 长期协作时，最耗人的不是活本身，而是**守在电脑前当救火员**：窗口要先点到最前面才能操作、系统弹个授权框整条线停摆、登录掉线要人输验证码、通道死了没人知道。人在场时这些只是麻烦，人不在场时工作直接停摆。

「无人值守」是一套把这类卡点系统性消灭的方法，做成 Agent Skill 给 AI 助手加载。它的核心判断只有一句：**绝大多数「需要人守在电脑前」的卡点，不是任务本身需要人，而是通道选错了**——用点界面去干命令能干的事。换对通道、把授权一次化、把真人事项攒批，剩下真正需要人的只有指纹、物理世界和大额付款的最终拍板，而这三样恰好都应该由人来做。

还有一条认知纪律贯穿全套方法：AI 说「做不了」会直接污染使用者对 AI 能力边界的认知——明明能做却说不能，人之后就不再用 AI 做这类事，这是生产效率的退步。所以本 skill 要求：**宣布做不了之前必须穷尽路线**（换通道、换设备、后台预加工、攒批），并明确区分真边界与只是没找到路。没有人会帮你——使用者不会帮，未来的使用者也不会帮；能想到的路都要自己去走，直接想办法拿到结果。

完整规则见 [SKILL.md（v1.1 起含经验泛化章节，配套《经验泛化表.md》：41 条经验按原理/场景族/路径变体/失效边界泛化，覆盖 336 个场景）](SKILL.md)。

## 核心原则

| 原则 | 一句话 | 消灭什么卡点 |
|---|---|---|
| 能用命令就不用点击 | 任何任务先问「有没有命令／API 等价物」，有就永远不碰窗口；GUI 是最后手段 | 窗口前台、焦点抢夺、粘贴落错窗口 |
| 授权一次化 | 每个账号只做一次人工确认，换一份权限收窄的长期凭据，登记进授权台账 | 反复登录、反复二次确认 |
| 卡点攒批化 | 消不掉的真人事项统一排队，到场一次清完；队列里的事不阻塞队列外的事 | 人不在场整线停摆、随机打断 |
| 先让故障可见 | 每条通道有心跳、有报警、能补跑；状态变红才打扰人 | 静默失败、事后才发现断档 |
| 身份只放一个地方 | 登录态和钥匙只存在一台指定机器上，其他通道默认无身份 | 身份散落、误借登录态、单点失控 |
| 穷尽路线才许说做不了 | 先试换通道、换设备、预加工、攒批；真边界只有指纹、物理、大额拍板三类 | 「必须你本人」的误判、能力认知污染 |

红线（不算自解、算事故）：不伪造生物特征、不存明文密码、不使用第三方打码平台、付款不超预授权上限、令牌权限最小化且可吊销。

## 安装

**第一步先装命令通道**：脚本值班员（[inbox-exec](https://github.com/Mtxxx-droid/inbox-exec)，独立仓库）是无人值守的心脏／手，没有它机制转不起来——先按其仓库说明装好并验通，再装本 skill。

本仓库是一个标准的 Agent Skill（仓库根目录即 skill 目录，含 `SKILL.md`）。任选一种方式安装到你的 AI 助手：

```bash
# GitHub CLI
gh skill install Mtxxx-droid/unattended

# 或 skills CLI
npx skills add Mtxxx-droid/unattended
```

也可以直接把本仓库克隆到你助手读取 skill 的目录，效果一样。

装好后，把两个模板各复制一份到你自己的工作区开始记账：授权台账记「一次授权、长期自动」的凭据元信息，卡点攒批队列记「等真人」的事项。填好的台账与队列按私有文件保管，不要提交到公开仓库。

## 文件清单

```
.
├── SKILL.md                        # skill 本体：无人值守总规范全文
├── README.md                       # 本文件
├── templates/
│   ├── 授权台账模板.md              # 一次授权登记表：事项/范围/落点/撤销路径/复检
│   └── 卡点攒批队列模板.md          # 真人事项队列：类型/已试路线/攒批触发/处理记录
└── LICENSE                         # MIT
```

## 配套零件

**整合关系**：无人值守 = 总规范与方法（本仓），脚本值班员（inbox-exec）= 命令通道层零件，是无人值守的心脏／手——「能用命令就不用点击」、心跳看门狗、故障自愈这些规范，最终都要靠它在本机真正执行；没有它，这套机制转不起来，其余规范都建立在这条命令通道之上。整合方式是引用而非合并：脚本值班员保留独立仓库、独立安装与升级，本仓不复制其代码。**安装顺序第一步先装脚本值班员**，通道通了，再装本 skill 与其余零件。下面两个零件均已发布：

- **[inbox-exec（脚本值班员）](https://github.com/Mtxxx-droid/inbox-exec)**——无人值守的心脏／手、命令通道层。文件夹信箱执行器：把脚本文件投进收件箱，常驻工具执行后把结果写回发件箱，全程不碰窗口。实现「能用命令就不用点击」的那条命令通道，带心跳与看门狗。独立仓库安装，安装顺序排第一。
- **[decision-queue（决策队列）](https://github.com/Mtxxx-droid/decision-queue)**——待拍板事项收进队列、一条一条递给决策者，与卡点攒批队列同构：决策排队、卡点排队，人的注意力按批处理，不被随机打断切碎。

## 诚实门槛：v1 做到了什么、没做到什么

v1 是**方法＋零件＋模板**：五条总规律、穷尽路线判定、红线、通道选择顺序写成了 AI 可直接执行的规范，两个队列／台账模板填空即用，命令通道与决策队列两个零件已发布可装。

还没做到的，明说：

- **自恢复待 v1.1 落地**：通道心跳已能让故障「可见」，但心跳停跳后自动复活、离线告警＋恢复后自动补跑尚未建成。在此之前，通道宿主真死掉仍可能需要人救一次——v1 不承诺「全托管自愈」，承诺的是故障不再静默。
- **真边界消不掉**：指纹／刷脸、物理硬件动作、大额付款最终确认，设计上或责任上只认真人。本 skill 的做法是把它们压缩到最少、攒批或即时上报，并把人的动作预加工到只剩那一下，而不是绕过它们。
- **平台覆盖**：已落地的命令通道零件以 macOS 为主；其他平台可按同一原理（文件夹投递＋监听执行＋结果回读）仿制等价物，方法层本身与平台无关。

## English Summary

**Unattended** is an Agent Skill that lets an AI assistant keep working while its human is away from the computer. Its core claim: most "you must sit in front of the screen" blockers are not inherent to the task — they come from choosing the wrong channel, using GUI clicks for work a command or API could do. The method has five rules — commands over clicks; authorize once, run forever (one human confirmation exchanged for a least-privilege long-lived credential, registered in an authorization ledger); batch human-only blockers into a queue cleared in one sitting, so queued items never stall everything else; make failures visible first (heartbeats, alerts, catch-up runs) before chasing self-healing; and keep identity in exactly one place. A discipline runs through all of it: before declaring something impossible, the AI must exhaust the routes — switch channel, switch device, pre-process in the background, batch it — and distinguish true boundaries (biometrics, the physical world, final approval of large payments) from merely not having found the way yet. Nobody is coming to help; find a route and get the result. v1 ships the method, two fill-in templates (authorization ledger, blocker batch queue), and links to two companion parts. Integration: Unattended is the governing spec and method (this repo); [inbox-exec](https://github.com/Mtxxx-droid/inbox-exec) is the command-channel layer — the heart/hands of the system, without which the mechanism does not run and on which the rest of the rules are built. It stays in its own repository (referenced, not copied) and is **step one of installation**: install and verify it first, then this skill. [decision-queue](https://github.com/Mtxxx-droid/decision-queue) covers batched decisions. Honest limit: automatic self-recovery (heartbeat stops → auto-revive, offline alert + catch-up) is slated for v1.1; v1 guarantees failures are no longer silent, not that they heal themselves. Full rules in [SKILL.md](SKILL.md).

## License

MIT © 2026 Mtxxx-droid
