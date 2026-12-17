# 适用于 Codex 和 Pi 的 ast-grep Skill

[English](README.md) · **简体中文**

按代码结构查找函数调用，支持跨行参数和嵌套调用。这个[单文件 Skill](skill/SKILL.md) 指导 Codex 和 Pi 使用 [ast-grep CLI](https://ast-grep.github.io/) 做结构检索、预览批量改写。无需包装脚本或后台服务。

## 示例

> 找出 `src/` 下所有直接调用 `api.send` 且恰好有两个实参的位置。列出文件名和起始行号，保持文件不变。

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

只有前两处匹配。第一处的嵌套调用整体算作一个实参，第二处的参数跨了多行。其余几行分别因实参数量不符、接收者不同或属于注释而被排除。

在项目根目录执行下面的命令，可以直接验证这次检索。

```sh
ast-grep run -l ts -p 'api.send($A, $B)' src/
```

如果项目里还有 TSX 文件，再用 `-l tsx` 检索一次。Skill 也提供了 Python（`py`）和 C#（`cs`）示例。这四种语言均由 [ast-grep 内置支持](https://ast-grep.github.io/reference/languages.html)，无需额外的项目配置。

## 安装

先[安装 ast-grep CLI](https://ast-grep.github.io/guide/quick-start.html)，用 `ast-grep --version` 确认能正常运行。示例已在 0.51.3 上验证。

在 macOS 或 Linux 上，可将 Skill 链接到 Codex 和 Pi 共享的用户目录。如果其他扫描路径中已安装同名 Skill，请跳过这一步，以免重复加载。

```sh
git clone https://github.com/Zeno2019/ast-grep-skill.git
cd ast-grep-skill
mkdir -p "$HOME/.agents/skills"
target="$HOME/.agents/skills/ast-grep"
if [ -e "$target" ] || [ -L "$target" ]; then
  printf 'Already exists, left unchanged: %s\n' "$target"
else
  ln -s "$PWD/skill" "$target"
fi
```

请保留仓库目录。后续在该目录运行 `git pull --ff-only` 即可更新。也可以选择手动安装，将 [skill/SKILL.md](skill/SKILL.md) 复制到 `~/.agents/skills/ast-grep/SKILL.md`。

## 使用

开启新会话，或在 Pi 中执行 `/reload`。Agent 可以自动选择 Skill，也可以在提示中显式指定。

| Agent | 提示示例 |
| --- | --- |
| Codex | `$ast-grep 找出 src/ 下所有自闭合的 Button 元素。` |
| Pi | `/skill:ast-grep 找出 Assets/ 下只传一个实参的 Debug.Log 调用。` |

批量迁移前建议先看预览。例如，“预览将 TypeScript 里的 `api.send` 改为 `api.publish`，列出涉及的文件和替换内容，不要写入。”核对匹配结果后再应用改动。如果需要确认某个名称实际指向哪一处声明，请使用语言服务器。

## 致谢与许可

本项目受 [code-yeongyu/ast-grep-skill](https://github.com/code-yeongyu/ast-grep-skill) 启发，独立编写，直接使用原生 CLI。

[MIT](LICENSE) © 2026 Zeno2019
