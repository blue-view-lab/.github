# .github

Organization-wide files for Blue View.

| Path | Purpose |
| --- | --- |
| `profile/README.md` | The organization's front page on GitHub |
| `.github/workflows/validate.yaml` | Reusable CI: yamllint, shellcheck, gitleaks, optional kubeconform |
| `pull_request_template.md` | Default PR template for every repo |
| `.github/ISSUE_TEMPLATE/` | Default issue templates |

Other repos call the shared workflow from `.github/workflows/ci.yaml`:

```yaml
jobs:
  validate:
    uses: blue-view-lab/.github/.github/workflows/validate.yaml@main
    with:
      kubeconform-paths: "platform apps"   # optional; only repos with Kubernetes manifests
```

Keep this repository public so the profile shows and other public repos can call the workflow.
