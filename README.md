# Session Bootstrap

Claude Code 启动时自动执行，输出项目环境快照。

## 安装

```bash
claude plugins install wxc421/session-bootstrap
```

## 效果

打开 Claude Code 后自动输出：

```
📍 openim-sdk-core | 🌿 main | Go 1.22
请说任务
```

## 依赖

- CodeGraph CLI（可选，未安装则跳过）
- Git

## 配合 CLAUDE.md

在 `~/.claude/CLAUDE.md` 中加入：

```markdown
⛔ 新 session 第一件事：立即执行 session-bootstrap skill
```
