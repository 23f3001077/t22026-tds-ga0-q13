# t22026-tds-ga0-q13

This repository holds the GitHub Actions exercise for Question 13.

Purpose
- Add a GitHub Actions workflow that includes a step with the email `23f3001077@ds.study.iitm.ac.in` in its step name.

How to use
1. Create the workflow file at `.github/workflows/email-step.yml` with the required step name.
2. Commit and push to `main` or trigger the workflow manually from the Actions tab.

Example workflow (add to `.github/workflows/email-step.yml`):

```yaml
name: Email Step Workflow

on:
  push:
    branches: [ main ]
  workflow_dispatch: {}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: 23f3001077@ds.study.iitm.ac.in - echo
        run: |
          echo "This workflow contains the required email in the step name."
```

After you add and run the workflow, open the Actions tab, select the workflow run, and verify the step name is present and that the run is the most recent.
