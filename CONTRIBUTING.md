# Contributing to AIChatLog

English | [简体中文](CONTRIBUTING.zh-CN.md)

Thanks for your interest in contributing! AIChatLog is in active early development and welcomes contributions.

## Repository Structure

AIChatLog is split across multiple repositories:

| Repository | Language | What to Contribute |
|-----------|----------|-------------------|
| [aichatlog-server](https://github.com/aichatlog/aichatlog-server) | Go | Output adapters, LLM adapters, API features |
| [aichatlog-plugin-cc](https://github.com/aichatlog/aichatlog-plugin-cc) | Python | Plugin features, new AI tool integrations |
| [aichatlog-protocol](https://github.com/aichatlog/aichatlog-protocol) | JSON Schema | Schema changes, new fields |
| [aichatlog-docs](https://github.com/aichatlog/aichatlog-docs) | Markdown | Documentation improvements |

Each repo has its own `CONTRIBUTING.md` with repo-specific setup and conventions.

## Cross-Repo Changes

When a change spans multiple repos (e.g., adding a new protocol field):

1. Update the schema in `aichatlog-protocol`
2. Update storage and API in `aichatlog-server`
3. Update serialization in `aichatlog-plugin-cc`
4. Each repo has its own git history — commit and PR to each independently

## Quick Start

```bash
# Server
git clone https://github.com/aichatlog/aichatlog-server.git
cd aichatlog-server
CGO_CFLAGS="-DSQLITE_ENABLE_FTS5" go build -o aichatlog-server ./cmd/server

# Plugin
git clone https://github.com/aichatlog/aichatlog-plugin-cc.git
cd aichatlog-plugin-cc
pip install -e .
```

## Naming Conventions

For external repos/packages:

```text
aichatlog-plugin-{source}     # Input plugins (e.g. aichatlog-plugin-chatgpt)
aichatlog-adapter-{dest}      # Output adapters (e.g. aichatlog-adapter-notion)
aichatlog-template-{use-case} # Note templates
```

## License

AGPL-3.0 — see [LICENSE](LICENSE).
