# Antigravity Skills — AI Agent 开发与发版门禁技能合集

> 🛒 Also listed on Agensi (free): [Antigravity Dev Review & Release Gates](https://www.agensi.io/skills/antigravity-dev-review-release-gates)


Reusable AI agent skills for **phased development, adversarial code review, and release preflight safety gates** — battle-tested in multi-agent workflows (Antigravity + Codex + independent reviewers).

可复用的 AI Agent 技能合集：**分阶段开发、黑脸对抗审查、发版前安全收口**，来自多 Agent 协作实战沉淀。

## Skills 速查表

| Skill | 核心作用 / What it does | 触发时机 / When to use |
| :--- | :--- | :--- |
| [dev-review-gate](skills/dev-review-gate/SKILL.md) 分阶段开发与黑脸审查门禁 | 锁定只读边界、原子化分阶段执行、独立 P0/P1/P2 分级审查、真机测试核验后才允许 `STATUS: PASS`，防范围蔓延与假绿。Phased development with adversarial severity-graded (P0/P1/P2) review gates. | 非平凡功能、重构、修 Bug、架构变更前；多 Agent 协作分工时；合并分支或宣布完成前。 |
| [release-preflight-guard](skills/release-preflight-guard/SKILL.md) 发版防呆与安全收口门禁 | 发版前审计密钥泄露、CI 状态、SHA-256 校验、未签名二进制提示、第三方协议与真机冒烟，诚实标注验证边界。Pre-release security, privacy, and honest-verification gate. | 打版本 Tag、打包安装包、发布 GitHub Release 之前；发版分支合并后的收口核对。 |

## 安装 / Installation

### 方式 1（推荐，支持 `git pull` 一键同步）

```bash
git clone https://github.com/huangciallo67-dotcom/antigravity-skills.git ~/antigravity-skills
```

在 `~/.gemini/config/skills.json` 中配置：

```json
{"entries": [{"path": "~/antigravity-skills/skills"}]}
```

之后在 `~/antigravity-skills` 目录 `git pull` 即可同步更新。

### 方式 2（直接复制）

将 `skills/dev-review-gate` 和 `skills/release-preflight-guard` 复制到全局 `~/.gemini/config/skills/` 或项目 `.agents/skills/` 目录即可。

Copy `skills/dev-review-gate` and `skills/release-preflight-guard` into your global `~/.gemini/config/skills/` or a project's `.agents/skills/`.

## License

[MIT](LICENSE)
