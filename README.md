# ast-grep skill for Codex and Pi

**English** · [简体中文](README.zh-CN.md)

Find calls by their shape, even when arguments span lines or contain other calls. This [single-file skill](skill/SKILL.md) guides Codex and Pi through structural searches and rewrite previews using the [ast-grep CLI](https://ast-grep.github.io/). It ships no wrapper or background service.

## Example

> Find every direct `api.send` call with exactly two arguments in `src/`. Report file names and starting lines. Leave the files unchanged.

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

The first two calls match. The nested call counts as one argument. The remaining lines have a different argument count, a different receiver, or a comment.

Try the same query in a terminal from your project root.

```sh
ast-grep run -l ts -p 'api.send($A, $B)' src/
```

For TSX files, run it again with `-l tsx`. The skill also includes Python (`py`) and C# (`cs`) examples. These [built-in languages](https://ast-grep.github.io/reference/languages.html) need no project configuration.

## Install

Install the [ast-grep CLI](https://ast-grep.github.io/guide/quick-start.html) and check `ast-grep --version`. The examples were tested with 0.51.3.

On macOS or Linux, link the skill into the user directory shared by Codex and Pi. Skip this step if you already have an `ast-grep` skill in another discovery path.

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

Keep the checkout in place. To update, run `git pull --ff-only` from that checkout. For a manual installation, copy [skill/SKILL.md](skill/SKILL.md) to `~/.agents/skills/ast-grep/SKILL.md` instead.

## Use it

Start a new session, or run `/reload` in Pi. Agents can select the skill automatically. To request it explicitly, use one of these prompts.

| Agent | Prompt |
| --- | --- |
| Codex | `$ast-grep Find self-closing Button elements in src/.` |
| Pi | `/skill:ast-grep Find calls to Debug.Log with one argument in Assets/.` |

For a migration, ask for a preview first. For example, “Preview renaming `api.send` to `api.publish` in TypeScript. Show affected files and replacements without writing changes.” Review the matches before applying edits. Use a language server when you need to confirm which declaration a name refers to.

## Credits and license

Inspired by [code-yeongyu/ast-grep-skill](https://github.com/code-yeongyu/ast-grep-skill). This independent skill uses the native CLI directly.

[MIT](LICENSE) © 2026 Zeno2019
