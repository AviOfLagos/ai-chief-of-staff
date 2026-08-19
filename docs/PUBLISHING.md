# Publishing this repo

Instructions for the agent doing the push. Work top to bottom. Every step has a check — if a check fails, stop and report it rather than continuing.

## Start here — the short version

If you do nothing else, do this, in this order:

```bash
cd /Users/Apple/26/open-source/ai-chief-of-staff-repo
git config user.name "Avi" && git config user.email "YOUR_GITHUB_EMAIL"
git branch -M main
git add -A && git commit -m "Decision Queue, asset handoff ladder, MIT licence"
gh auth login
gh repo create avioflagos/ai-chief-of-staff --public --source=. --remote=origin --push
```

Then set the description and topics (Step 4), and verify someone else can install it (Step 5).

**Why the commit line matters.** The files on disk are current, but the last git snapshot predates the Decision Queue work. Push without committing and GitHub receives the older snapshot — the repo will look a version behind for no obvious reason. `git status --short` before and after will show you the difference.

**If you see `unable to unlink '.git/index.lock': Operation not permitted`** — that only happens when a cloud session reaches into this folder through the device bridge. An agent running locally on this Mac will not see it. There is nothing to delete and nothing to repair; ignore it.

## Three facts that constrain everything

1. **The repo must be public.** A marketplace inside a private repo will not resolve for anyone else, so the whole point of publishing is lost. If it must stay private, say so and stop — the install instructions in the README will not work for other people.
2. **The repo must be named `avioflagos/ai-chief-of-staff`.** That exact URL is hardcoded in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. A different account or name means editing both files first, or installs will point at a repo that does not exist.
3. **There are no secrets in this repo** — no API keys, no tokens, no environment variables. Every connector authenticates per user through OAuth. Do not add any. If a step seems to require pasting a credential into a tracked file, that step is wrong.

## Step 0 — Preflight

```bash
cd /Users/Apple/26/open-source/ai-chief-of-staff-repo

# manifests parse
python3 -c "import json;json.load(open('.claude-plugin/plugin.json'));print('plugin.json OK')"
python3 -c "import json;json.load(open('.claude-plugin/marketplace.json'));print('marketplace.json OK')"

# no version field — this is what makes updates SHA-pinned
python3 -c "
import json
assert 'version' not in json.load(open('.claude-plugin/plugin.json')), 'version field present — updates would need manual bumps'
print('no version field OK')"

# no real company config is tracked
git ls-files config/ | grep -vE 'company\.(yaml|example\.yaml)$' && echo 'STOP: a per-company config is tracked' || echo 'configs OK'

# every skill has frontmatter
for d in skills/*/; do [ "$(head -1 "$d/SKILL.md")" = "---" ] || echo "STOP: $(basename $d) missing frontmatter"; done; echo 'skills OK'
```

All five must pass. Do not push on a failure.

## Step 1 — Git identity and branch

Identity is unset on this machine, and the branch is `master` while all documentation says `main`.

```bash
git config user.name  "Avi"
git config user.email "YOUR_GITHUB_EMAIL"      # the address on the GitHub account

git branch -M main
git branch --show-current                       # must print: main
```

Use the GitHub account's email, or the no-reply address GitHub provides, so commits attribute correctly.

## Step 2 — Commit the outstanding work

The working tree currently carries the Decision Queue patch but the last commit predates it. Commit before pushing or the published repo will be a version behind what is on disk.

```bash
git status --short
git add -A
git commit -m "Decision Queue, asset handoff ladder, MIT licence"
git log --oneline | head -3
```

## Step 3 — Create the repo

`gh` is not installed on this machine. Either install it, or use the web UI.

**Path A — install `gh` (preferred, everything after is one command each):**

```bash
brew install gh
gh auth login                                   # follow the browser prompt; never paste a token into a chat
gh repo create avioflagos/ai-chief-of-staff \
  --public \
  --source=. \
  --remote=origin \
  --push \
  --description "Runs a small company's content, comms and growth operations on a schedule. A company-agnostic Claude Code / Cowork plugin: five scheduled runs, one config file, no automation platform to maintain."
```

**Path B — no `gh`:** create an empty public repo named `ai-chief-of-staff` at github.com/new under the `avioflagos` account. Do not let GitHub add a README, .gitignore or licence — this repo already has them and the extra commit will cause a conflict on first push. Then:

```bash
git remote add origin https://github.com/avioflagos/ai-chief-of-staff.git
git push -u origin main
```

## Step 4 — Title, description, topics

These are what make it findable. The repo name is the title; do not change it.

**Description** (paste verbatim):

> Runs a small company's content, comms and growth operations on a schedule. A company-agnostic Claude Code / Cowork plugin: five scheduled runs, one config file, no automation platform to maintain. Pairs with a Notion workspace — Notion holds the record, the plugin does the work.

**Website:** `https://avi.nexprove.com`

**Topics** — 18, ordered by how much discovery each is likely to earn. The first five matter most: they are how people browsing the Claude plugin ecosystem actually find things.

```bash
gh repo edit avioflagos/ai-chief-of-staff \
  --homepage "https://avi.nexprove.com" \
  --add-topic claude-code \
  --add-topic claude-code-plugin \
  --add-topic claude-plugin \
  --add-topic anthropic \
  --add-topic mcp \
  --add-topic model-context-protocol \
  --add-topic ai-agents \
  --add-topic agentic-workflows \
  --add-topic claude-cowork \
  --add-topic marketing-automation \
  --add-topic social-media-automation \
  --add-topic content-marketing \
  --add-topic content-strategy \
  --add-topic content-calendar \
  --add-topic notion \
  --add-topic chief-of-staff \
  --add-topic small-business \
  --add-topic automation
```

Without `gh`: repo page → **About** (gear icon, top right) → paste the description, the website, and add the topics one at a time. GitHub caps topics at 20, so there is room for two more later.

Also on that panel, tick **Releases** off and **Packages** off if they are on — this repo publishes neither, and empty sections read as abandoned.

## Step 5 — Verify it actually resolves

Publishing is not done until someone else can install it. Check from a clean session:

```
/plugin marketplace add avioflagos/ai-chief-of-staff
/plugin install ai-chief-of-staff@avioflagos
```

Then confirm the six skills appear: `setup`, `weekly-plan`, `daily-desk`, `daily-sweep`, `weekly-read`, `monthly-report`.

If the marketplace does not resolve, the usual causes in order of likelihood: the repo is private, `.claude-plugin/marketplace.json` is not at the repository root, or the account or repo name does not match what the manifests say.

## Step 6 — What to tell people

The install is two lines. Put these in any announcement:

```
/plugin marketplace add avioflagos/ai-chief-of-staff
/plugin install ai-chief-of-staff@avioflagos
```

Then say the three things people need to know up front, because each one is a surprise otherwise:

- They also need their own copy of the **AI Chief of Staff — Operating System** Notion workspace. The plugin is the worker; that workspace is the record. Either alone does nothing.
- Nothing posts, sends or spends without approval. Ever.
- Setup is a conversation — run the `setup` skill and it interviews you.

## Ongoing releases

There is no release process, deliberately. `plugin.json` has no `version` field, so installs pin to the commit SHA and **every push to `main` is picked up as an update**.

That means `main` is production. Develop on a branch, merge to release:

```bash
git checkout -b some-change
# ... work ...
git checkout main && git merge some-change && git push
```

Add a dated entry to `CHANGELOG.md` with every merge. Since there are no version numbers, that file is the only human-readable record of what changed.

Users get updates on their next session start, not mid-session — a running session keeps whatever loaded when it began. For something that posts publicly, that is the correct behaviour.
