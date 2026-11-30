# dagu-test-example

A Dagu workflow and its tests, run by GitHub Actions on every pull request.

- `workflows/sales.yaml` fetches today's orders, writes a one-line summary, and posts it to a webhook.
- `workflows/sales.test.yaml` runs the summary step for real and mocks the other steps.
- `.github/workflows/dagu-test.yaml` runs the tests and shows each case on the pull request.

Run the tests locally:

```bash
dagu test workflows/
```

See [Workflow Tests](https://docs.dagu.sh/writing-workflows/workflow-tests) for how tests work.
