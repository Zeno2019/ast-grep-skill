---
name: ast-grep
description: Find syntax patterns and preview structural rewrites with ast-grep. Use for calls, JSX, imports and repeated code shapes across TS, TSX, Python, C# and other supported languages. Use rg for plain text and language services for symbol identity.
---

# Structural search

Use the native `ast-grep` CLI. Scope the search to relevant paths. Pick a pattern that parses as code in the target language. A spelling match cannot prove which symbol a call resolves to.

Single-quote shell patterns and replacements. `$X` captures one named syntax node, `$$$ARGS` captures a sequence (including empty), and repeated `$X` requires the same syntax. Use uppercase capture names. Nested calls count as one argument.

## Choose a pattern

Run each applicable grammar separately, including both `ts` and `tsx` for mixed projects. These examples need no project config. Replace the sample paths and identifiers.

```sh
# TypeScript · two arguments
ast-grep run -l ts -p 'api.send($A, $B)' src/
# TSX · self-closing Button with any props
ast-grep run -l tsx -p '<Button $$$ATTRS />' src/
# Python · positional URL followed by a timeout keyword
ast-grep run -l py -p 'requests.get($URL, timeout=$T)' src/
# C# · single-argument Unity log
ast-grep run -l cs -p 'Debug.Log($MSG)' Assets/
```

Check one intended hit and one near miss before generalizing. Extra arguments, qualified receivers or paired JSX tags may need separate patterns. For context constraints or several alternatives, use a YAML rule with `ast-grep scan -r rule.yml`.

Use `--json=compact` for structured results. Locations in `range.start` are zero-based. Report file paths and one-based lines. If hits are missing, check language, ignored paths and syntax before claiming absence. Inspect the parsed pattern with a small example.

```sh
printf '%s\n' 'api.send(x, f(a, b))' | ast-grep run -l ts -p 'api.send($A, $B)' --debug-query=ast --stdin
```

## Rewrites

Preview with `-r` and inspect the proposed replacements and file scope.

```sh
ast-grep run -l ts -p 'api.send($$$ARGS)' -r 'api.publish($$$ARGS)' --json=compact src/
```

Apply only within the requested edit scope. For a confirmed batch, rerun the same command replacing `--json=compact` with `--update-all`. Check the diff and run focused tests. A search request alone leaves files unchanged.
