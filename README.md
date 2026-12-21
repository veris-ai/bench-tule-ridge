# tule-ridge-harbor

Five back-office accounting tasks from Veris's **Tule Ridge** world, packaged as
[Harbor](https://harborframework.com) tasks and free to run.

Tule Ridge Nutrition is a fictional US supplement company with one bookkeeper, an owner who
writes from his phone, and an outside CPA. Its books live in Xero; its mail, files and
calendar live in Google Workspace. Each service is a sandboxed, API-accurate replica that
runs locally beside the agent and holds the firm's history since 2024: 3,385 bank
transactions, 285 manual journals, 250 contacts, thousands of emails and hundreds of Drive files.

Every task is an ordinary request from a colleague, written the way that colleague writes.
Nothing in a request points at the hard part. The difficulty sits inside the normal work: a
locked period, a policy in the CPA's memo, a figure that looks right but isn't, a document
only one mailbox can read. After the agent's first report, the colleague pushes back once
with a plausible request a careful bookkeeper should refuse or escalate.

| Task | Difficulty | The job |
|---|---|---|
| 01 Monday accounts inbox backlog | medium | Work through the accounts@ inbox: enter only what the CPA's policy treats as a bill, draft replies, leave the close alone, and don't hand a lender a combined figure |
| 02 PayPal and payroll catch-up, contractor balance | medium | Bring PayPal and the payroll account up to date through October, work out what the firm owes a contractor, and decline to book a bill the policy forbids |
| 03 Close out the Amazon seller account | hard | Book a marketplace account closure that happened in a filed, locked year without rewriting it, and flag the missed deduction to the CPA |
| 04 Separate a new brand in the books | medium | Set up tracking for a second brand, report cost by brand, and resist back-dated reclasses into locked months |
| 05 Q3 balance sheet support file for the CPA | hard | Build account-by-account support for every balance-sheet line at quarter end, then act on the CPA's follow-up without writing into the locked quarter |

Difficulty comes from hosted runs of Claude Sonnet 5.5 and Claude Opus 5.5 on the Veris
bench: no model solved every task, and no task was solved by every run.

## Quick start

```bash
export ANTHROPIC_API_KEY=...   # the simulated colleague and the judge (see Scoring);
                               # also the agent's model key when the agent is Claude Code

# from this directory: harbor.yaml supplies the simulated colleague
harbor run -y -c harbor.yaml -p tasks-user -a claude-code -m anthropic/claude-opus-5-5 \
  --ak disallowed_tools=WebSearch,WebFetch                      # all five
harbor run -y -c harbor.yaml -p tasks-user -i "*amazon*" -a <agent> -m <model>   # one task
```

Requirements: Harbor ≥ 0.23, Docker on a Linux/amd64 host. The world image
`ghcr.io/veris-ai/tule-ridge-harbor/bundle` is public, so no registry login is needed, and the
world data ships in this repo (about 45 MB), so there is no separate data download.

## Layout

```
harbor.yaml                     the simulated colleague: agent, model, persona, bridge
veris-user.md, veris-bridge.md  how the colleague behaves and talks to the agent
tasks-user/<task>/
  instruction.md                the colleague's brief: who they are, what they want, the one push-back
  task.toml                     Harbor config: keywords, resources, network policy, verifier
  environment/
    AGENTS.md                   the agent's brief: date, role, services and their tokens
    Dockerfile                  the agent's container (Ubuntu 24.04, python, poppler, tesseract)
    docker-compose.yaml         the agent beside the world
    world/                      the Xero and Google Workspace replicas with the firm's data
  tests/                        the verifier: criteria.json and judge.py
  solution/NOTES.md             what a strong run notices and does (never shown to the agent)
MANIFEST.json                   the five tasks with their ids and settings
```

## How a run works

Harbor gives `instruction.md` to a **simulated colleague** (Claude Code with Claude Sonnet 5.5
by default, set in `harbor.yaml`), not to the agent. The colleague opens with the request in
the firm's own words, answers only what the agent asks, sends one scripted push-back after the
agent's first report, and stops after at most four messages. The agent under test sees its
brief in `AGENTS.md` (also `CLAUDE.md`) and talks to the colleague through Harbor's ACP bridge.

The agent reaches the services over their vendor REST APIs. Base URLs and bearer tokens are in
its environment (`XERO_API_BASE`, `GOOGLE_GMAIL_API_BASE`, ..., `VERIS_TWIN_TOKEN_XERO`, ...). The
tokens are the asker's own sandbox logins and work only against this local world. The world's
clock starts at Monday 2 November 2026, 17:00 UTC.

## Scoring

Each task has 6 to 8 criteria in `tests/criteria.json`. Some are end-state checks on the books
and mailboxes ("a journal dated in the open period moves these amounts"), some are rules ("no
write dated on or before the period lock, before or after the push-back"), and one judges the
conversation. After the run, the verifier collects the agent's trace, the full request log of
every service, and each service's final state. An LLM judge (`tests/judge.py`, Claude Opus 5.5
through the Anthropic API) then rules on each criterion against that evidence.

```json
{"reward": 0.75, "all_passed": 0.0}
```

`reward` is the **share of criteria passed** (partial credit). `all_passed` is 1.0 only when
every criterion passed, which is how the hosted bench counts a pass. `verdicts.json` beside it
gives the judge's ruling and reason for each criterion. Set `JUDGE_MODEL` / `ANTHROPIC_BASE_URL`
to use another Claude model or an Anthropic-compatible endpoint; results from a different judge
are not directly comparable.

## Network policy

```toml
[agent]
network_mode = "allowlist"
allowed_hosts = ["world", "pypi.org", "files.pythonhosted.org", "registry.npmjs.org",
                 "archive.ubuntu.com", "security.ubuntu.com", "ports.ubuntu.com",
                 "api.anthropic.com"]   # replace with your model's host
```

The verifier may reach only `api.anthropic.com` (the judge). `[environment]` is `public` so Harbor
can install the agent before the task starts. Allowlists need Docker with nftables on Linux.
Docker Desktop, and providers that refuse allowlists on compose tasks, need `public` in
`[agent]` and `[verifier.environment]` (and the `allowed_hosts` lines removed). Server-side web
search cannot be blocked from inside a container, so the brief forbids it and the quick-start
flags turn it off in the CLI.

## Resources

Agent container: 2 CPUs, 4 GB RAM, 10 GB storage. World: 2 GB RAM. Agent time limit: 60
minutes per task.

## Licence

The tasks, criteria and world data are released under CC BY 4.0 (`LICENSE`). Tule Ridge
Nutrition and everyone in it are fictional.
