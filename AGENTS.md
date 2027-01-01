# Working in this repository

This is the `.github` repository of `mattgrul`. Every file the README lists as inherited shows on every repository of the account that has no copy of its own, including repositories that do not exist yet. The README says what inherits, how a repository calls the release workflow and the gitleaks scan, and how this repository releases. This file says how to change it.

## Write for the repository that shows the file

A reader sees an inherited file on one repository's page. Write it as if it lived there.

- Say "this repository" and mean the one that shows the file.
- State only what holds for any repository: how to report something, what a good bug report contains, what a pull request looks like.
- Put a fact about a language, a runtime or a subject in the repository it is true of.
- Keep the file silent about this repository and the account.

The test: a future repository may be a library, a web application, a font or a dataset. A sentence that reads oddly on any of those comes out.

## Settings that hold these files true

A private settings repository configures every repository of the account as code. Each item below depends on it, and a change there falsifies the item without warning.

- The issue forms set `labels:` on a new issue. The settings repository gives every repository `bug`, `enhancement` and `needs-triage`. GitHub drops a missing label from the form without a warning, and also requires each label to exist in this repository.
- "Every pull request lands squashed, named after the pull request title" in `CONTRIBUTING.md` is the merge setting: squash only, title from the pull request.
- "A reason in the commit message" holds because the squashed commit keeps the branch's commit messages as its body.
- "Use the Discussions tab" holds because the settings repository turns Discussions on for every repository, public or private, unless its entry says otherwise.
- The caller examples in the README grant `contents: write` because the settings repository defaults the workflow token to read.
- `.github/dependabot.yml` labels its pull requests `dependencies` alone. The settings repository gives every repository that label and deletes any label it does not name, which would include the ecosystem label Dependabot adds by default.

No setting chooses the branch a pull request targets. The ruleset protects `main` and each `N.x` from a direct push and a force push, but no rule names a target branch. So "Which branch?" in `CONTRIBUTING.md` asks for judgement and promises no check.

## Files that stay absent

Each of these was considered and left out. Add one only when its reason stops being true.

- `FUNDING.yml`: the account accepts no sponsorship.
- `SUPPORT.md`: it would repeat `CONTRIBUTING.md`.
- A feature request form: an idea starts in Discussions and becomes an issue only once accepted. The issue chooser cannot link to it either. GitHub drops a relative contact link, and an absolute one would send every repository to the Discussions of one.
- `.github/DISCUSSION_TEMPLATE/`: every repository keeps the categories GitHub creates, and a form would describe what one repository discusses.
- `workflow-templates/`: a starter workflow is copied once and drifts from here. A repository calls a workflow here instead.
- A test workflow for callers: it must name a runtime. The gitleaks scan's own test names none.
- A stock code of conduct: GitHub awards its community-profile tick only for a stock template. Every stock template names a contact and promises a reporting process, and the account has neither. `CODE_OF_CONDUCT.md` is written here instead and forgoes the tick.
- A security contact link in `.github/ISSUE_TEMPLATE/config.yml`: where private vulnerability reporting is on, GitHub adds its own entry to the chooser.

## The release workflow

`.github/workflows/release.yml` is allowed here because it names no language and no runtime. Keep it that way.

README lists the jobs a caller may add: one that reads its version from a file, and one that attaches its artifacts. Keep the workflow general enough that a caller needs no third.

The workflow drafts a release and commits nothing, because the branch ruleset refuses every direct push to a protected branch. A branch ruleset does not restrict a tag, so the version lives in the tag, which GitHub creates when the draft is published. When the account owner asks for a release of this repository, choose the part to raise from the list in README.

## The gitleaks scan

`gitleaks-scan/` is allowed here for the same reason: gitleaks is one image, and it reads a file of any kind. Keep it that way.

The shared rules live here because they hold for any repository. A caller's own `.gitleaks.toml` replaces them, so the action takes no input for rules.

It is an action, not a reusable workflow, because an action can read its own files: the rules, and the Dockerfile that pins gitleaks. A reusable workflow sees only the caller's checkout.

`gitleaks-scan/test` makes each fake secret when it runs. Make a new fake secret the same way, so the repository holds only safe text.

Dependabot reads an `action.yml` only in a folder that an entry in `.github/dependabot.yml` names. A new action folder gets its own `github-actions` entry after the shared text, in the same pull request. A folder that holds a Dockerfile also gets a `docker` entry.

## Checks

Run these from the repository root before you push. Both need Docker.

```bash
# Prove the rules. Run it after a change to gitleaks-scan/.
gitleaks-scan/test
# Scan the files of this checkout.
docker build --quiet --tag gitleaks-scan gitleaks-scan
docker run --rm -v "$PWD:/repo:ro" -w /repo gitleaks-scan dir
```

No test covers `release.yml`. After a change to it, trace each refusal and each path of its script by hand against the README's description. Keep these parts, which look removable:

- The concurrency group `release-draft`. Two runs that start together would both draft the same version. Its name must differ from any group of a caller, or it can cancel the caller's own run.
- The check that the ref is a branch. `github.ref_name` holds the short name, and a tag can carry the name of a branch.
- The 404 check on `git/refs/tags`. Only a 404 means that the repository has no tag yet. Any other failure stops the run, so a lost answer never drafts `v0.0.1`.
- The check of the release list. A draft has no tag, so the tag lookup does not see it.
- `--generate-notes` with no start tag. GitHub finds the start itself, and on an `N.x` branch that is the last `vN.Y.Z` release, not the newest release of the repository.

<!-- BEGIN shared text. Change it in the template repository. Write this repository's own text outside these lines. -->

## Synced files

A sync replaces each of these files whole, so change them in the template repository only:

- `.github/workflows/gitleaks-scan.yml` and `.github/workflows/release.yml`, except in `mattgrul/.github`, which keeps its own two.
- `docs/agents/domain.md`, `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`.

If you do not know where the template repository is, ask the user.

## Agent skills

### Issue tracker

Issues and specs are tracked as GitHub issues, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

<!-- END shared text -->
