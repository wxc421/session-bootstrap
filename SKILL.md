# Session Bootstrap

新 session 启动自动执行。Navigator 和 Ring 已通过各自的 SessionStart hook 自动加载，本 skill 只负责验证环境 + 输出快照。

## 执行（必须实际调用工具，不得只描述）

### 1. Git 状态
```bash
git branch --show-current
git status -s
git log --oneline -3
```

### 2. 项目类型
检查根目录关键文件：
- `go.mod` → Go 项目，读取 module 名
- `package.json` → Node 项目
- `Cargo.toml` → Rust 项目
- 怎么查：`read_file go.mod | head -1` 即可

### 3. CodeGraph
```bash
codegraph status 2>/dev/null || echo "未索引"
```
已索引就不提，未索引才提示。

## 汇报模板（≤4 行，不要用分割线）

```
📍 {项目名} | 🌿 {分支} | {语言} {版本}
🔍 CodeGraph: {状态} | ⚠️ {未提交文件数}个待提交
请说任务
```

没有未提交文件就省略 ⚠️ 那部分。CodeGraph 已索引也省略，只在未索引时说"CodeGraph: 未索引，运行 codegraph index"。

## 原则

- 本 skill 每次 session 只执行一次
- 必须实际调 terminal/read_file 拿数据，不能编造
- 不需要问用户任何问题，汇报完直接等任务
- 中文输出
- **不要用分割线、不要用表情符号装饰、不要超过 4 行**
