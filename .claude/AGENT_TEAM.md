# Agent Team 使用说明

本仓库已配置好 Claude Code 的 **agent teams**（实验功能，默认关闭）。

## 1. 开关已经打开

`.claude/settings.json` 里：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

项目级 settings 优先级高于用户级，所以在这个目录里启动 `claude` 就自动生效，
不需要每次 export 环境变量。想临时关掉就把值改成 `"0"`（保存后当前会话即时生效）。

## 2. 必须是本地交互式会话

agent teams 只在**本地终端的交互式 `claude` 会话**里能 spawn teammate。
用 `-p` 的 headless 模式、Agent SDK、以及 Claude Code on the web / 云端会话
都不会真正开出 teammate（被命名的 subagent 会退化成普通 subagent）。

所以：

```bash
git pull
cd pte-study
claude
```

## 3. 四个预设角色（按文件切分，避免互相覆盖）

teammate 之间**不做 worktree 隔离**，两个 agent 改同一个文件就会互相覆盖。
所以角色是按文件所有权划分的：

| 角色 | 拥有的文件 | 负责 |
| --- | --- | --- |
| `app-ui` | `index.html`, `app.js` | 练习模式、评分/SRS、TTS、计时器、样式 |
| `bank-data` | `bank.js`, `tools/` | 题库内容、type_specs、contrib_matrix、schema |
| `pwa-shell` | `sw.js`, `manifest.json`, icons | 离线缓存、cache 版本、安装/图标 |
| `qa-reviewer` | 只读 | 审查 diff：数据兼容、XSS、计时器泄漏、离线回归 |

定义在 `.claude/agents/*.md`，改文件即时生效（新建目录才需要重启）。

## 4. 怎么开一个 team

直接用自然语言说，并且**点名 agent 类型**，lead 会按定义去 spawn：

```
用 agent team 做这件事：spawn 三个 teammate —
一个用 app-ui 类型，加一个 Write from Dictation 练习视图；
一个用 bank-data 类型，往题库补 20 道 write_from_dictation 题；
一个用 qa-reviewer 类型，等前两个做完后审查 diff。
做完汇总给我。
```

有用的追加指令：

- `Use Sonnet for each teammate.` —— 指定 teammate 模型
  （teammate 默认不跟随 lead 的 `/model`，也可以在 `/config` 里设
  **Default teammate model** 为 **Default (leader's model)**）
- `Require plan approval before they make any changes.` —— 先出方案，lead 批准后才动手
- `Wait for your teammates to complete their tasks before proceeding.` —— 防止 lead 自己抢着写
- `Ask the qa-reviewer teammate to shut down` —— 让某个 teammate 优雅退出

## 5. 会话里的操作

- teammate 列在输入框下方的 agent panel：`↑`/`↓` 选中，`Enter` 进去看它的
  transcript 并直接给它发消息，`Esc` 打断它当前这轮，`x` 停掉它
- `Ctrl+T` 切换共享任务列表
- `/tasks` 查看后台任务；空闲的 teammate 行会在全员空闲 30 秒后收起，
  下一轮活动时自动回来（收起 ≠ 停止）
- teammate 的权限弹窗会冒泡到 lead 会话，在 lead 这边批准

## 6. 注意事项

- **成本**：每个 teammate 是独立 Claude 实例、独立上下文，token 消耗随人数线性增长。
  常规小改动用单会话或 subagent 更划算；3–5 个 teammate 是大多数场景的合适规模。
- **不要手改** `~/.claude/teams/{team-name}/config.json`，那是运行时状态，会被覆盖。
- **已知限制**：`/resume`、`/rewind` 不恢复 in-process teammate；teammate 不能再开
  teammate；lead 不可转移；teammate 偶尔会忘记把任务标成 completed，卡住依赖任务。
- 一旦启用 agent teams，**Claude 自己给 subagent 命名时也会开成 teammate**。
  如果你只想要普通 subagent，把开关设回 `"0"`。

## 7. 什么时候不该用 team

- 顺序依赖强、要反复来回改同一个文件 → 单会话
- 只是"帮我查一下 / 搜一下"这种一次性调研 → subagent
- 全仓库级审计、几百个文件的迁移 → dynamic workflow（`/workflows`）

参考文档：<https://code.claude.com/docs/en/agent-teams>
