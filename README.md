# wezterm-go-bind

A Go binding for [WezTerm](https://wezfurlong.org/wezterm/).

> Status: **early design stage** — nothing is implemented yet, APIs and scope are subject to change.

## Overview

WezTerm has no first-party Go API. In practice, programs that want to control WezTerm end up calling the `wezterm` CLI directly and parsing its output by hand. This project aims to provide a small, type-safe Go wrapper around that CLI so that tools, scripts, and TUIs can talk to WezTerm without reinventing the same `os/exec` glue.

## Goals

- Wrap `wezterm cli` subcommands (`list`, `spawn`, `split-pane`, `send-text`, `activate-*`, ...) with typed Go functions.
- Provide parsers for human-readable outputs such as `wezterm show-keys` and `wezterm ls-fonts`.
- Keep the library small, dependency-free, and `context.Context`-aware.

## Non-goals (for now)

- Reimplementing the wezterm-mux-server IPC protocol (bincode over Unix socket).
- Generating or validating Lua config files.
- Hiding or abstracting WezTerm concepts beyond what the CLI already exposes.

## Planned shape

Rough sketch, expect it to change:

```go
c, err := wezterm.New()
panes, err := c.CLI().List(ctx)
_ = c.CLI().SendText(ctx, panes[0].PaneID, "echo hi\n", false)

tables, err := c.ShowKeys(ctx)
```

## Status / Roadmap

- [ ] v0.1: `Client`, a few core `cli` subcommands, `show-keys` parser
- [ ] v0.2+: broader `cli` coverage, `ls-fonts`, examples
- [ ] future: native mux-server IPC, event streaming

## License

MIT. See [LICENSE](./LICENSE).

This is an unofficial, third-party project and is not affiliated with WezTerm.
