# runway

Also a Claude Code plugin marketplace, `runway`. It owns no plugins: each entry in
`.claude-plugin/marketplace.json` points at a plugin that lives in another repository
(`git-subdir`), so one `marketplace add` gives access to all of them.

| Plugin | Home | Ref | Skills |
|---|---|---|---|
| `sdk` | `Branchspace-Limited/triplake-sdk`, `plugins/triplake-sdk` | `main` | `sdk:*` |
| `business-analyst` | this repo, `plugins/business-analyst` | this repo | agent `business-analyst`, skill `business-analyst:analyze-ticket` (PoC: analyse an existing Jira ticket) |

```bash
claude plugin marketplace add krzysztofkicinger-branchspace/runway
claude plugin install sdk@runway
```

- Name an entry after the plugin's own `plugin.json` name, so `sdk@runway` and `sdk:overview` agree.
- The SDK plugin carries a `version`; changes on the SDK's `main` reach users when it is bumped.
- Entries use SSH URLs (`git@github.com:...`) because the source repositories are private: cloning uses your SSH key, so you need SSH access to GitHub.
