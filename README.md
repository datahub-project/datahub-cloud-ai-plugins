<img src="assets/logo-square.svg" alt="DataHub" width="56" align="left" hspace="12" vspace="4">

# DataHub Cloud — AI Plugins

Connects Claude, Codex and other agents to your [DataHub Cloud](https://datahub.com)
instance via the DataHub MCP server — catalog search, lineage exploration, data
quality, and SQL grounded in real metadata.

One plugin, three manifests: the same tree installs into Claude Code, Codex, and
any client implementing [Agent Plugins 1.0.0](https://agent-plugins.org/specification),
and one `skills/` directory serves all three.

## Installation

```bash
npx skills add datahub-project/datahub-cloud-ai-plugins
```

Or search for **datahub-cloud** in the Claude marketplace.

Codex reads the root `plugin.json`, including `extensions.com.openai.interface`;
older Codex hosts use `.codex-plugin/plugin.json`. Other Agent Plugins clients
read the root `plugin.json` and `mcp.json`.

To install this checkout as a local Codex marketplace, run:

```bash
codex plugin marketplace add /absolute/path/to/datahub-cloud-ai-plugins
codex plugin add datahub-cloud@datahub-cloud-ai-plugins
```

## Authentication

Sign in with your DataHub Cloud account through OAuth. You don't need a token
or environment variables. DataHub controls which tools and data you can access.

**Claude Code** asks for a **DataHub MCP URL** when you enable the plugin.
Enter your tenant's HTTPS URL ending in `/mcp`, such as
`https://your-company.acryl.io/mcp` or `https://your-company.datahub.com/mcp`.
This skips the gateway's tenant picker. If your organization uses the shared
gateway, enter `https://mcp.datahub.com/mcp`. Open `/mcp` to sign in and
`/config` to change the URL later.

**Claude chat and Cowork** use the DataHub connector. On Team and Enterprise
plans, an owner adds the connector for the organization. Each member then
connects their DataHub account. The plugin provides the setup skill.

Other clients continue to connect through `https://mcp.datahub.com/mcp`.
The gateway supports OAuth 2.0 with dynamic client registration. Before sign-in,
a `401` response is expected. Its `WWW-Authenticate` header points the client
to the protected resource metadata (RFC 9728).

## Skills

| Skill | Description |
|---|---|
| `datahub-setup` | Verify and troubleshoot the connection |

Search, lineage, data-quality and SQL procedures come from the DataHub MCP server
itself: its `list_datahub_skills` tool lists the skills your DataHub serves and
returns any of them on request. They change with the server's tools, so this
plugin does not ship its own copies. Which skills you get depends on your DataHub
version: older releases serve older skills, and some have no `list_datahub_skills`
at all. The data-quality skill is served only where your DataHub has
`DATA_QUALITY_TOOLS_ENABLED` on.

`datahub-setup` is the public base template skill — deliberately basic, and
equivalent to what is already published in
[datahub-project/datahub-skills](https://github.com/datahub-project/datahub-skills).

Skills are both model-invoked and user-invocable, so natural language reaches
them and so does an explicit call:

```
/datahub-cloud:datahub-setup Test my DataHub Cloud connection
```

The `datahub-cloud:` prefix is optional where the name does not collide, so
`/datahub-setup` usually works too.

There is no `commands/` directory. Every skill is user-invocable by default, so a
command would have been a one-line wrapper over a skill you can already call — and
commands are not a component type in Agent Plugins 1.0.0, so dropping them means
all three clients see one identical surface.

Natural language works too. These questions go to the MCP tools and the server's skills:

> "Who owns the customer_dim table?"
> "What would break if we deleted the orders dataset?"
> "Is the revenue_metrics table up to date?"

## MCP tools

| Tool | Used for |
|---|---|
| `search`, `get_entities`, `list_schema_fields` | Discovery and entity reads |
| `get_lineage`, `get_lineage_paths_between` | Table- and column-level lineage |
| `find_sql_context`, `get_dataset_queries`, `draft_sql_for_tables` | Grounded SQL |
| `search_documents`, `grep_documents` | Curated catalog documents |
| `get_me` | Authenticated identity, for connection checks |
| `list_lifecycle_stages` | Lifecycle and governance context |

Metadata writes — tags, glossary terms, owners, domains, descriptions — are
available when your account has permission. The exact set depends on your DataHub
version; run `/mcp` to see what resolved.

One filter gotcha, documented in the `search` tool's filter docs: `tag`, `domain`,
`glossary_term`, `owner` and `container` filters take **full URNs**
(`urn:li:tag:PII`), not display names. A display name returns zero results
silently rather than erroring, so resolve the name to a URN first.
`entity_type`, `platform` and `env` take plain values.

## Manifests

One plugin, described to three clients:

| Manifest | Read by | MCP config |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | Claude Code | `.mcp.json` |
| `.codex-plugin/plugin.json` | Codex | `.codex-plugin/mcp.json` |
| `plugin.json` | Agent Plugins 1.0.0 clients | `mcp.json` |

They repeat the same identity — name, version, description, author, license,
keywords — so **change one and change all three**. OpenAI reads presentation and
legal URLs from `extensions.com.openai.interface` in the portable root manifest;
the `.codex-plugin/plugin.json` interface is a compatibility fallback. Keep those
two interface blocks in sync. Claude Code's `metadata` block is free-form and it
does not read it.

Claude Code reads `${user_config.datahub_mcp_url}` from `.mcp.json`.
Keep the setting required and omit its default so that
[chat and Cowork skip the bundled server](https://claude.com/docs/plugins/platform-support)
and use the connector. The two gateway configs retain their existing transport
labels, `http` in `.codex-plugin/mcp.json` and `streamable-http` in `mcp.json`.

Two things worth knowing when editing by hand:

- **Check the connection with `/mcp`.** Manifest validation can't verify that
  the tenant URL is reachable or that sign-in works.
- **The primary icon must stay 1:1.** Anthropic's MCP Directory submission
  requires a square SVG; `assets/logo-square.svg` is the square one and
  `assets/logo.svg` is the wide original.

Before opening a PR:

```bash
claude plugin validate . --strict
```

## Related

- [datahub-skills](https://github.com/datahub-project/datahub-skills) — developer
  skills for building DataHub connectors, reviewing connector PRs, and writing
  ingestion code
- [DataHub documentation](https://docs.datahub.com)

## Portable ZIP and releases

Download `datahub-cloud-portable-<version>.zip` from
[GitHub Releases](https://github.com/datahub-project/datahub-cloud-ai-plugins/releases).
Each ZIP contains a `datahub-cloud/` directory with the portable `plugin.json`
and `mcp.json`, Claude and Codex manifests, local marketplace metadata, skills,
and logo assets.
Extract the ZIP and use that directory with your client's local plugin installer.
Evaluation fixtures and local development files are excluded.

To build locally with Python 3.10 or newer:

```bash
python3 scripts/package.py
```

The build writes the ZIP and a `.zip.sha256` checksum to `dist/`. To verify a
download on macOS, run `shasum -a 256 -c <zip-filename>.sha256` in the download
directory; on Linux, use `sha256sum --check <zip-filename>.sha256`.

Before releasing, run the same checks used by CI:

```bash
python3 -m pip install -r requirements-dev.txt
ruff format --check scripts tests
ruff check scripts tests
python3 -m unittest discover -s tests -v
python3 scripts/package.py
```

To publish a new version:

1. Update `version` in `plugin.json`, `.claude-plugin/plugin.json`, and
   `.codex-plugin/plugin.json` to the same semantic version. Commit and merge
   those changes to `main` after the checks pass.
2. As a repository administrator, tag the merged commit and push the tag
   (replace `1.0.1` with your version):

   ```bash
   git switch main
   git pull --ff-only
   git tag -a v1.0.1 -m "DataHub Cloud 1.0.1"
   git push origin v1.0.1
   ```

3. The **Portable plugin release** workflow checks that the tagged commit is
   reachable from the current `main` branch, validates the version, builds the ZIP,
   and publishes a GitHub Release with the ZIP, checksum, and generated release
   notes. Tags such as `v1.1.0-rc.1` create prereleases. A tag/version mismatch
   fails before publication; existing releases are never overwritten.

Pull requests and pushes to `main` run the same packaging checks and retain the
ZIP as a workflow artifact. You can also run the workflow manually to build an
artifact without publishing a release. Publication uses the workflow's
`GITHUB_TOKEN` with `contents: write`; no separate release token is needed.

The repository's release-tag ruleset restricts creation and updates of `v*`
tags to repository administrators. This GitHub-side protection matters because
the workflow itself comes from the tagged commit. The ancestry check rejects
accidental tags on unmerged commits; the ruleset controls who can trigger a
release or change its workflow through a tag.

The ruleset configuration is recorded in `.github/release-tag-ruleset.json`.
It must be configured separately in GitHub; committing the file does not activate
the policy. For a new repository, an administrator can apply it with:

```bash
gh api --method POST repos/OWNER/REPO/rulesets \
  --input .github/release-tag-ruleset.json
```

Inspect existing rulesets before applying this configuration to avoid creating
duplicates. Ordinary PRs and manual artifact builds do not require a release tag
or a commit on `main`.

## License

Apache-2.0. The DataHub mark is a trademark — see
[assets-NOTICE.md](assets-NOTICE.md).
