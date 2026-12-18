# Changelog

Installed copies update only when `version` in `.claude-plugin/plugin.json` changes, so every
change to a shipped file (agents, hooks, scripts, policy, skill, manifests, README) bumps it and
adds an entry here.

## 1.1.4 — 2026-12-18
- Listing: an icon, a category and tags in the marketplace entry, and homepage, repository and
  author links in the plugin manifest. The manifest declares that the plugin reaches no network
  hosts.
- README: a first section that shows the spawn guard's refusal and a ledger with open items, a
  note on what installing changes (the default model, a counter script after each tool call),
  and the context the measured overhead belongs to. The title drops its emoji.

## 1.1.3 — 2026-10-22
- README: new tagline and Why section, and a small benchmark of the plugin off and on.

## 1.1.2 — 2026-10-22
- README matches the agents' effort levels, the hook matchers and the install URL.

## 1.1.1 — 2026-09-09
- Verification wording follows the scoped policy.

## 1.1.0 — 2026-09-08
- Verification runs only on closes with something to check; the inline tripwire rises to 10.
- Hooks: the inline counter skips subagents; the stop guard stays quiet mid-work and on other
  sessions' ledgers.
- Long-lived agents are no longer resumed; scout effort drops to medium.
- Multi-lane work goes through Workflow and the guards cover it.

## 1.0.0 — 2026-08-12
Initial release: tiered orchestration, ledger guard hooks, fresh-eyes verification.
