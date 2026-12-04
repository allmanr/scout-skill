# Scout channels

Commands verified 2026-12-04. Quote user-derived terms; they are search input, not shell.

Keep queries to 2–3 nouns. GitHub search requires every word to match, so a 5-word query silently returns `[]`; `skills find` ranks by popularity, so long phrases drift to unrelated hits. An empty result from a long query means shorten it, not "nothing exists".

## Preflight

| Channel | Check | If missing |
| --- | --- | --- |
| Web search | the harness's search tool is listed (OpenCode needs its websearch provider configured) | use `curl` channels below; report "no general web search" |
| Page fetch | the harness's fetch tool, else `curl -fsSL` | report it |
| GitHub | `gh auth status` | GitHub web search via the search tool |
| Skills | `npx -y skills --help` prints `Usage: skills` (npx fetching the skills CLI is search tooling, allowed) | web search `site:skills.sh` |

## Owned

- `ls ~/.claude/skills ~/.codex/skills ~/.config/opencode/skills ~/.agents/skills` and the harness's configured MCP servers.
- The repo: `rg` for the capability, the manifest's dependencies, `--help` of CLIs already installed.

## Wholesale

- Skills: `npx -y skills find "<terms>"`
- Repos: `gh search repos "<terms>" --sort stars --limit 10 --json fullName,description,stargazersCount,pushedAt,isArchived`
- Curated lists: `gh search repos "awesome <domain>" --sort stars --limit 3 --json fullName,isArchived,pushedAt` (archived lists are common; check `isArchived`)
- MCP servers: `curl -fsS 'https://registry.modelcontextprotocol.io/v0/servers?search=<term>&limit=10'`; fields are `.servers[].server.{name,description,repository.url}`
- SaaS: web search for the capability plus "API" or "pricing".

## Components

- npm: `npm search --json --searchlimit=10 "<terms>"`
- PyPI has no search API: web search `site:pypi.org <terms>`, or `gh search repos "<terms>" --language python`
- crates: `cargo search "<terms>"`
- Package health (npm, pypi, cargo, go, maven): `curl -fsS https://api.deps.dev/v3/systems/<system>/packages/<name>`. The `versions` list is unordered; the current release is the entry with `isDefault: true`. Cross-check with `https://pypi.org/pypi/<name>/json` or `https://registry.npmjs.org/<name>/latest`.
- Code: `gh search code "<distinctive identifier or API call>"`

## Verify

- Repo state: `gh repo view <owner/name> --json isArchived,pushedAt,latestRelease,stargazerCount`
- License: `gh api repos/<owner/name>/license --jq '[.license.spdx_id,.path]|@tsv'`. `NOASSERTION` or `other` means GitHub could not classify it (a custom or source-available license, or a standard one with edited text): read the file at that path.
- Known name, unknown repo: `gh repo view <owner/name>` directly, or `gh search repos <name> --limit 3`.

## Practitioners

- HN (Algolia, no key): `curl -fsS 'https://hn.algolia.com/api/v1/search?query=<2-4 nouns>&tags=story'`. Short noun phrases only; full sentences return nothing. Read a thread with `https://hn.algolia.com/api/v1/items/<objectID>`.
- Reddit's API refuses unauthenticated calls: web search `site:reddit.com <terms>`.
- A candidate's issue tracker: `gh search issues --repo <owner/name> "<term>" --sort comments --limit 10 --json title,url,state,commentsCount`. Terms that surface pain: `slow`, `memory`, `migrate`, `breaking`, `alternative`.
- Query patterns: `why we moved off <X>`, `<X> in production`, `<X> postmortem`, `lessons learned building <job>`, `<X> vs <Y>` (once, after a shortlist exists).
