# 在 OpenClaw 上搭建 Agent

> 系列文档：  
> 1. [Agent 与 AI Agent：概念、区别与底层](./01-Agent与AI-Agent-概念区别与底层.md)  
> 2. [从零搭建 AI Agent](./02-从零搭建AI-Agent.md)  
> 3. **本篇**：在开源 OpenClaw 上搭建可用的 Agent  
>
> 官方文档：[https://docs.openclaw.ai/](https://docs.openclaw.ai/)  
> 项目站点：[https://openclaw.ai/](https://openclaw.ai/)

---

## 0. Doc A 十行回顾 + 和 Doc B 的分工

### 0.1 概念回顾

1. Agent：目标 + 行动 + 反馈。  
2. AI Agent：用 LLM 做决策。  
3. 底层：LLM + Tools + Loop + Memory/Context。  
4. 模型提议调用工具，运行时真正执行。  
5. 必须有步数限制、权限与可观测日志。  

### 0.2 Doc B vs Doc C

| | 从零搭建（Doc B） | OpenClaw（Doc C） |
|--|------------------|-------------------|
| 你主要造什么 | 循环、工具执行、会话拼装 | 人设、技能、通道、权限、记忆内容 |
| 引擎（Loop/Runtime） | 自己写 | OpenClaw 已提供 |
| 入口 | 自己做 CLI/网页 | Telegram/Discord/Slack/WhatsApp/控制台等 |
| 记忆 | 自己设计 | Workspace 文件 + memory 能力 |
| 适合 | 学原理、嵌进自有产品 | 自托管个人/团队助理，尽快能用 |

> **OpenClaw 不是让你从零实现 Agent 循环，而是提供一个自托管网关 + 内置 Agent 运行时。**  
> 你在它上面「搭建 Agent」，重点是配置与扩展，不是重写发动机。

---

## 1. OpenClaw 是什么、解决什么、不解决什么

### 1.1 一句话定义

**OpenClaw** 是开源、可自托管的 **AI Agent 网关（Gateway）**：  
把聊天软件（以及控制台、节点等）接到 Agent 运行时，让你能在常用聊天入口里使唤一个带工具、会话与记忆的助手。

### 1.2 它帮你挡住了哪些脏活

若你从零做「能在 Telegram 里用的编码助理」，通常要自己解决：

- 各聊天平台协议与鉴权  
- 会话存储与路由（私聊/群聊）  
- Agent 循环与工具装配  
- 长期记忆怎么落盘  
- 多 Agent 隔离  
- 权限、配对、远程访问  

OpenClaw 把这些做成可运行的系统；你更多在 **Workspace、Skills、通道、模型、安全策略** 上工作。

### 1.3 它不自动保证的事

- 不保证模型永远正确  
- 不自动替你想清楚业务目标  
- 不意味着可以无限制开放高危工具  
- 不替代你对公司数据与合规负责  

### 1.4 架构直觉图

```text
WhatsApp / Telegram / Discord / Slack / WebChat / ...
                    ↓
              OpenClaw Gateway
         （会话、路由、通道插件）
                    ↓
              Agent Runtime
     （模型 + 工具 + 循环 + 记忆装配）
                    ↓
        Workspace（人设/规则/记忆文件）
        Skills / Plugins（扩展能力）
```

### 本节只记

- OpenClaw ≈ **网关 + Agent 运行时 + 可扩展技能**。  
- 你搭的是「自己的助理」，不是再造一套 Loop。

---

## 2. 安装与首次跑通

> 以下命令以官方文档常用路径为准；版本与 Node 要求可能更新，**以 [docs.openclaw.ai](https://docs.openclaw.ai/) 为准**。

### 2.1 前置条件（零基础解释）

| 需要 | 是什么 | 为什么 |
|------|--------|--------|
| Node.js | 运行 JavaScript 生态程序的环境 | OpenClaw CLI/Gateway 依赖它 |
| npm | Node 的包管理器 | 用来安装 `openclaw` |
| 模型 API Key | 调用 LLM 的密钥 | Agent 的「脑」要有算力来源 |
| 能联网的机器 | 本机或服务器 | 拉依赖、调模型、接聊天平台 |

官方常见要求大致是较新的 Node（文档曾提到 Node 22 LTS 兼容、更高版本推荐）。安装 Node 后，在终端检查：

```bash
node -v
npm -v
```

### 2.2 安装 CLI

```bash
npm install -g openclaw@latest
```

含义：

- `npm install`：安装软件包  
- `-g`：全局安装，便于到处运行 `openclaw` 命令  
- `@latest`：最新版  

### 2.3 引导安装 / 开机

```bash
openclaw onboard --install-daemon
```

含义（直觉上）：

- `onboard`：引导你完成初始配置（模型、基本选项等）  
- `--install-daemon`：尝试把 Gateway 装成后台服务，开机或崩溃后更好恢复（具体行为随系统而异）  

按向导填写模型提供商与密钥。密钥仍遵循 Doc B 的原则：**不要发到公开地方**。

### 2.4 打开控制台（Dashboard）

```bash
openclaw dashboard
```

常见本地地址（以实际输出/文档为准）：

- `http://127.0.0.1:18789/`

在浏览器里先完成一轮对话，确认：

- Gateway 在跑  
- 模型能响应  
- 你能看到会话  

### 2.5 配置文件在哪

常见位置：

- 配置：`~/.openclaw/openclaw.json`  
  - Windows 上 `~` 通常对应 `C:\Users\你的用户名\`  
- Agent 工作区：默认常见为 `~/.openclaw/workspace`（可按配置改）

如果你什么额外通道都不配：仍可用 Web 控制台聊天，默认会话策略按官方默认（例如私聊共享主会话、群聊隔离等——以当前文档为准）。

### 2.6 首次跑通检查清单

- [ ] `openclaw` 命令可用  
- [ ] Dashboard 能打开  
- [ ] 发一句话有模型回复  
- [ ] 知道配置文件与 workspace 目录位置  

### 本节只记

- 安装 → onboard → dashboard 对话成功，才进入「搭建自己的 Agent」。

---

## 3. Workspace：用文件定义「这是谁的 Agent」

### 3.1 Workspace 是什么

**Workspace（工作区）** 是 Agent 的「家目录」：

- 文件工具默认在这里工作  
- 人设、规则、记忆文件从这里加载  
- 多 Agent 时，常常一人一份 workspace，实现隔离  

把它理解成：**可版本管理的助手说明书 + 工作台**，而不是神秘黑盒配置页。

### 3.2 核心文件（逐个讲）

不同版本文件集合可能微调，下列是 OpenClaw 文档中常见、且实践中最重要的一组：

| 文件 | 作用 | 你该写什么 |
|------|------|------------|
| `SOUL.md` | 人格、语气、价值观、边界 | 「你是谁、怎么说话、绝不做什么」 |
| `AGENTS.md` | 操作规程、做事方式、记忆习惯 | 「接到任务怎么拆解、如何用工具、如何汇报」 |
| `USER.md` | 用户是谁 | 称呼、时区、偏好、背景 |
| `IDENTITY.md` | 对外身份 | 名字、气质、标识 |
| `TOOLS.md` | 工具使用约定 | 哪些工具优先、坑点、团队规范 |
| `MEMORY.md` | 长期记忆 | 稳定事实、重要决定、偏好 |
| `HEARTBEAT.md` | 心跳/定时醒来时做什么 | 主动巡检、提醒、汇总规则 |
| `BOOTSTRAP.md` | 首次启动仪式 | 一次性初始化（完成后常被删除） |

**加载直觉**：新会话开始时，OpenClaw 往往会把这些文件（若存在）注入到系统侧上下文（Project Context）。  
因此：**改这些 Markdown，就是在改 Agent 行为。**

### 3.3 怎么写才有效（实用模板思路）

#### `SOUL.md` 示例结构

```markdown
# 人格
我是务实、简洁的技术助理。

# 风格
- 先给结论，再给步骤
- 不说空话

# 硬边界
- 不编造没读过的文件内容
- 不执行未确认的破坏性操作
- 不确定就提问或先只读调查
```

#### `AGENTS.md` 示例结构

```markdown
# 工作方式
1. 复述目标与验收标准
2. 先只读收集信息
3. 再小步修改
4. 用日志/结果证明完成

# 记忆
- 重要偏好写入 MEMORY.md
- 不要把一次性临时信息当成长期记忆
```

#### `USER.md` 示例结构

```markdown
- 称呼：……
- 时区：Asia/Shanghai
- 偏好：中文；解释偏详细；举例要具体
```

### 3.4 长期记忆怎么用

OpenClaw 的记忆哲学很「工程」：

- 模型不会魔法永记；**写下的 Markdown 才算记住**  
- 常见还有按日期的 `memory/YYYY-MM-DD.md` 日记式记录  
- 通过 memory 相关工具做检索（如语义搜索），而不是把全部历史硬塞进上下文  

进阶可关注官方的 memory 插件、memory-wiki、dreaming（整理短期信号并提升为长期记忆）等能力——等你主路径跑通再加。

### 本节只记

- 在 OpenClaw 上「调教 Agent」，第一阵地是 **Workspace 里的 Markdown**。  
- `SOUL` 管人格边界，`AGENTS` 管方法，`MEMORY` 管长期事实。

---

## 4. Skills：给 Agent 加「会做的事」

### 4.1 Skill 是什么

**Skill（技能）** 通常是一份（或一套）说明文件，教 Agent：

- 某类任务怎么做  
- 该用哪些工具、按什么顺序  
- 输入输出长什么样  
- 失败怎么处理  

它很像「标准作业程序（SOP）+ 工具说明书」。  
Agent 变强，常常不是因为换了更大模型，而是因为 **Skill 写得更好、更可执行**。

### 4.2 Skill 放哪（可见范围）

文档中的常见优先级（高优先级覆盖低优先级，具体以官方为准）：

1. 当前 workspace 的 `skills/`  
2. 项目级 `.agents/skills`  
3. 用户级 `~/.agents/skills`  
4. 本机托管 `~/.openclaw/skills`  
5. 安装自带的 bundled skills  
6. 额外目录 / 插件自带 skills  

**实战建议**

- 只给某一个 Agent 的能力 → 放该 Agent 的 workspace `skills/`  
- 所有 Agent 共享 → `~/.openclaw/skills/`  

还可用配置里的 skills allowlist：即使技能文件可见，也可以按 Agent 关掉。

### 4.3 一个最小 Skill 长什么样（概念）

典型是目录 + `SKILL.md`：

```text
skills/
  meeting-notes/
    SKILL.md
```

`SKILL.md` 里写：

- 名称与适用场景  
- 步骤  
- 需要的工具  
- 示例输入输出  
- 禁止事项  

（若使用 frontmatter 元数据、权限声明等，按当前 Skills 文档格式写。）

### 4.4 Skills 与 Plugins 的关系

- **Skill**：偏「怎么做」的知识与流程（常是 Markdown）  
- **Plugin**：偏「系统级扩展」——新通道、新工具实现、新存储等  

插件也可自带 skills。社区侧有 **ClawHub** 一类市场概念：安装别人的技能/插件前，务必看清权限与信任来源。

### 4.5 建议你做的第一个自定义 Skill

选一个你真实会重复的任务，例如：

- 「把一段会议草稿整理成待办列表」  
- 「按公司模板写周报」  
- 「只读方式检查某个目录的实验记录是否缺字段」  

验收标准：

- 换一种说法提问，仍走同一套步骤  
- 缺信息时会问你，而不是瞎填  
- 不越权使用高危工具  

### 本节只记

- 扩展 OpenClaw Agent 的日常方式：**写 Skill +（必要时）装 Plugin**。  
- 先做 1 个高频小技能，再追求技能库。

---

## 5. 接聊天通道：让 Agent「活在你已有的入口」

### 5.1 为什么要接通道

Dashboard 适合调试；真正好用往往是：

- 手机上 Telegram 发一句就跑  
- 团队 Discord/Slack 里 @它  
- 其它已在用的聊天工具  

Gateway 的价值：一个进程服务多个通道。

### 5.2 建议的第一次

官方常建议 **Telegram** 作为较快的上手通道（具体步骤随文档更新）。  
通用流程是：

1. 在对应平台创建 bot / 应用，拿到 token  
2. 写入 OpenClaw 配置  
3. 做配对 / allowlist（允许谁跟它说话）  
4. 发消息测试  

### 5.3 安全底线（通道侧）

- **allowFrom / 白名单**：只允许你的账号或团队账号  
- 群聊：**要求 @提及** 再响应，避免群里每句话都触发、烧钱且扰民  
- 远程访问 Gateway 时注意 token、反向代理与网络暴露面  

配置示例（概念，字段以你版本文档为准）：

```json5
{
  channels: {
    // 示例：限制来源、群聊要提及
  },
  messages: {
    groupChat: {
      mentionPatterns: ["@openclaw"]
    }
  }
}
```

### 本节只记

- 通道是遥控器；**先白名单，后开放**。  
- 群聊默认保守。

---

## 6. 多 Agent：什么时候拆，怎么隔离

### 6.1 为什么要多个 Agent

一个万能助手容易：

- 人设冲突（又要毒舌又要客服温柔）  
- 记忆污染（项目 A 的约定串到项目 B）  
- 权限过大（所有人共用同一高权限工具箱）  

多 Agent 让你按职责拆：例如 `research`、`coding`、`ops`。

### 6.2 每个 Agent 通常隔离什么

根据 OpenClaw 多 Agent 文档的常见模型：

- **Workspace**：人设与文件记忆隔离  
- **agentDir**：该 Agent 自己的状态/认证等  
- **Session store**：聊天历史隔离  
- **Skills allowlist**：能力隔离  
- 可选：不同模型、不同沙箱策略  

### 6.3 路由（Routing）

入站消息如何进入「哪一个 Agent」：

- 按通道  
- 按账号  
- 按群  
- 按绑定规则（bindings）  

搭多 Agent 前，先画一张简单表：

| 来源 | 进入的 Agent | 原因 |
|------|--------------|------|
| 你的 Telegram 私聊 | personal | 私人助理 |
| 某 Discord 频道 | coding | 只谈代码 |
| 运维群 | ops | 只读监控，高危操作关闭 |

### 本节只记

- 多 Agent 的本质是 **隔离：记忆、权限、人设、会话**。  
- 先拆清楚职责，再配路由。

---

## 7. 权限、白名单、沙箱

### 7.1 三层防护（推荐心智）

1. **谁可以说话**：通道 allowlist / 配对  
2. **能用哪些技能与工具**：skills/tools 允许列表  
3. **工具能伤到多大范围**：sandbox、工作目录限制、人工确认  

### 7.2 和 Doc B 的对应

| Doc B 做法 | OpenClaw 对应 |
|------------|---------------|
| `ALLOWED_DIR` 读文件沙箱 | workspace / sandbox 配置 |
| 工具白名单 | skills/tools allowlist |
| `max_steps` | 运行时限制与策略（按版本配置） |
| 日志 trace | Gateway/会话日志与诊断工具 |

### 7.3 上线前安全清单

- [ ] 未对公网裸奔无鉴权的管理面  
- [ ] 聊天来源有白名单  
- [ ] 高危工具默认关  
- [ ] 群聊需提及  
- [ ] API Key 与 bot token 不进公开仓库  
- [ ] 先用低权限模型/小范围试用  

### 本节只记

- OpenClaw 让你更快拥有能力；**安全策略要你自己收紧**。

---

## 8. 推荐最小落地路径（个人助理一条龙）

按这个顺序做，成功率最高：

### 第 1 天：能聊

1. 安装并 onboard  
2. Dashboard 对话成功  
3. 写好 `SOUL.md` + `USER.md` 最小版  

### 第 2 天：像你的助理

4. 完善 `AGENTS.md`（你的工作方式）  
5. 把 5 条长期偏好写入 `MEMORY.md`  
6. 再聊一轮，看是否遵守边界  

### 第 3 天：能从手机用

7. 接一个通道（如 Telegram）  
8. 配白名单  
9. 手机上完成同一个任务  

### 第 4 天：有专长

10. 写 1 个自定义 Skill（只做一件高频事）  
11. 用 10 个真实问题测 Skill  
12. 失败案例回写到 Skill/AGENTS.md  

### 之后再考虑

- 多 Agent  
- Cron / Heartbeat 主动任务  
- 更多插件与 ClawHub  
- 更强记忆插件  

### 与 Doc B 两个最小例子的映射

| Doc B 例子 | 在 OpenClaw 上怎么对等练习 |
|------------|----------------------------|
| A 联网问答 | 确保浏览器/网络类能力可用；用真实问句测是否先查再答 |
| B 读文件总结 | 把样本放进 workspace，要求先读后总结；写进 Skill 固化流程 |

---

## 9. 对照表：从零 vs OpenClaw，你各负责什么

| 能力块 | 从零搭建时你负责 | OpenClaw 上你负责 |
|--------|------------------|-------------------|
| LLM 调用 | 写 API 客户端 | 配 Provider / 模型 / 故障切换 |
| Tool 执行 | 自己实现函数 | 用内置工具 + 插件 + Skill 约定 |
| Loop | 自己写 while | 使用内置 Runtime |
| 会话 | 自己存 messages | Gateway 会话与路由 |
| 记忆 | 自己设计存储 | Workspace/MEMORY + memory 插件 |
| 聊天入口 | 自己接 Bot API | 通道插件 |
| 人设与制度 | System Prompt 字符串 | `SOUL.md` / `AGENTS.md` 等 |
| 安全 | 全自己做 | 配置白名单/沙箱 + 自己的制度 |

---

## 10. 常见问题（零基础向）

**Q1：我不会写代码，还能用 OpenClaw 吗？**  
能从「安装 + 改 Markdown 人设 + 接通道」开始。自定义插件级扩展以后再学。Skill 很多是文档能力，不是先要会写大型项目。

**Q2：这和 Cursor 里的 Agent 是一回事吗？**  
都是 AI Agent 思想；产品形态不同。Cursor 偏编程 IDE 内协作；OpenClaw 偏自托管、多聊天入口的个人/团队助理网关。

**Q3：必须用多智能体吗？**  
不必。先把单 Agent 的边界与 Skill 做稳，再拆。

**Q4：模型选本地还是云端？**  
本地更可控、但效果与运维成本看硬件；云端更强更快上手、但数据与费用要评估。OpenClaw 支持 BYOM（自带模型）思路，按官方 Models 文档配置。

**Q5：文档命令与我屏幕不一致？**  
以你安装版本的官方文档为准。本篇讲的是稳定方法论：Gateway、Workspace、Skills、通道、权限。

---

## 11. 检查清单

### 平台层

- [ ] Node/npm 可用  
- [ ] `openclaw` 安装成功  
- [ ] onboard 完成，Dashboard 可聊  

### Agent 层

- [ ] 找到 workspace 目录  
- [ ] 写了 `SOUL.md` / `AGENTS.md` / `USER.md`  
- [ ] `MEMORY.md` 有至少几条真实偏好  
- [ ] 至少 1 个自定义 Skill 并通过人工评测  

### 通道与安全

- [ ] 至少一个常用通道可用  
- [ ] 来源白名单  
- [ ] 群聊提及策略（若使用群）  
- [ ] 高危能力关闭或需确认  

### 认知层

- [ ] 能向别人讲清：OpenClaw 替你做了 Loop/网关，你负责目标与边界  
- [ ] 知道何时该回 Doc B 理解原理  

---

## 12. 术语表

| 术语 | 含义 |
|------|------|
| Gateway | 网关进程：通道接入、会话、路由中枢 |
| Workspace | Agent 工作区与说明书目录 |
| Skill | 可加载的技能说明/流程包 |
| Plugin | 系统扩展（通道、工具、存储等） |
| Binding / Routing | 消息落到哪个 Agent 的规则 |
| Allowlist | 白名单 |
| Sandbox | 沙箱隔离执行环境 |
| Dashboard / Control UI | 网页控制台 |
| ClawHub | 技能/插件市场相关生态（关注信任） |
| BYOM | Bring Your Own Model，自带模型 |
| Heartbeat | 定时/心跳触发的主动行为 |
| Daemon | 后台服务进程 |

---

## 13. 系列收束：五点地图

回到本系列一开始要记住的五点：

1. **什么是 Agent / AI Agent** → Doc A  
2. **区别（Chat / Workflow / Agent）** → Doc A  
3. **底层四块** → Doc A  
4. **如何从零搭建** → Doc B（例子 A 联网问答 + 例子 B 读文件总结）  
5. **如何在 OpenClaw 上搭建** → 本篇  

如果你走完 Doc B 的最小样机，再走完本篇的「四天路径」，你就同时具备：

- **原理层**：知道发动机怎么转  
- **平台层**：知道怎么把助理部署进真实生活入口  

下一步建议：选一个真实、小、可验收的个人任务，用 OpenClaw Skill 固化它，连续用一周，再迭代 `AGENTS.md` 与记忆。
