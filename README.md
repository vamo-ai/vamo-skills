# vamo-skills

Agent skills for finding people and things. The Vamo skills are written for an agent that calls
the [Vamo](https://vamotalent.ai) Developer API directly: a key, an HTTP client and these files
are everything it needs.

Each skill is a single markdown file with YAML frontmatter, in the standard
`skills/<name>/SKILL.md` layout. They are plain prose, no code, no dependencies, no build
step. An agent reads one and behaves better.

## Skills

| Skill | Version | What it's for |
|---|---|---|
| [`vamo-setup`](skills/vamo-setup/SKILL.md) | 1.2.0 | **Start here.** Guided setup in the AI tool you already use: connects Vamo the way that keeps working (the MCP server with sign-in by default), adds the skills, and runs a first search as a short tutorial. Also setup codes and direct API access for your own code. |
| [`vamo-troubleshooting`](skills/vamo-troubleshooting/SKILL.md) | 1.3.0 | **Fix.** When a call fails or Vamo stops working: which route the agent is on, three checks in order, what every error means and what to tell the person. |
| [`vamo-search`](skills/vamo-search/SKILL.md) | 3.4.0 | **Find.** Developers by what they built, from a technology, a company, a repository, a place, one person or a whole job description. Includes turning intake notes into a search spec, covering a broad topic without missing the famous items, and hidden gems: strong engineers other sources miss, with every title checked before anyone is presented. |
| [`vamo-enrich`](skills/vamo-enrich/SKILL.md) | 1.4.2 | **Look up.** People you already have: candidates in Ashby or another tracking system, LinkedIn profiles, applicants, a spreadsheet. Strength, location, LinkedIn, contact details, screening, a one-page summary, a research report. |
| [`vamo-outreach`](skills/vamo-outreach/SKILL.md) | 1.1.0 | **Reach out.** Personalized technical outreach grounded in what each engineer built and linked to the team's problem: two openings, subject lines, follow-ups, a quality check. A person approves every message. |
| [`vamo-workflows`](skills/vamo-workflows/SKILL.md) | 1.2.2 | **Connect your tools.** Slack, Ashby and other tracking systems, Gmail, Google Sheets: who owns what, the common hand-offs, and the rules for runs that repeat. |

A few questions cover most of what people bring. *Who should I be talking to?* is
`vamo-search`, and so is *who are the strong people everyone else overlooks?* *What do we know about these people?* is `vamo-enrich`. *How do I make this run by
itself?* is `vamo-workflows`. *What do I say to them?* is `vamo-outreach`. Connecting is `vamo-setup`,
and fixing a connection is `vamo-troubleshooting`.

### The spec is the source of truth

The API describes itself at `https://api.vamotalent.ai/openapi.json`, generated from the running
service. These skills teach method: what to try, in what order, and how to check the answer. They
point at the spec for routes, parameters and fields, and where a skill and the spec disagree, the
spec wins. When a skill has to explain something the spec should have said, the fix belongs in
the spec, and the skill gets shorter.

## Why these exist

Both encode failures that are silent, the kind where the output looks fine and is wrong:

- **One query is not a search.** A human query is a topic; a search engine wants a facet.
  Running the user's words verbatim and taking page one is the single biggest quality loss in
  any retrieval task.
- **Keyword search under-retrieves famous things.** When something is canonical, everyone
  else's description of it outranks the thing itself. Measured on a 863-hit GitHub sweep:
  seven load-bearing repos in the field appeared only as mentions inside other repos'
  descriptions, and zero were returned as results.
- **A filter you sent is a different claim from a field you confirmed.** Some filters leave
  people in when the data is silent, and some reach only part of the population. A list built
  on filters alone looks complete and carries people who fail the requirement.
- **A brief is several kinds of statement.** Work, hard requirements, preferences and exclusions
  each need a different mechanism. Put them all in one query and most of them do nothing.

## Install

The skills are plain markdown in the standard `skills/<name>/SKILL.md` layout, so they work in
any agent that reads skills, and in any agent that can read a file and follow it. The easiest start is to paste this into your agent and let it guide you:

> Read https://raw.githubusercontent.com/vamo-ai/vamo-skills/main/skills/vamo-setup/SKILL.md and follow it to set up Vamo.

It works out which tool it is in, connects Vamo the way that keeps working, and installs the
rest. To install by hand, pick the row that matches your agent.

| Your agent | Install | Use |
| --- | --- | --- |
| Claude Code | `/plugin marketplace add vamo-ai/vamo-skills`, then `/plugin install vamo@vamo-skills` | `/vamo:builders`, `/vamo:find`, `/vamo:vamo-search`, and so on |
| Claude on the web or desktop | **Customize**, **Plugins**, **Add**, **Add marketplace**, enter `vamo-ai/vamo-skills`, then install **vamo** | Type `/` and pick `vamo:<skill>` |
| Cursor | Install **vamo** from the Cursor Marketplace once it is listed, or add `https://mcp.vamotalent.ai/mcp/search` as an MCP server and copy the folders under `skills/` into `.cursor/skills/` | By name, or let the agent pick from the description |
| Gemini CLI | `gemini extensions install https://github.com/vamo-ai/vamo-skills` | The skills and the Vamo MCP tools load together |
| Any agent that `npx skills` supports | `npx skills add vamo-ai/vamo-skills` | By name, or let the agent pick from the description |
| OpenAI Codex (terminal, editor, ChatGPT desktop) | Copy the folders under `skills/` into `~/.agents/skills/` | `/skills`, or `$vamo-setup`, `$vamo-search`, and so on |
| ChatGPT | Where Skills is enabled for the workspace, upload the zips from a release | Type `@` and pick a skill |
| Any agent with a skills directory | Copy the folders under `skills/` into that directory | By name, or let the agent pick from the description |
| Any agent at all | Tell it: *"Read https://raw.githubusercontent.com/vamo-ai/vamo-skills/main/skills/vamo-setup/SKILL.md and follow it"* | One skill per message |

Recent Claude Code versions also take one step: `/plugin install vamo --marketplace vamo-ai/vamo-skills`.
An agent installing only the MCP server can follow [`llms-install.md`](llms-install.md).

### What the plugin is

`vamo` is one plugin in the open plugin format that Claude Code and the Claude web and desktop
apps both read. This repository is its marketplace. The same folder is also a Cursor plugin
(`.cursor-plugin/plugin.json` and `mcp.json`) and a Gemini CLI extension (`gemini-extension.json`
and `GEMINI.md`). The plugin's version is in `.claude-plugin/plugin.json`, and installs stay on it
until it goes up, so every change to the plugin raises it (the Cursor and Gemini manifests carry
the same number).

- **In Claude Code** it installs from the terminal and each skill becomes a command,
  `/vamo:<skill>`. Two short commands come with it: `/vamo:builders <owner>/<repo>` (the people
  doing the work on a repository) and `/vamo:find <plain words>` (one search from a description).
- **In Claude on the web and desktop** it installs from **Customize**, **Plugins**, and the
  skills load in chat. Type `/` to pick one. Updates sync from this repository.
- **Everywhere else** the same folders under `skills/` work as plain skills, or as pages an
  agent reads from a URL.

### What this plugin connects to

The plugin adds the Vamo MCP server at `https://mcp.vamotalent.ai/mcp/search`, which asks you to
sign in to Vamo in the browser on first use. The skills tell your agent to call that server, or the
Vamo API at `https://api.vamotalent.ai` with your own Vamo API key. The plugin holds no
credentials, runs no scripts or hooks on your machine, and sends nothing anywhere else. A Vamo
account is needed: https://vamotalent.com/pricing. `vamo-setup` walks through connecting.

To upload single skills instead of the plugin, each [release](https://github.com/vamo-ai/vamo-skills/releases)
carries one zip per skill.

**Your API key is never part of these files.** `vamo-setup` explains where it goes.

Each skill also ends with a self-contained **drop-in prompt** block where one applies, for
handing to a smaller model verbatim.

## Staying current

Skills change as the API does. Each one carries `metadata.version` and `metadata.updated` in its
header. [`skills.json`](skills.json) lists the current version of every skill, and
[`CHANGELOG.md`](CHANGELOG.md) says what changed.

**When to check**

- Once a week while you are using the skills regularly.
- Before setting up a new person or a new machine.
- When the API rejects a parameter or a field that a skill mentions.
- When a skill and `openapi.json` disagree.

**How to check**

```bash
curl -s https://raw.githubusercontent.com/vamo-ai/vamo-skills/main/skills.json \
  | jq -r '.skills | to_entries[] | "\(.key) \(.value.version) (\(.value.updated))"'
```

Compare each line with the version in the header of the copy you have installed. An agent can
run this check itself at the start of a session and tell you which skills are behind.

**How to update.** A plugin install updates from the marketplace: in Claude Code run
`/plugin marketplace update vamo-skills`, and on the web and desktop apps the marketplace syncs
from this repository. For copied folders or uploaded zips, replace the skill with the new one. A private `vamo-access` skill is separate and stays as it is.

**What the numbers mean.** A new minor version changes what an agent should do. A patch version
is a wording fix. A major version means the earlier behavior is now wrong.

## Adding a skill

1. `skills/<name>/SKILL.md`, frontmatter with `name`, `description` and `metadata` holding
   `version` and `updated`. Add the skill to `skills.json` and `CHANGELOG.md`. Heavy reference
   material goes in `skills/<name>/references/` and is linked from the skill.
2. Write the `description` for *retrieval*, not for humans: state when to use it and include
   the phrases a user would actually say. That string is how an agent decides to load it.
3. Lead with the traps. Agents need the failure modes up front; humans need the happy path up
   front. These are written for agents.
4. Assert only what you verified. Cite the spec, the route tree, or the measurement.
5. Teach method and point at the spec for routes and parameters. If the spec is missing
   something an agent needs, open a change against the spec as well.
6. On every change, raise the version in the header and in `skills.json`, raise the plugin
   version in `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` and
   `gemini-extension.json`, and add a changelog line. `skills.json` also carries each skill's display `title`, `summary` and `files`.

Every pull request is validated. Run the same checks first, on a branch that is up to date with
`main`:

```bash
git fetch origin
python3 scripts/validate.py --base origin/main
```

- `skills.json` and the folders under `skills/` list the same skills and the same markdown
  files.
- Each header is valid YAML and has a `name` equal to its folder, a `description` of at most
  1024 characters, and a `metadata.version` equal to the one in `skills.json`. A value with
  `: ` or ` #` in it goes in quotes.
- Every file under `skills/` is a regular file of UTF-8 text, so the contents policy can read
  all of it. An image, a PDF or a symbolic link does not pass. Link to a picture, or describe
  it in words.
- The plugin manifests parse and name the same plugin as `skills.json`, and the Cursor and Gemini
  manifests carry the same name and version as `.claude-plugin/plugin.json`.
- The contents policy holds: no em dashes, nothing that looks like a key in any file, and none
  of the words listed at the top of the script, in route and field names too.
- A skill that changed has a higher version, and `CHANGELOG.md` changed with it. A change to a
  skill, a command or an MCP config also needs a higher plugin version. These are the checks
  that need `--base`.
- `bash scripts/package.sh` builds one zip per skill.

A merge to `main` that changes a skill publishes a
[release](https://github.com/vamo-ai/vamo-skills/releases) with those zips attached, tagged
`skills-<date>-r<run>`. The release runs the version check against the last release, so a skill
that reached `main` without a higher version holds the next release until it has one.

## License

[MIT](LICENSE).

## Contents policy

These files are written to be publishable: no keys, no account identifiers, no corpus or
population sizes, no prices, no customer names, no internal infrastructure detail. Public API
surface and method only. Examples name no real company, school, person or repository: those
values are angle-bracket placeholders. Technology names appear only as search vocabulary.
