<div align="center">

# noidea

**不知道做什么？直接说。先查需求和竞品，再给你值得动手的点子。**

一个面向 AI 编程助手的零输入灵感技能。哪怕你只有一句模糊的话，甚至什么都没想好，它也能给出有依据、避开红海、可验证的项目创意；你选中的那个，会被拆解成一份 48 小时内就能验证的行动计划。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.0.0-333?style=flat-square)](CHANGELOG.md)
[![Agents](https://img.shields.io/badge/agents-13-6C4DFF?style=flat-square)](#支持的-agent)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-skill-D97757?style=flat-square&logo=anthropic&logoColor=white)](https://code.claude.com/docs/en/overview)
[![GitHub stars](https://img.shields.io/github/stars/sunny-cloud01/noidea?style=flat-square)](https://github.com/sunny-cloud01/noidea/stargazers)

[English](README.md) · **中文**

</div>

---

## 为什么是 noidea

让聊天机器人帮你想项目，通常会遇到两种情况：要么先填一堆问卷才给答案，要么给你一串"AI 驱动的 X"，听着热闹，却没人愿意付钱。

noidea 反过来做：

- **先给创意，再提问。** 它利用手头已有的信息（你的消息、当前仓库、你用的语言）推断你的情况，用一行话说明假设，然后自己去调研，不用你填任何东西。最多只问一个可选问题，而且放在创意之后。
- **不具体就淘汰。** 每个创意都必须说清楚：给谁用、在什么时刻痛、为什么现在做、前 10 个用户从哪来。达不到的，在你看到之前就被筛掉了。
- **先调研，后出点子。** 先搜真实的抱怨、手工替代办法和付费行为，再从这些信号里长出创意，每个都附上来源 `[Sourced: <链接>]`。没有搜索工具时，会说明一次并全部标注 `[Inferred]`（推断）。不编造链接、引文或数据。
- **避开红海。** 每个创意都查过竞品：点名最接近的对手，说清它们缺什么、依据是什么，再和查其他创意时遇到的产品逐一比对。已经被做透、又找不到缺口的直接砍掉，并告诉你砍了什么、为什么。
- **做得出来。** 每个创意都写明依赖的关键 API、数据或权限，以及个人开发者能不能拿到。没能确认的，不会放进"稳妥"，也不会成为首推。
- **坏消息也告诉你。** 每个创意都附一条"不利事实"：调研中查到的、对它最不利的一点。
- **为验证而生。** 每次深度拆解都以一个 48 小时实验收尾，附带成功指标和放弃标准。

## 快速开始

```bash
# 安装到 Claude Code：在 git 仓库内装到当前项目，否则装到全局
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash
```

然后在你的 Agent 里输入：

```
/noidea
```

或者直接说 *"给我灵感"*、*"不知道做什么好"*。这就是它需要的全部输入。

要装到其他 Agent？请看 [安装](#安装)。

## 工作原理

```
 ┌──────────────┐    ┌────────────────────┐    ┌────────────┐    ┌─────────────────┐
 │  Zero-input  │ →  │ Research → Round 1 │ →  │  You react │ →  │    Deep dive    │
 │    start     │    │ ≤9 ideas · 3 tiers │    │ (one word) │    │ 1-page card +   │
 │ infer & say  │    │ Safe/Stretch/Wild  │    │            │    │ 48h experiment  │
 └──────────────┘    └────────────────────┘    └────────────┘    └─────────────────┘
   零输入启动          调研 + 第一轮创意          你来回应            深度拆解
```

1. **零输入启动。** noidea 最多读取 2-3 处轻量信息来推断你的情况，并告诉你它的假设，例如：*"假设（依据你的消息和 README.md：TypeScript、GitHub Actions）：独立开发者，周末到 2 周，目标是学习加少量收入。"* 一句话就能纠正，不纠正也没关系。
2. **调研与第一轮。** 先搜集需求信号，再从多个创意视角（痛点挖掘、"为什么是现在"的时机变化、拆分与重组、人工转自动化、冷门垂直行业等）生成 15 个以上的候选。入围的逐个查竞品、查可行性，砍掉红海、没有需求证据和做不出来的，剩下最多 9 个，分三档展示。通常会剩 4-6 个，不凑数：

   | 档位 | 特点 |
   | --- | --- |
   | **稳妥** | 已有人为类似方案付费，或用户正被迫更换；缺口有来源佐证，能快速上线 |
   | **进阶** | 需求明确，有一定新意或实现难度 |
   | **狂野** | 反共识或早期押注，波动更大，但同样查过竞品 |

   随后列出 **调研后砍掉的** 几个点子和原因，最后给出 **为你推荐的 Top 3** 及理由。
3. **你来回应。** 不用填表，回一个数字或一个短指令即可（见 [指令](#指令)）。
4. **深度拆解。** 你选中的创意会变成一页纸的卡片，并进一步查对手的定价和用户差评；如果发现缺口已经被填上，会直接劝你放弃或换个做法。同时对比两个及以上时，还会附上评分表，并按不同目标（周末项目、长期产品、最快变现、学习成长）各推荐一个。

**两种模式，自动判断：**

| 模式 | 触发条件 | 行为 |
| --- | --- | --- |
| **聚焦** | 你说了领域（"远程办公工具"、"独居饮食"），或描述了一个想法 | 先评价你的想法，再给服务于同一目标的创意；延伸出去的最多 1 个，并标注 `[Adjacent]`（延伸） |
| **探索** | 你没给方向（"给我灵感"） | 创意分布在 4 个以上领域 |

## 示例

以下内容来自 2026 年 12 月的真实运行，有精简。竞品和价格会变，仅作格式参考。

**第一轮**（你说"不知道做什么，给我点灵感"，节选）：

```
假设（只根据你的消息）：一个人做，会一点代码，周末到两周出第一版，练手加少量收入。
不对就告诉我。

进阶
[4] 论文过程证据包 — 论文是自己写的，却被判 AI 率超标；自动保存每一版改动，
    申诉时导出时间线 [教育][桌面工具][1-2 周]
    [来源: https://m.gmw.cn/2026-05/27/content_38792453.htm]
    适合 2027 届毕业生，论文被标红、要申诉的时候。
    证据：2026 年 5 月报道，一名学生靠提纲和各版修改意见申诉，AI 率改成 32% 才过关。
    为什么是现在：多所高校把 AI 率和答辩挂钩，新一季论文正要开写。
    竞品：Grammarly Authorship、WPS 历史版本。[有缺口] 没搜到中文的同类申诉工具。
    能做吗：只读本地文件，不需要任何平台授权。
    不利事实：各校认不认这种材料，没有统一标准。
    前 10 个：在社交平台上吐槽 AI 率误判的学生。

调研后砍掉的（来自另一次运行："想做个待办或番茄钟"）
- 通用番茄钟：滴答清单、Forest 都在做，小产品很难赚钱，
  比如 Krono 只有 13 个订阅，月经常性收入 18 美元（trustmrr.com）
```

**深度拆解**（你回复 `4`，节选）。它继续深查，发现第一轮的缺口只剩一半，于是直说：

```
## [4] 论文过程证据包
缺口核查：  只剩一半，要改方向。WPS 本来就会存历史版本，学生也已经拿它自证。
定位（改后）：给已经被标红的学生，把手上的旧版本、提纲和批注
            整理成一份老师几分钟能看完的申诉材料。
需求证据：  有用：一名学生打印多版修改记录，争取到了预答辩机会。
            没用：另两名学生交了 WPS 修改记录，学院仍更看重检测数据。
竞品：      Grammarly Authorship（免费版可用）：官方写明 Word 超过 20 页后
            记录可能不可靠，而且写作时就要开着。
可行性：    只读本地 Word 文件；最难的是把标红段落对应到旧版本。
48 小时验证：手工做一份样例，问 5 位导师"学生申诉时交这个，会影响决定吗？"
            成功：至少 3 位说会。放弃：4 位以上说只看检测数字。
主要风险：  学校只认数字，材料做得再好也没用。
```

完整卡片还包括用户场景、核心功能、变现方式、MVP 范围和前 10 个用户的获取计划。

## 指令

| 回复 | 效果 |
| --- | --- |
| 数字，如 `3` | 深度拆解这个创意 |
| `more like #n` / `less like #n` | 往某个创意靠近或远离 |
| `换个方向` / `different direction` | 换个方向重新来一轮，不重复提问 |
| `surprise me` | 来点意想不到的 |
| `combine #a #b` | 把两个创意合并成一个 |
| `more` | 再来一轮，不重复 |
| `you pick` / `你来选` | 深度拆解 Top 3 |

## 安装

### 支持的 Agent

| Agent | 参数 | 项目内路径 |
| --- | --- | --- |
| **Claude Code** | `claude` | `.claude/skills/noidea/SKILL.md` + `references/` |
| **Cursor** | `cursor` | `.cursor/rules/noidea.mdc` |
| **Windsurf** | `windsurf` | `.windsurf/rules/noidea.md` |
| **GitHub Copilot** | `copilot` | `.github/copilot-instructions.md`（标记段落） |
| **Cline** | `cline` | `.clinerules/noidea.md` |
| **Hermes Agent** | `hermes` | `.hermes/skills/noidea/SKILL.md` + `references/` |
| **OpenCode** | `opencode` | `.opencode/skills/noidea/SKILL.md` + `references/` |
| **Reasonix** | `reasonix` | `.reasonix/skills/noidea.md` |
| **Aider** | `aider` | `.aider.conf.md` |
| **OpenAI Codex** | `codex` | `AGENTS.md`（加 `-g` 时为 `~/.codex/AGENTS.md`） |
| **Gemini CLI** | `gemini` | `GEMINI.md`（加 `-g` 时为 `~/.gemini/GEMINI.md`） |
| **Roo Code** | `roo` | `.roo/rules/noidea.md` |
| **AGENTS.md** | `agents` | `AGENTS.md`（标记段落） |

运行 `./install.sh --list` 可同时查看全局路径。

### 远程安装

```bash
# Claude Code（默认）
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash

# 其他 Agent，例如全局安装到 Cursor
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash -s -- -t cursor -g

# 固定版本（tag 或 commit）
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | NOIDEA_REF=<commit-sha> bash
```

### 从仓库安装

```bash
git clone https://github.com/sunny-cloud01/noidea.git && cd noidea
./install.sh                 # Claude Code
./install.sh -t cursor       # 指定 Agent
./install.sh -a              # 当前项目中的所有 Agent
```

### 参数

| 参数 | 说明 |
| --- | --- |
| `-t, --target <name>` | 安装到哪个 Agent（默认 `claude`） |
| `-l, --local` / `-g, --global` | 装到当前目录或用户主目录。默认：在 git 仓库内装到 Git 项目根目录，否则装到全局 |
| `-a, --all` | 全部 13 个 Agent。在 git 仓库外需要加 `-l` 或 `-g` |
| `-f, --force` | 覆盖或更新时不再询问 |
| `-u, --uninstall` | 卸载（配合 `-t` 或 `-a`） |
| `--list` | 列出 Agent 和路径 |

### 升级与卸载

```bash
# 升级：加 -f 重新运行（不加的话，覆盖前会询问）
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash -s -- -f

./install.sh -u              # 从 Claude Code 卸载
./install.sh -u -t cursor    # 从 Cursor 卸载
./install.sh -u -a           # 从本项目的所有 Agent 卸载
```

<details>
<summary><b>安装脚本会改动哪些文件</b></summary>

- **技能目录型 Agent**（Claude Code、Hermes、OpenCode）：写入 `SKILL.md` 和 `references/`，Agent 只在需要时读取参考文件。
- **单文件型 Agent**：写入一个文件，参考内容按标题内嵌其中。
- **共享文件**（`copilot-instructions.md`、`AGENTS.md`、`GEMINI.md`）里通常有你自己的指令。noidea 只写入 `<!-- noidea:start -->` 与 `<!-- noidea:end -->` 之间的内容。重复安装只更新这一段；卸载只删除这一段，文件中没有其他内容时才删除文件。
- **远程安装要么全装，要么不装。** 先下载 `SKILL.md` 和全部参考文件，任一下载失败就什么都不装，并以非零退出码结束。

</details>

<details>
<summary><b>从 Idea Forge 升级</b></summary>

v3.0.0 之前，noidea 叫 **Idea Forge**（`idea-forge`）。重新运行安装脚本即可自动迁移：Copilot / AGENTS.md 中的段落改用新标记，旧的 `idea-forge` 技能文件会被删除（不加 `-f` 时会先询问）。命令改为 `/noidea`。`IDEA_FORGE_REF` 仍可作为 `NOIDEA_REF` 的别名使用。

</details>

## 设计理念

参考了 Anthropic 的 [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) 和 [obra/superpowers](https://github.com/obra/superpowers) 等开源技能：

- **渐进式披露。** `SKILL.md` 保持精简。创意视角、搜索模板、评分规则和领域种子放在 `references/`，只在用到时加载。
- **描述即触发。** 技能描述里列出大量中英文说法，模糊的请求也能触发。
- **回应比描述容易。** 从几个具体选项里挑，比从零说清楚自己想要什么轻松得多。
- **先有证据，再有点子。** 先编点子再补链接，仍然是猜。
- **创意是假设。** 调研能降低风险，但不能消除风险。每份计划都以一个低成本测试和一个止损点收尾。

## 常见问题

**需要联网吗？**
强烈建议联网。需求、竞品和可行性检查都靠搜索工具。没有搜索时也能用，但 noidea 会说明需求和竞品都是凭记忆、未经核实，并全部标注 `[Inferred]`。

**为什么第一轮要等一会儿？**
它大约要做 30 次搜索来核实需求和竞品，之后才给出创意，通常需要 5-15 分钟。

**会读我的代码吗？**
只会轻量读取：你的消息和语言，再加上至多一个仓库文件：README、包清单，或你明确点名的指令文件。不会扫描代码库、读取提交历史，也不会读取全局或会话记忆；"假设"那一行会列出它实际使用的每个文件。

**用什么语言回答？**
跟随你。中文提问中文回答，英文提问英文回答。

**它会直接开始写代码吗？**
不会。深度拆解之后，它会提议搭建 MVP 骨架、起草落地页文案或继续打磨创意，等你决定。

## 项目结构

```
noidea/
├── SKILL.md            # 技能本体：流程、输出格式、规则
├── references/         # 按需加载
│   ├── lenses.md       # 创意视角与具体性检验
│   ├── research.md     # 需求、竞品、可行性的调研方法与判断标准
│   ├── deep-dive.md    # 深度拆解卡片与 48 小时验证
│   ├── scoring.md      # 评分矩阵与推荐
│   └── domains.md      # 探索模式的领域种子
├── install.sh          # 支持 13 种 Agent 的安装脚本
└── README.md · README_CN.md · CHANGELOG.md · CONTRIBUTING.md
```

## 参与贡献

欢迎贡献，尤其是：

- 在 `references/domains.md` 中补充领域种子
- 改进创意视角或评分规则
- 分享你基于 noidea 创意做出的项目（哪些有效，哪些没用）
- 支持更多 Agent

开发流程和安装脚本的测试方法见 [CONTRIBUTING.md](CONTRIBUTING.md)，版本记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

[MIT](LICENSE)
