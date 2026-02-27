<p align="center">
  <img src="https://smriti.tech/logo-dark.svg" alt="Smriti" width="180" />
  <br />
  <strong>smriti CLI</strong>
  <br />
  Ask questions. Get answers. From your terminal.
</p>

<p align="center">
  <a href="https://github.com/southguild/smriti-cli/releases/latest"><img src="https://img.shields.io/github/v/release/southguild/smriti-cli?label=version&color=5046e5" alt="Latest Release" /></a>
  <a href="https://github.com/southguild/smriti-cli/releases"><img src="https://img.shields.io/github/downloads/southguild/smriti-cli/total?color=22c55e" alt="Downloads" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-blue" alt="License" /></a>
</p>

---

The **smriti** CLI brings the full power of [Smriti](https://smriti.tech) analytics to your terminal. Ask natural language questions against your data warehouse, manage workspaces and users, define business jargon — and integrate with AI agents via the built-in MCP server.

## Install

### One-line install (macOS & Linux)

```bash
curl -fsSL https://sh.smriti.tech | bash
```

### Homebrew

```bash
brew tap southguild/smriti-cli https://github.com/southguild/smriti-cli
brew install smriti
```

### Scoop (Windows)

```powershell
scoop bucket add smriti https://github.com/southguild/scoop-smriti
scoop install smriti
```

### Manual download

Grab the latest archive for your platform from [Releases](https://github.com/southguild/smriti-cli/releases/latest):

| Platform | Archive |
|----------|---------|
| macOS (Apple Silicon) | `smriti_darwin_arm64.tar.gz` |
| macOS (Intel) | `smriti_darwin_amd64.tar.gz` |
| Linux (x86_64) | `smriti_linux_amd64.tar.gz` |
| Linux (ARM64) | `smriti_linux_arm64.tar.gz` |
| Windows (x86_64) | `smriti_windows_amd64.zip` |

Extract and move to your `PATH`:

```bash
tar -xzf smriti_darwin_arm64.tar.gz
sudo mv smriti /usr/local/bin/
```

## Quick start

```bash
# Authenticate
smriti auth login

# Switch workspace
smriti workspace switch

# Ask a question
smriti chat ask "What were total sales last quarter?"
```

## Commands

```
smriti auth         Authenticate and manage API keys
smriti chat         Ask questions and view analytics results
smriti workspace    Manage workspaces
smriti org          Manage organizations
smriti users        Manage organization members
smriti jargons      Manage business jargon definitions
smriti credits      Check credit balance and usage
smriti invitations  Manage invitation links
smriti config       View and modify CLI configuration
smriti completion   Generate shell completion scripts
smriti mcp          MCP server for AI agent tool access
smriti version      Print version (--check to check for updates)
```

Every command supports `--json` for machine-readable output and `--help` for detailed usage.

## AI agent integration

The CLI includes a built-in [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) server, so AI agents like Claude, Cursor, and Windsurf can query your analytics directly:

```bash
smriti mcp
```

Add to your agent's MCP config:

```json
{
  "mcpServers": {
    "smriti": {
      "command": "smriti",
      "args": ["mcp"]
    }
  }
}
```

## Configuration

```
~/.config/smriti/config.toml    # User config
.smriti.toml                    # Project config (checked into repo)
```

**Precedence:** flags → env vars → project config → user config

| Env var | Description |
|---------|-------------|
| `SMRITI_API_URL` | API endpoint (default: `https://api.smriti.tech`) |
| `SMRITI_WORKSPACE` | Override active workspace |
| `NO_COLOR` | Disable color output |

## Update

```bash
# Check for updates
smriti version --check

# Upgrade
brew upgrade smriti                          # Homebrew
curl -fsSL https://sh.smriti.tech | bash     # Script
scoop update smriti                          # Scoop
```

## Verify checksums

Each release includes a `checksums.txt` signed with SHA256. The install script verifies automatically. For manual verification:

```bash
sha256sum --check checksums.txt
```

## License

Proprietary — free to use. See [LICENSE](LICENSE) for details.

---

<p align="center">
  Built by <a href="https://southguild.tech">SouthGuild</a> · <a href="https://smriti.tech">smriti.tech</a> · <a href="https://github.com/southguild/smriti-cli/issues">Feedback</a>
</p>
