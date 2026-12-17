# ast-grep Skill

[English](README.md) · **简体中文**

让 Agent 用 [ast-grep](https://ast-grep.github.io/) 按语法结构查找代码、预览改写。你可以指定调用的实参数量、查找特定 JSX 元素，或在迁移 API 前检查哪些代码会受影响。

本 Skill 遵循 [Agent Skills 规范](https://agentskills.io/specification)，已在多种运行时测试，实际兼容性因 Agent 而异。

## 安装

1. [安装 ast-grep CLI](https://ast-grep.github.io/guide/quick-start.html)，确保 Agent 能调用 `ast-grep`。
2. 将 [`skills/ast-grep`](skills/ast-grep) 目录复制或链接到运行时的技能目录，保留文件夹名 `ast-grep`。
3. 重新加载技能或开启新会话。

如果运行时会扫描 `~/.agents/skills/`，可以在 macOS 或 Linux 上用以下命令链接本地仓库。

```sh
git clone https://github.com/Zeno2019/ast-grep-skill.git
cd ast-grep-skill
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/ast-grep" "$HOME/.agents/skills/"
```

后续在仓库中运行 `git pull --ff-only` 即可更新。若已有链接指向旧目录 `skill/`，请将目标改为 `skills/ast-grep/`。

## 按调用结构查找代码

> 找出 `src/` 下所有直接调用 `api.send` 且恰好有两个实参的位置，列出文件名和起始行号。

```ts
api.send("ready", build(x, y))
api.send(
  "saved",
  { id, title },
)
api.send("retry")
other.api.send("ready", data)
// api.send("ready", data)
```

只有前两处匹配。第一处的 `build(x, y)` 整体算一个实参，第二处的换行不影响匹配。其余三行分别只有一个实参、使用了不同的接收者，或位于注释中。

在项目根目录执行以下命令，可以直接验证这次检索。

```sh
ast-grep run -l ts -p 'api.send($A, $B)' src/
```

## 预览改写

> 预览将 TypeScript 里的 `api.send` 改为 `api.publish`，列出涉及的文件和替换内容，不要写入。

核对匹配结果后再应用改动。如果存在同名声明，可以用语言服务器确认每处调用实际指向哪个声明。

更多匹配示例见 [SKILL.md](skills/ast-grep/SKILL.md)，可用的解析器见 [ast-grep 语言参考](https://ast-grep.github.io/reference/languages.html)。

## 致谢与许可

本项目受 [code-yeongyu/ast-grep-skill](https://github.com/code-yeongyu/ast-grep-skill) 启发，采用 [MIT 许可证](LICENSE)。
