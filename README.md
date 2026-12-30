# openXmuscle-spec

The **spec leg** of the `openxmuscle` project: requirements, decisions and
acceptance criteria. The implementation lives in
[`opensoft/openXmuscle-code`](https://github.com/opensoft/openXmuscle-code).

**Clone the assembly root, not this repository.** This leg is mounted as a
submodule at `spec/` inside
[`opensoft/openXmuscle`](https://github.com/opensoft/openXmuscle), which
is what pins the commit of this repository that the project currently is:

```sh
git clone --recurse-submodules https://github.com/opensoft/openXmuscle.git
cd openXmuscle
make bootstrap
```

Working here directly is fine — it is an ordinary repository with an ordinary
branch. What advancing this leg does NOT do is advance the project: that is a
commit in the assembly root moving the gitlink, `contracts/spec-pin.yaml` and
any workflow `@<sha>` reference together.

Being the spec leg confers no authority over specifications. The split is
navigation; authority travels in grants, and a project that keeps spec and
code in one repository is reviewed identically.

Topic: `xf-project-openxmuscle`.

## Execution capabilities

[Feature 001](specs/001-execution-capabilities/spec.md) and [verification](specs/001-execution-capabilities/quickstart.md).

## Specification checks

GitHub-hosted Ubuntu runners check pull requests and pushes to `main`.
You can also run **Specification checks** from the Actions tab. The job
requires at least one OpenSpec change or specification, validates all of
them in strict mode and checks local links in tracked Markdown files.

To reproduce the checks from this directory with Node.js 24, jq and Lychee 0.25.0,
run the following commands. The link check skips external URLs.

```bash
(
  set -eo pipefail
  npm ci --prefix ci --ignore-scripts --no-audit --no-fund
  ci/node_modules/.bin/openspec validate --all --strict --no-interactive --json |
    jq -e '., (.summary.totals.items > 0 and .summary.totals.failed == 0)'
  git ls-files -z -- '*.md' | xargs -0 lychee --offline --no-progress --
)
```
