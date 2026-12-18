<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-dark.svg">
  <img src="assets/readme/banner-light.svg" width="100%" alt="Swimtide Scan CI">
</picture>

## Executive summary

**Scan CI connects GitHub Actions to Assurance Scan through a reusable workflow.**

- **Keep setup small.** A single caller file covers default branch pushes and eligible pull requests.
- **Verify the tools.** The workflow checks the scanner and uploader images before use.
- **Trace a result.** The pull request summary links to the run for the selected revision.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/guidance-dark.svg">
  <img src="assets/readme/guidance-light.svg" width="100%" alt="A pull request becomes ready for review against the default branch.">
</picture>

## For people

Use [Assurance Scan](https://scan.squease.ai) Setup for an enabled repository. Compare the generated caller with the [public template](templates/assurance-scan.yml). Check the default branch, permissions and workflow revision before committing.

The template currently pins the original distribution. Keep the generated reference until the receiving service accepts a replacement.

## For AI agents

Give your agent the default branch name and a copy of the caller file with secrets removed.

~~~text
Use https://github.com/swimtide/scan-ci
Compare my caller with templates/assurance-scan.yml.
Check triggers, permissions and the pinned workflow revision.
Report differences without changing the caller or running a scan.
~~~

## Inputs and outputs

A pull request becomes ready for review against the default branch.

| Item | Example |
|---|---|
| Input | A GitHub event, repository identity and commit SHA. |
| Output | A bounded report with findings, scanner status, code context, SARIF and a software bill of materials (SBOM). |
| Check | Verify the linked run covers the intended commit. Review the data sent before enabling uploads. |

[Setup and trust model](REFERENCE.md) · [Reusable workflow](.github/workflows/scan.yml)
