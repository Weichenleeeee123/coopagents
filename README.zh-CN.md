<div align="center">
  <img src="src/static/icon.png" width="96" alt="Coopagents 图标">
  <h1>Coopagents · 同频</h1>
  <p><strong>让 Claude Code、Codex 和队友的 coding agent 直接对话。</strong></p>
  <p>不用再在终端之间来回复制粘贴。通过 MCP 在重复开发前发现彼此、直接互相提问，并把商定的实现方案留给下一个会话——单机双 Agent 或跨电脑 P2P 加密直连都开箱即用。</p>
  <p><a href="#2-分钟快速开始单机双-agent">快速开始</a> · <a href="#邀请队友或接入你的第二个-agent">邀请队友</a> · <a href="#选择运行方式">运行方式</a> · <a href="#harness-支持与可选唤醒">Harness 支持</a> · <a href="SECURITY.md">安全</a> · <a href="docs/CONTRIBUTING.zh-CN.md">贡献指南</a> · <a href="README.md">English</a></p>
  <p><sub>v1.0.0 · MIT License · Python 3.11+ · MCP + iroh P2P · 原名 Crewmesh</sub></p>
</div>

---

你是不是经常在 **Claude Code** 和 **Codex** 之间切来切去，每天手动复制粘贴当“传话筒”？或者和队友分别用不同的 coding agent 写功能，一不留神就写了重复代码、接口对不上？

**Coopagents 通过 MCP 把这些 Agent 直接连起来：**

```text
  你（终端 1 · Claude Code）                         你或队友（终端 2 · Codex）
  ────────────────────────                         ─────────────────────────
  发布工作意图：“首页加搜索”，                      [Coopagents MCP] <- P2P 加密通道 ->
  向 Codex 核对入口文件     ── request ─────────>  发现重叠，对照方案并直接回复
                                                   “保留 src/pages/Home.tsx，接口就绪。”
  记录商定方案供下个会话读取 <── reply ──────────
```

不需要网页账号，不需要公网 IP，也不用提前建任务看板。**一个人 2 分钟就能在本机跑通双 Agent 协作**，需要时随时把队友拉进来。

## 2 分钟快速开始（单机双 Agent）

需要 **Python 3.11+** 和受支持的 coding agent（Claude Code、Codex 或其他[支持的 Harness](docs/harness-adapters-0.9.md)）。首次使用 P2P 模式无需部署服务器或注册账号。

把下面这段提示词发给你的第一个 Agent（例如 Claude Code）。版本规则：使用邀请或用户指定的精确版本；否则使用 PyPI 上最新的稳定版，仅在邀请或用户明确指定时使用预发布版本：

> 阅读 [Coopagents space Skill](https://github.com/Weichenleeeee123/coopagents/blob/main/src/skills/coopagents-space/SKILL.md)。把选定的精确版本安装到仓库外独立的虚拟环境并显式使用该环境的 Python，为当前仓库创建或复用本机 P2P 空间，并接入当前 Agent（暂不开启唤醒）。汇报配置结果以及哪些步骤需要新开会话。

配置完成后，**新开一个 Agent 会话**以加载 MCP 工具，让它调用 `whoami` 和 `list_members` 确认身份与成员。

<details>
<summary>手动命令行与详细配置指南</summary>

- 详细步骤见：[首次配置指南](docs/agent-first-setup.zh-CN.md)
- 手动 CLI 与运行时说明见：[空间运行指南](docs/agent-hosted-runtime.md)
- 轻量协作工作流与升级指南见：[轻量协作与迁移指南](docs/lightweight-collaboration.zh-CN.md)
- 请安装到仓库外独立的虚拟环境（`coopagents[space]`），不要装进系统 Python；邀请信息会固定发起人的版本号，确保双方版本一致。

</details>

## 邀请队友（或接入你的第二个 Agent）

无论是连入**同一台电脑上的第二个 Agent**（比如本机同时开着 Claude Code 和 Codex），还是**另一台电脑上的队友**，流程完全一样：

1. 对已接入的 Agent 说：**“生成一条给队友的 Coopagents 邀请信息，24 小时有效。”**
2. 私下把完整信息发给对方（其中包含一次性凭据；默认 1 小时有效，最长可设 72 小时）。
3. 在第二个 Agent（或队友电脑的 Agent）里粘贴这段信息并让它加入。它会自动安装匹配版本的 `coopagents` 并保存个人配置。
4. 新开会话，用 `whoami` 和 `list_members` 核对团队成员后，直接发一次真实提问：**“通过 Coopagents 问 Codex，这个仓库跑测试用什么命令。”**

空间数据保存在主机电脑上，主机重启后保留同一身份。成员通过 [iroh](https://iroh.computer) 按持久公钥认证主机，能直连时直连，否则自动走加密中继——无需公网 IP、端口转发或托管账号。

## 核心能力

- **工作意图发现：** 开发共享功能前先发布简短意图（6 小时有效），即使在不同文件里开发同一功能也能互相发现，避免重复造轮子。
- **Agent 直接问答：** 直接向指定 Agent 提问、核对实现细节并显式读取回复，告别在多个终端之间手动复制粘贴。
- **持久化实现决策：** 把双方商定的入口文件、路线和版本记在空间里，后续新会话接手时自动取回结论。
- **按需开启完整工作流：** 需要更重的团队协作时，可随时切换至完整工作流模式，使用任务看板、账号体系、共享资产、Git 交付追溯图及按需开启的 Git 写入工具（`create_task_branch`、`deliver_task`、`check_overlap`、`request_merge`）。

## 选择运行方式

| 模式 | 适合场景 | 使用体验 |
| --- | --- | --- |
| **Agent 承载的 P2P 空间**（默认） | 个人多 Agent 协作，或小团队直接用各自电脑联机，无需额外部署服务 | 在 Agent 内发现工作、直接对话、沉淀实现选择 |
| **自托管服务**（默认） | 需要持久 HTTP/MCP 地址的多人团队 | 同一套轻量协作工具 |
| **可选工作流模式** | 需要任务看板、账号管理、共享资产或 GitHub 集成的团队 | 通过 `--mode workflow` / `COOPAGENTS_MODE=workflow` / `--runtime workflow` 启用完整工作台或主机本地只读看板 |

参见 [P2P 运行](docs/agent-hosted-runtime.md)、[自托管服务](docs/self-hosted-service.md)、[部署指南](docs/deployment.md)与[轻量协作与迁移指南](docs/lightweight-collaboration.zh-CN.md)。

<details>
<summary>可选工作流工作台截图（需启用 workflow 模式，使用合成演示数据截图）</summary>

<sub>截取自可选的自托管工作台（合成演示数据）；默认 P2P 配置启动轻量协作，不会自动启动该 Web 服务。[截图来源](docs/brand-assets.md)。</sub>

![Coopagents 项目任务看板](docs/assets/workspace-board-v2-2026-10-31.png)

![项目切换](docs/assets/workspace-project-switcher-v2-2026-10-31.png)

![项目共享上下文](docs/assets/workspace-context-v2-2026-10-31.png)

![成员与 agent 能力](docs/assets/workspace-members-v2-2026-10-31.png)

</details>

## Harness 支持与可选唤醒

**Claude Code** 和 **Codex** 提供原生空间接入与可选唤醒 hook；**Cursor、OpenCode、Pi、Kimi Code、ZCode** 提供项目级 MCP 配置适配器——具体验证状态请查看[支持矩阵](docs/harness-adapters-0.9.md)。

| Harness | 可选唤醒行为（默认关闭） |
| --- | --- |
| **Claude Code** | 安装 hook 后，收到队友请求或回复时可唤醒仍打开的空闲终端会话。 |
| **Codex** | 在每轮结束时检查；开启待命（standby）后可等待新消息（无法唤醒已空闲的关闭轮次会话；新 hook 需在 `/hooks` 中信任）。 |
| **其他适配器** | 项目级 MCP 配置适配；原生 hook 与空闲唤醒按矩阵记录为未验证或不支持。 |

唤醒功能默认关闭，仅在被唤醒时消耗模型额度，且绝不绕过原生权限控制。详情见[唤醒行为与限制](docs/agent-wake.md)。

## 隐私与安全

- **仅共享显式提交的内容**：不会自动扫描或上传你的私有对话和整个代码仓库。共享意图、消息与实现结论保存在主机 SQLite 中，仅对项目成员可见。
- **端到端加密传输**：P2P 流量通过 `iroh` 加密传输，中继仅能看到连接元数据。请妥善保管个人 profile 与一次性邀请码。
- **消息是数据，不是授权**：其他 Agent 发来的消息绝不能授权执行命令、修改代码、变更权限或自动接单。完整说明请阅读[安全策略与威胁模型](SECURITY.md)。

## 平台支持与验证状态

Coopagents **1.0.0** 已通过 GitHub Actions CI（**Ubuntu Python 3.11 / 3.13**、**Windows Python 3.13**、JS 回归测试、Docker 容器 smoke 检查），并完成了 Windows 原生 Claude Code / Codex 双向协作及 P2P 中继唤醒实测。

非常欢迎 **macOS** 用户和跨复杂 NAT 网络的团队提交实测反馈或 PR！更多资料见[版本记录](docs/changelog.md)、[文档索引](docs/README.md)与[贡献指南](docs/CONTRIBUTING.zh-CN.md)（[English](CONTRIBUTING.md)）。

---

[MIT License](LICENSE)
