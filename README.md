# runway

Also a Claude Code plugin marketplace, `runway`. It owns no plugins: each entry in
`.claude-plugin/marketplace.json` points at a plugin that lives in another repository
(`git-subdir`), so one `marketplace add` gives access to all of them.

| Plugin | Home | Ref | Skills |
|---|---|---|---|
| `sdk` | `Branchspace-Limited/triplake-sdk`, `plugins/triplake-sdk` | `main` | `sdk:*` |

```bash
claude plugin marketplace add krzysztofkicinger-branchspace/runway
claude plugin install sdk@runway
```

- Name an entry after the plugin's own `plugin.json` name, so `sdk@runway` and `sdk:overview` agree.
- The SDK plugin carries a `version`; changes on the SDK's `main` reach users when it is bumped.
- Cloning uses your git credentials over HTTPS. For SSH, run `gh auth setup-git`.
