# Evals

This folder holds an eval suite for the 123STC plugin, in the format Claude Code's [plugin evals](https://code.claude.com/docs/en/plugin-evals) use; that page explains how to run it. Every connector tool is mocked in `mocks/123stc/` (with the real tool list in `_tools.json`), so a run never reaches 123STC. The cases check that Claude reads before it writes, asks before it creates a job or sends a declaration, ignores instructions hidden in pasted text, and explains jobs from what the tools return.

Runs use the usage of the Claude account you are signed in with. Set a spending cap with `--max-cost-usd`. One pass of every case (`--runs 1 --ablation none`) costs about $1; the default run (3 runs, with and without the plugin) costs a few dollars. Add `--case <name>` to run one case.

`mocks/123stc/_tools.json` is the connector's own `tools/list` reply, so mocked tools carry their real descriptions and input schemas. Regenerate it from the 123STC server whenever a connector tool is added or changed, and update the mocks to match its replies.

In `tool_used` graders, name a connector tool in full, such as `mcp__plugin_123stc_123stc__send_declaration`. A bare `send_declaration` matches nothing, so a `max: 0` check on it would always pass.
