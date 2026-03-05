---
name: mdtolink
description: |
  Publish markdown files to shareable URLs with one command using MDtoLink.
  Use this skill when the user wants to: publish a markdown file to a URL,
  share a document via a link, create a shareable URL from markdown content,
  use the mdtolink CLI or MCP server, manage published documents, set up
  custom domains, or integrate markdown publishing into AI agent workflows.
  Triggers: "mdtolink", "publish markdown", "share markdown", "markdown to link",
  "shareable URL", "publish this file", "mdtl", "markdown publishing".
---

# MDtoLink

Publish markdown files to shareable URLs with one command. No deploy pipeline, no static site generator, no config.

## Installation

```bash
# Install globally
npm install -g mdtolink

# Or run directly
npx mdtolink <file>
```

Binary names: `mdtolink` and `mdtl` (shorthand).

## Quick Start

```bash
mdtolink login              # Authenticate (opens browser)
mdtolink publish README.md  # Publish and get a shareable URL
mdtl README.md              # Shorthand — same thing
```

Re-publishing the same file updates it in place. The URL never changes (idempotent).

## Authentication

```bash
mdtolink login    # Device code flow — opens browser for approval
mdtolink logout   # Clear stored token
```

Token stored at `~/.config/mdtolink/token.json`. The CLI uses device authorization: it generates a code, opens a browser, and polls until the user approves.

For headless/CI environments, set the `MDTOLINK_API_KEY` environment variable instead (API keys have the `mdtolink_` prefix).

## Publishing

```bash
mdtolink publish <file>
mdtl <file>                     # Shorthand
mdtl publish notes.md --slug meeting-notes --title "Meeting Notes"
```

**Options:**
- `--slug <slug>` — Custom URL slug (Pro+ only, lowercase alphanumeric and hyphens)
- `--title <title>` — Custom title (defaults to filename)
- `--private` / `--draft` — Publish as private (Pro+ only)

**URL formats by plan:**
- Free: `https://app.mdtolink.com/d/<nanoid>` (auto-generated, expires in 7 days)
- Pro+: `https://app.mdtolink.com/@username/slug` (custom slug, never expires)
- Publisher: Custom domain support (e.g., `https://docs.example.com/slug`)

**How it works:**
1. Content validated (max 1MB)
2. Plan limits checked (document count, feature access)
3. Slug generated (nanoid for free, user-scoped for Pro+)
4. Metadata stored in PostgreSQL, content stored in Cloudflare R2
5. URL returned — same URL on re-publish

## Managing Documents

### List documents

```bash
mdtolink list
mdtl ls --limit 10 --offset 0
```

### Unpublish a document

```bash
mdtolink unpublish README.md
mdtl rm my-slug
```

Accepts a file path, slug, or interactive selection.

### Handle (username)

```bash
mdtolink handle              # Show current handle
mdtolink handle set alice    # Claim @alice (3-30 chars, alphanumeric + hyphen/underscore)
mdtolink handle remove       # Remove handle
```

Claiming a handle enables pretty URLs: `/@alice/my-doc`

### Custom domains (Publisher plan)

```bash
mdtolink domain list                      # Show all domains
mdtolink domain add docs.example.com      # Add a domain
mdtolink domain verify docs.example.com   # Verify DNS ownership
mdtolink domain remove docs.example.com   # Remove a domain
mdtolink domain default                   # Set default domain
```

Verification requires a CNAME record pointing to MDtoLink's servers.

## Command Aliases

| Command | Aliases |
|---------|---------|
| `publish` | `p`, `pub`, or just pass a file as the first argument |
| `unpublish` | `rm`, `remove`, `delete` |
| `list` | `ls`, `l` |
| `login` | `auth`, `signin` |
| `logout` | `signout` |
| `handle` | `h` |
| `domain` | `dom` |

## MCP Server (AI Agent Integration)

MDtoLink ships an MCP server so AI coding agents can publish, update, and manage documents directly.

### Setup

**Claude Code:**
```bash
claude mcp add mdtolink -- npx mdtolink-mcp@latest
```

**Cursor / Windsurf / Cline** — add to MCP config:
```json
{
  "mcpServers": {
    "mdtolink": {
      "command": "npx",
      "args": ["mdtolink-mcp@latest"]
    }
  }
}
```

### MCP Tools

| Tool | Description |
|------|-------------|
| `publish` | Publish markdown content or update an existing document by ID |
| `list_documents` | List published documents with metadata and pagination |
| `get_document` | Get a document's full content by ID |
| `unpublish` | Delete a published document by ID |

### MCP Publish Schema

```
content: string (required) — Markdown content to publish
title: string (optional) — Document title, max 200 chars
slug: string (optional) — Custom URL slug (Pro+, lowercase alphanumeric and hyphens)
documentId: string (optional) — Existing document ID to update instead of creating new
```

When `documentId` is provided, the tool updates the existing document. Otherwise it creates a new one.

### MCP Auth

The MCP server reads auth from (in order):
1. `~/.config/mdtolink/token.json` (from `mdtolink login`)
2. `MDTOLINK_API_KEY` environment variable

Use the MCP server for AI-driven workflows instead of shelling out to the CLI.

## Web App

The web app at `https://app.mdtolink.com` provides:

- **Dashboard** — View all documents with slug, title, status, view count, and timestamps
- **Editor** (`/new`) — Markdown editor with live preview, publish directly from browser
- **Account Settings** — Manage handle, subscription, custom domains, API keys, and device sessions
- **Plans** (`/dashboard/plans`) — Upgrade between Free, Pro, and Publisher with monthly/annual billing
- **Public Document Views** — Rendered markdown with syntax highlighting, light/dark mode, share button

## Plan Tiers

| Feature | Free | Pro ($6/mo) | Publisher ($18/mo) |
|---------|------|-------------|-------------------|
| Documents | 5 | Unlimited | Unlimited |
| Link expiry | 7 days | Never | Never |
| Custom slugs | No | Yes | Yes |
| Private documents | No | Yes | Yes |
| Custom domains | No | No | Yes |
| Branding removal | No | Yes | Yes |
| API access | No | Yes | Yes |

Annual billing saves 50% (6 months free).

## Local Config

MDtoLink stores configuration at `~/.config/mdtolink/`:

| File | Purpose |
|------|---------|
| `token.json` | Auth token from `mdtolink login` |
| `documents.json` | Mapping of local file paths to published document IDs |
| `defaults.json` | User preferences (default domain) |

## Error Handling

| Code | Meaning | Fix |
|------|---------|-----|
| 401 | Session expired | Run `mdtolink login` |
| 403 | Plan limit exceeded | Upgrade at https://mdtolink.com/pricing |
| 404 | Document not found | Will offer to re-create |
| 400 | Slug already taken | Choose a different slug |

Empty files are rejected.

## Best Practices

- Publish from the project root so file paths in the local document map are stable
- Use `--slug` for human-readable URLs on Pro+ plans
- Re-publish the same file to update content without changing the URL
- Use the MCP server for AI-driven workflows instead of shelling out to the CLI
- Set `MDTOLINK_API_KEY` in CI/CD for headless publishing
- Claim a handle early for branded URLs (`/@you/doc-name`)
