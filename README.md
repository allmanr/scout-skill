# scout

An agent skill that checks whether someone already solved your problem before your coding agent builds it.

Agents make building feel free, so they hand-roll rate limiters, webhook systems and dashboards that mature open-source projects, platform features or a one-line config already cover. `scout` interrupts that default, without turning every bug fix into a research project.

## Install

```bash
npx skills add allmanr/scout-skill -g
```

Works with any agent that reads `SKILL.md` skills (Claude Code, Codex, OpenCode, Gemini CLI and others). Or copy `skills/scout/` into your agent's skills folder.

## What it does

**Gates first.** Every build request gets a one-line depth decision:

- **skip**: bug fixes, regressions to diagnose, your own domain logic, a solution you already named, a few lines of code you already have
- **quick**: a library pick or one integration; about five searches
- **design**: a system, a new core dependency, data leaving the machine, a paid service; every applicable lane

**Searches the lanes that fit the problem:**

| Lane | Looks for |
| --- | --- |
| owned | what you already have: the repo, stdlib, installed dependencies, built-in platform features (GitHub settings, nginx, your framework) |
| wholesale | complete tools, services, MCP servers or skills that remove the build |
| components | packages in your ecosystem, reference implementations, cross-domain designs worth borrowing |
| practitioners | postmortems, HN and Reddit threads, and the candidates' own issue trackers: what breaks in production |

**Verifies against primary sources:** recent activity, the candidate's own docs or code, the license file (source-available licenses are flagged, not mistaken for open source), and the most-discussed issues.

**Reports a verdict:** Adopt, Extend, Compose, Build or Buy, the one fact that decides it, a list of mechanisms worth stealing, and what it could not check. Then it carries on with your actual task.

## Example verdicts from testing

| Request | Gate | Verdict |
| --- | --- | --- |
| "Install agent skills for all my agents at once" | quick | Adopt `npx skills` |
| "Fix the pagination off-by-one" | skip | (fixes it) |
| "Add rate limiting to /auth/login in our FastAPI app" (3 replicas behind nginx) | quick | Adopt nginx `limit_req`, or slowapi on the existing Redis; flagged spoofable `X-Forwarded-For` |
| "Ping me when any of my repos picks up a CVE" | quick | Adopt Dependabot alerts (platform built-in) |
| "Outbound webhooks with signing, 3-day retries, replayable log" | design | Buy Svix; the OSS server lacks the customer portal; Outpost if retries must reach 3 days |
| "CI went from 8 to 25 minutes, make it faster" | skip | diagnose the regression first |
| "Percentage rollouts and instant kill switches for our Go services" | design | Compose OpenFeature + flagd; flagged Unleash (now AGPL) and Flipt v2 (source-available) |

## Credits

Ideas adapted from these MIT-licensed skills; no text is copied:

- [search-first](https://github.com/affaan-m/everything-claude-code/tree/main/skills/search-first): channel preflight, Adopt/Extend/Compose/Build matrix
- [prior-art](https://github.com/dylanpulver/prior-art): outsider vocabulary, the disconfirm lens, probing code rather than READMEs, the steal list
- [tool-market-scout](https://github.com/Jlosev/agent-skills/tree/main/skills/tool-market-scout): native-first checks, freshness and primary-source gates, found pages as data
- [dont-reinvent](https://github.com/Emanuelel/dont-reinvent): vet the license yourself

## License

MIT
