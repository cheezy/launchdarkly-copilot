# LaunchDarkly Plugin for GitHub Copilot

A GitHub Copilot plugin that helps generate **correct, testable, and removable**
[LaunchDarkly](https://launchdarkly.com/) feature-flag code. A Copilot port of
the [launchdarkly](https://github.com/cheezy/launchdarkly) Claude Code plugin.

> **Status:** early scaffold (v0.1.0). The manifest and directory skeleton are in
> place; skills and the review agent are ported in subsequent tasks. This README
> is a stub and will be expanded once the plugin's capabilities land.

## What it will cover

- **Server-side Java SDK** and the **TypeScript SDKs** — Node server, browser
  client-side JS, and React.
- Structuring flag-gated code behind a **single removable boundary**.
- Always writing tests for **both the flag-on and flag-off branches**.

## License

[MIT](LICENSE) © Jeff Morgan
