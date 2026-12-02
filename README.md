```text
>>> import caveman
>>> help(caveman)
Help on fork caveman:
```

# caveman

**caveman** is a skill for AI coding agents (Claude Code, Codex, Gemini CLI, Cursor and others) that makes the agent answer in short, clipped sentences while keeping code, commands and error messages exact. This repository is a fork of [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee, copied on 3 July 2026, with no changes of its own <sup>[1]</sup>.

| | |
| --- | --- |
| **Original author** | Julius Brussee |
| **Upstream** | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| **Type** | Agent skill, plugin and slash commands |
| **Requires** | Node.js 18+ for the installer |
| **License** | MIT |

```text
Contents
  1  Example     3  Commands    5  Measured effect
  2  Install     4  Levels      6  References
```

## 1  Example

| Default agent | With caveman |
| --- | --- |
| The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using useMemo to memoize the object. | New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`. |

## 2  Install

The installer finds the agents on your machine and installs for each one. It installs from the upstream repository.

```console
$ curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash
```

```console
PS> irm https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.ps1 | iex
```

Per-agent steps, flags and uninstall are in [INSTALL.md](INSTALL.md). Turn it on with `/caveman`, off by saying "normal mode".

## 3  Commands

| Command | What it does |
| --- | --- |
| `/caveman [lite\|full\|ultra\|wenyan]` | Shorten every reply at the chosen level |
| `/caveman-commit` | Conventional Commit messages, subject aimed at 50 characters (72 max) |
| `/caveman-review` | One-line code review comments |
| `/caveman-stats` | Token usage for the session, read from the session log |
| `/caveman-compress <file>` | Rewrite a memory file such as `CLAUDE.md` in short form |
| `caveman-shrink` | MCP middleware that shortens a server's tool descriptions |
| `cavecrew-*` | Subagents: investigator, builder, reviewer |

## 4  Levels

| Level | Example |
| --- | --- |
| `lite` | Wrap object in `useMemo`. New ref created every render. |
| `full` (default) | New ref each render. Wrap object in `useMemo`. |
| `ultra` | New ref/render. `useMemo` it. |
| `wenyan` | Same content written in classical Chinese |

## 5  Measured effect

From the upstream benchmarks <sup>[2]</sup>:

- Output tokens fell by 65% on average over 10 prompts (range 22 to 87%), against default replies.
- Input tokens are not reduced. The skill adds about 1,000 to 1,500 input tokens per turn.
- On agents that already give short answers, or that bill per request, it can cost more than it saves.

## 6  References

<sub>

1. **^** [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman). Original project, issues and releases.
2. **^** [docs/HONEST-NUMBERS.md](docs/HONEST-NUMBERS.md), [benchmarks/](benchmarks/), [evals/](evals/).

</sub>
