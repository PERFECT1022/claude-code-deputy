# cc-deputy

Run **Claude Code** headlessly as a disposable "deputy": one command, a whitelisted directory, a git-clean guard, archived artifacts, a real diff, and machine-readable verification.

```
cc-deputy --dir ~/code/my-repo --task "add a docstring to every public function in src/" \
          --mode edit --verify "pytest -q"
```

## Why

`claude -p` is great for one-shot tasks, but in practice you keep re-typing the same safety rails:

- restrict **which directories** the agent may touch;
- decide **which tools** it gets (`--allowedTools`), because without it `-p` only prints a plan;
- refuse to run on a **dirty worktree**, otherwise you cannot tell what it changed and cannot roll back;
- **archive** the prompt, the JSON result, the diff and the logs somewhere you can find later;
- **verify** the result yourself instead of trusting the agent's summary.

`cc-deputy` encodes exactly those rails in one small Bash script with no dependencies beyond `claude`, `git`, `python3` and `bash`.

## How it works

| Mode | Tools | Typical use |
|---|---|---|
| `read` | `Read,Grep,Glob` | analysis, review, "where is X implemented" |
| `edit` (default) | `Read,Edit,Write` | refactors and fixes, no shell |
| `full` | `Read,Edit,Write,Bash` | anything that must run tests or builds |

Flow:

1. resolve and validate `--dir` against the allowed roots (`--roots` or `$CC_DEPUTY_ROOTS`, default `$HOME`);
2. in write modes require a git repo with a clean tree (`--allow-dirty` overrides);
3. run `claude -p ... --output-format json --max-turns N` under `timeout`;
4. archive `prompt.txt`, `result.json`, `parse.txt`, `diff.patch`, `status.txt`, `check.log`, `summary.txt`;
5. run syntax checks on touched files (`py_compile`, `bash -n`, `json.tool`);
6. optionally run `--verify "<cmd>"` and report its exit code (`VERIFY_PASS` / `VERIFY_FAIL`);
7. print the exact rollback command.

## Install

```bash
git clone https://github.com/PERFECT1022/claude-code-deputy.git
install -m 755 claude-code-deputy/cc-deputy ~/.local/bin/cc-deputy
```

Requires [Claude Code](https://code.claude.com/docs/en/cli-reference) on `PATH` and an authenticated session (`claude` once, or `ANTHROPIC_API_KEY`). Works with any Anthropic-compatible gateway, e.g. `ANTHROPIC_BASE_URL=http://127.0.0.1:3425` in `~/.claude/settings.json`.

## Options

```
--dir <repo>          working directory (must be inside the allowed roots)
--task "<text>"       the task, passed to claude -p
--mode read|edit|full tool set, see table above
--max-turns N         agentic loop cap (default 20)
--timeout S           wall-clock cap (default 600)
--tag NAME            label for the artifact directory
--verify "CMD"        verification command; its exit code wins
--allow-dirty         allow a dirty worktree
--roots "A:B:C"       colon-separated allowed roots (default $HOME)
```

Artifacts land in `${CC_DEPUTY_HOME:-~/.cache/cc-deputy}/<timestamp>-<tag>/`.

## The one rule that matters

**Do not trust the agent's self-report.** In `edit` mode the agent has no shell, yet it will happily write "ran the tests, all green". Verified: it cannot run anything there. Either use `--mode full`, or rely on `--verify` — and read `verify_rc` in `check.log`, not the prose.

Same for "done": the deliverable is the diff plus a passing verification command, not a paragraph of claims.

## Example session

```console
$ cc-deputy --dir ~/code/demo --task "average([]) must return 0" --mode edit --verify "python3 test_calc.py"
dir=/home/me/code/demo mode=edit base=17614d1 out=/home/me/.cache/cc-deputy/20261214-101402-demo
rc=0 elapsed=21s
is_error= False
num_turns= 6
--- result ---
Fixed calc.py: empty list now returns 0 ...
== changed files ==
 M calc.py
== diffstat ==
 calc.py | 4 +++-
== verify: python3 test_calc.py ==
ALL_OK
verify_rc=0
VERIFY_PASS
rollback: git -C /home/me/code/demo checkout -- .   (base 17614d1)
```

## Scope

This is a thin wrapper, not a sandbox. `--mode full` gives the agent a shell with your user's permissions: use it on repos you can afford to roll back, keep `rm`/`docker`/`systemctl` out of the loop, and review the archived diff before merging.

## License

MIT — see [LICENSE](LICENSE).
