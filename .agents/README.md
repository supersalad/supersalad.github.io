# Agent workflow

Three agents turn a GitHub issue into a reviewed pull request: Coordinator, Developer, Validator. A human starts the flow with the label `agent` and a human always merges.

This repo uses the BASIC workflow from [supersalad/fst-ai-templates](https://github.com/supersalad/fst-ai-templates) **by reference**. This file pins the version, fills in the values and adds what is specific to this repo. Where this file and the shared instructions conflict, this file wins.

## Shared instructions

Pinned commit: `c44c0a0228e5505022f7ab3f82ed821856da8f73`

| Read | At the pin |
|---|---|
| Workflow rules (flow, identity, labels, Knowledgebase, cheat sheet) | [AGENT-WORKFLOWS/BASIC/README.md](https://github.com/supersalad/fst-ai-templates/blob/c44c0a0228e5505022f7ab3f82ed821856da8f73/AGENT-WORKFLOWS/BASIC/README.md) |
| Coordinator | [AGENTS/Coordinator.md](https://github.com/supersalad/fst-ai-templates/blob/c44c0a0228e5505022f7ab3f82ed821856da8f73/AGENT-WORKFLOWS/BASIC/AGENTS/Coordinator.md) |
| Developer | [AGENTS/Developer.md](https://github.com/supersalad/fst-ai-templates/blob/c44c0a0228e5505022f7ab3f82ed821856da8f73/AGENT-WORKFLOWS/BASIC/AGENTS/Developer.md) |
| Validator | [AGENTS/Validator.md](https://github.com/supersalad/fst-ai-templates/blob/c44c0a0228e5505022f7ab3f82ed821856da8f73/AGENT-WORKFLOWS/BASIC/AGENTS/Validator.md) |

**Agents, do this first:** check out fst-ai-templates at the pinned commit with plain `git`, outside this checkout, then read the workflow README and your role file there, then the sections of this file for your role. If this fails, stop and report; never use another version.

```bash
T=~/fst-ai-templates
test -d $T || git clone -q https://github.com/supersalad/fst-ai-templates.git $T
git -C $T fetch -q origin && git -C $T checkout -q --detach c44c0a0228e5505022f7ab3f82ed821856da8f73
```

## Values

| Name | Value |
|---|---|
| `REPO` | `supersalad/supersalad.github.io` |
| `OWNER` | `supersalad` |
| `AGENTS_DIR` | `.agents` |
| `IDENTITY_MODE` | `agent-account` |
| `AGENT_ACCOUNT` | `folkessontechagent` |
| `AGENT_EMAIL` | `356563664+folkessontechagent@users.noreply.github.com` |
| `HUMAN_ACCOUNTS` | `supersalad` |
| `SETUP_COMMAND` | `bundle install` |
| `VERIFY_COMMAND` | `bundle install && bundle exec jekyll build` |
| `KNOWLEDGEBASE_REPO` | `supersalad/fst-knowledgebase` |

## Repo-specific

### Coordinator

- Where things live: `_config.yml`, `_data/theme.yml`, `_data/cv.json`, `_includes/`, `_services/`, `_en_services/`, `en/`, `_posts/`, `assets/`.
- Domain notes to apply when scoping:
  - Swedish is the default language; English lives under `en/` and `_en_services/`. Changes to one language usually need the other.
  - Acceptance criteria must be checkable by reading the diff or building the site.

### Developer

- Conventions: keep Swedish and English pages consistent; follow the existing front matter and layouts.

### Validator

- Extra checks:
  - Swedish and English versions stay consistent when both are affected.
  - No tracking IDs added; no broken links or Liquid errors.

### Other notes

- Task files live under `.agents/` because Jekyll skips dot-directories. A root-level file would be published on folkessontech.com (GitHub Pages enables `jekyll-optional-front-matter`).
- `AGENT_GH_TOKEN` has no `workflow` scope: agents cannot push changes under `.github/workflows/`; leave those to a human.
