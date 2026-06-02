## Release Workflow

Releases are auto-published when a new tag is pushed.

**Before pushing a tag**, ensure:
1. `CHANGELOG.md` has an entry for the version (e.g., `## [0.7.0-alpha] - YYYY-MM-DD`)
2. `package.json` version matches the tag
3. Add comparison link at bottom of CHANGELOG.md

## LLM Test Debugging with Trace Exporter

When a Playwright E2E test fails, don't guess the root cause. Fetch the `trace.zip` from the CI/CD build outputs or the local test output folder and run `playwright-trace-llm` to convert the trace into LLM-friendly Markdown and HTML:

```bash
npx playwright-trace-llm path/to/trace.zip -o ./trace-export
```

This generates everything available in the Playwright trace viewer:
- **timeline.md** - Hierarchical view of test actions with durations and locators
- **errors.md** - Complete error messages and stack traces
- **console.md** - Browser console output
- **network.md** - HTTP requests with status codes
- **metadata.md** - Test environment details
- **assets/snapshots/** - HTML DOM snapshots before/during/after each action

To view DOM snapshots (required for relative paths):
```bash
cd ./trace-export && npx serve
```

Reference: https://github.com/pedropaulovc/playwright-trace-llm
