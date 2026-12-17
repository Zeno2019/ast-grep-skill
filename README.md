# ast-grep Skill

**English** · [简体中文](README.zh-CN.md)

Search code by syntax and preview rewrites with [ast-grep](https://ast-grep.github.io/). Ask your agent to find calls with a specific argument count, match JSX elements, or review an API migration before editing files.

This skill follows the [Agent Skills specification](https://agentskills.io/specification) and has been tested across multiple runtimes. Compatibility may vary by agent.

## Install

1. [Install the ast-grep CLI](https://ast-grep.github.io/guide/quick-start.html) and make sure your agent can run `ast-grep`.
2. Copy or link the [`skills/ast-grep`](skills/ast-grep) directory into your runtime’s skills directory, keeping the folder name `ast-grep`.
3. Reload skills or start a new session.

For runtimes that scan `~/.agents/skills/`, you can link a local checkout on macOS or Linux.

```sh
git clone https://github.com/Zeno2019/ast-grep-skill.git
cd ast-grep-skill
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/ast-grep" "$HOME/.agents/skills/"
```

Run `git pull --ff-only` in the checkout to update the linked skill. If you previously linked `skill/`, point that link to `skills/ast-grep/`.

## Find a call by its shape

> Find direct calls to `api.send` with exactly two arguments in `src/`. List the files and starting lines.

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

Only the first two calls match. The nested `build(x, y)` is one argument, and line breaks don’t change the call. The other examples have one argument, use a different receiver, or appear in a comment.

Run the same search from your project root.

```sh
ast-grep run -l ts -p 'api.send($A, $B)' src/
```

## Preview a rewrite

> Preview renaming `api.send` to `api.publish` in TypeScript. Show the affected files and proposed replacements without writing changes.

Review the matches before applying a rewrite. If multiple declarations share the same name, use a language server to check which one each call refers to.

See [SKILL.md](skills/ast-grep/SKILL.md) for more patterns and the [ast-grep language reference](https://ast-grep.github.io/reference/languages.html) for available parsers.

## Credits and license

Inspired by [code-yeongyu/ast-grep-skill](https://github.com/code-yeongyu/ast-grep-skill). Licensed under [MIT](LICENSE).
