# Okanga Trial

Trial downloads for **Okanga MCP** — a token-optimized code analysis server for Claude Code, Codex, and other MCP-compatible agents. Supports Swift, Python, TypeScript/JavaScript, and C#/.NET.

> Source code lives in a separate private repository. This repo only holds trial release artifacts.

## Download & Install

1. Go to the [**Releases**](https://github.com/jlruddy/okanga-trial/releases) tab and download the latest `okanga-trial-YYYYMMDD.tar.gz`
2. Extract and run the installer:

   ```zsh
   tar xzf okanga-trial-*.tar.gz
   cd okanga-trial-*
   ./install.sh
   ```

3. Restart Claude Code or Codex CLI to pick up the new MCP server.
4. In a project, ask the agent to run `scan_project` to confirm Okanga is active.

## Requirements

- macOS (Apple Silicon or Intel)
- Python 3.12 — the installer will auto-install via Homebrew if missing
- Claude Code, Codex CLI, or another MCP-compatible agent

## Trial Constraints

Trial builds expire 30 days from the build date (shown in each release's notes). When a build expires, download a newer release.

## Uninstall

```zsh
~/.okanga/uninstall.sh
```

## Support

For trial extensions or issues, contact the Okanga team.
