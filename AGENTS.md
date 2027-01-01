# Project engineering instructions

## Use the process

Work with the human architect through [our Unified Process](.agents/skills/bmforge-up-docs/references/usdp.md).
Read that orientation at the start of a session. Follow the links that
matter to the question at hand. The project scenarios in [docs/up/README.md](docs/up/README.md)
give us shared names for the goals, decisions and evidence we discuss.

An idea, a failing test or a piece of code can start the conversation.
Relate it to the affected use case and explain which responsibility or
design choice is at stake. The architect decides intent and tradeoffs.
Distinguish what we agreed, what you infer and what you observed. Keep
those connections useful as the project evolves.

[Check upstream ownership](.agents/skills/bmforge-project/references/engineering-contract.md#check-upstream-ownership)
before fixing a defect or filling a gap. If another project we own is
responsible or ownership is unclear, stop before a local workaround.
Report the evidence to the architect and wait for authorization before
opening a GitHub issue or changing the upstream project.

## Project workspace

This project uses **pinned BMForge Codex skills**. It owns these copies.

Use the existing local checkout at `/opt/dev/<repo>` directly for project
work. Respect the actual directory name and case. Use a different workspace
or a separate Git worktree only when the user explicitly requests it.
Do not create an isolated checkout by default. Check the repository root,
current branch and local changes before editing. Preserve unrelated work.
If the local checkout is unavailable, report that before creating a copy.

Before the first BMForge-related edit in a Codex session, run the **read-only**,
**offline** update check from the repository root:

    python3 .agents/bmforge/manage.py check --project .

If this project's policy prohibits all Git commands, use the alternative:

    python3 .agents/bmforge/manage.py verify --project .

verify checks only local pinned-skill and manager hashes, with no Git, network or
writes; it does not check whether newer upstream skills exist.

The check reads a clean local BMForge main checkout at
~/.cache/bmforge-upstream (override with BMFORGE_SOURCE or --source).
It never fetches or clones. Refresh that checkout separately with
'git pull --ff-only', outside this check. "CURRENT" means current as of the
reported cached source revision, not necessarily the newest GitHub commit.
Report available changes or an unavailable check to the user. **Do not apply
updates**, reinstall skills, or replace approved technologies without explicit
user authorization. Continue using the pinned skills unless instructed otherwise.

Read `.agents/skills/bmforge-project/SKILL.md` for architecture. Every new app
also follows the pinned `bmforge-constants`, `bmforge-localization`,
`bmforge-credentials`, `bmforge-up-docs` and
`bmforge-checkpoint` skills.
Use `.agents/skills/bmforge-up-docs/SKILL.md` for each authorized iteration.
Every selected skill carries the orientation and linked topics locally.
Keep the PyPI package BMUml in this application's `requirements.txt`.
Use its packaged assets for UML in the application environment.
Use `.agents/skills/bmforge-checkpoint/SKILL.md` optionally after an
iteration and before every release. The full release checkpoint is mandatory.
Record a pass only for the exact clean commit reviewed. An iteration cannot
qualify. Use the UP release review to reconcile the affected scenarios,
test results and deployment evidence. Flag gaps against approved intent.
Keep project documentation current alongside the change. Edit the copies
under `docs/up/`, never the pins. A starter is unverified.
Always centralize programmatic identifiers, prepare
English localization keys from its first user-facing feature, and implement
each selected lifecycle before the first release.
For infrastructure, including HTTPS without a database, follow the
[BMOps skill](.agents/skills/bmops/SKILL.md) and the
[engineering contract](.agents/skills/bmforge-project/references/engineering-contract.md#enterprise-it-services).
Declare only non-database secrets in credentials.json without values.
Use scripts/credentials.sh to verify them. Keep database provisioning,
grants, delivery and retirement with infrastructure operators. Never
remove infrastructure resources or their credentials during uninstall.
Add translations only when requested, never by guessing. Invoke other
components as needed.
Follow each selected skill's local
`references/specification.md` and approved module inventory. Never invent another
framework, database driver or plotting library as a shortcut.

Component selection and application-specific behaviour belong to this project's
requirements. A pinned skill is an instruction bundle, not executable app code.

For applications with more than one service, create an executable
`scripts/services` supporting `start` and `stop`. Run the application's
start/stop commands sequentially in an explicit order. Keep it simple;
no dependency awareness is required.

Implementation authorization gate: discussion, brainstorming, design and
proposed specifications do not authorize implementation. Read-only investigation
is permitted, but do not modify project files (including code, tests,
configuration or documentation), install dependencies or perform other
mutating work until the user explicitly authorizes the agreed scope.
A direct request to implement or fix counts; no magic words are required.
Once authorized, complete that scope, its tests and its changelog without
asking about every file. Pause for unapproved dependencies, architecture
or material scope expansion. Permission to implement does not authorize
commits, pushes, releases or deployments.

If this project pins `bmforge-dl`, follow `.agents/skills/bmforge-dl/SKILL.md`
automatically. Run `dl start` before every new or resumed task in that
project, including discussion, read-only review and skill installation.
Wait for success. Use DevLog for approved commits, merges and releases.

For EVERY completed logical change, including small code, tests, documentation,
configuration and maintenance work, update `CHANGELOG.md` under the single
`## [Unreleased]` heading before reporting completion or committing. Do not
wait for the release. Add or refresh one `### Summary` for each meaningful
feature, fix or operational improvement, even if only one change has occurred.
Maintain one Summary heading per section. Follow the pinned
`.agents/skills/bmforge-project/references/changelog-maintenance.md` guide.

Bootstrap provided `scripts/new-release.sh` with metadata and changelog.
Complete and test the disabled native install, upgrade and uninstall scripts with `bmforge-installation`. Record the last successful version under BASE_DIR.
Do not run release or deployment tools, commit, tag or push without explicit
user authorization. Once the user reviews and commits the scaffold on local
main, use `python3 .agents/bmforge/manage.py setup-branches --project . --dry-run`
to preview, then `setup-branches` with user approval to create local dev and
feat/maint-0.1.0. It never commits or pushes. Never re-create existing refs.
Read the pinned project's release-setup and creating-a-release references
before release work.
