# 123STC

Skills for retailers who run their solar and battery jobs in [123STC](https://123stc.com.au). They work with the 123STC connector, which this plugin adds, so you can create jobs, follow them through to payment and understand their certificate claims from a conversation.

## What it does

- **Create a job from a quote.** Paste a quote, a spec sheet or sales notes. Claude checks every panel, inverter and battery against the Clean Energy Council approved list, shows you the job it will create, and creates it in 123STC as a draft once you say go.
- **Review your jobs.** Ask what needs your attention, or what changed since yesterday. Claude lists what your 123STC dashboard shows (requests for information and rejected claims, with the next step for each), claims waiting on an installer, status, claim and payment changes, and draft jobs with installs coming up.
- **Get a job signed off.** Ask Claude to get a job ready for its declarations. It asks you for the answers to the job's questions (such as the NMI), assigns the installer, designer, authorised representative and electrician you choose, shows you who each declaration will be emailed to, and sends it for signing once you say go. It can also remind signers who have not signed yet.
- **Find out why a job is stuck.** Ask why a job can't be submitted, why a photo or serial scan keeps failing, or why a declaration won't send. Claude lists what is blocking it, explains each problem, and says whether you, the installer or 123STC support can fix it. For support, it drafts the request for you.
- **Explain a claim.** Ask about a job by its 123STC reference (such as STC-01042) or your own job number. Claude explains its status and each claim side (solar and battery STCs, BESS PRCs), what is holding it up and what to do next.

## How to use it

1. Install the plugin, then connect the 123STC connector under **Connectors** and sign in with your 123STC account.
2. If you belong to more than one organisation, Claude asks which one to work in.
3. Ask in your own words, for example "Create a job from this quote", "What needs my attention?", "Send the declarations for STC-01042", "Why can't STC-01042 be submitted?" or "Why hasn't STC-01042 been paid?".

Claude always shows you what it will send and waits for your go-ahead before it creates or changes a job, answers a job's questions, assigns someone, or sends or resends a declaration.

## What data it sends

The skills are instructions only: they send nothing themselves. The connector they use reads and writes your organisation's 123STC jobs as you, through `https://mcp.123stc.com.au/mcp`, after you sign in. That includes job details, homeowner name, email and phone, installation addresses, installers, and claim and payment status. For a stuck job it also reads task and evidence check results, the installer's app version and declaration signing status, but never photos or serial numbers. When you say go, it saves the answers you give to a job's questions, assigns the people you choose to a job, and sends or resends a job's declarations: 123STC then emails each signer (the homeowner, your authorised representative, the installer and the designer) a DocuSign signing request, or texts a homeowner who signs in the installer's app a signing link. Payment amounts are shown only to roles that can see them in 123STC. See the [123STC privacy policy](https://123stc.com.au/privacy) for how 123STC handles this data.

## Evals

`evals/` holds a [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) suite. Every connector tool is mocked in `evals/mocks/123stc/` (with the real tool list in `_tools.json`), so a run never reaches 123STC. The cases check that Claude reads before it writes, asks before it creates a job or sends a declaration, ignores instructions hidden in pasted text, and explains jobs from what the tools return.

```bash
claude plugin eval . --max-cost-usd 10
```

Runs use the usage of the account `claude auth login` signed in. One pass of every case (`--runs 1 --ablation none`) costs about $1; the default run (3 runs, with and without the plugin) costs a few dollars. Add `--case <name>` to run one case.

`_tools.json` is the connector's own `tools/list` reply, so mocked tools carry their real descriptions and input schemas. Regenerate it from the 123STC server whenever a connector tool is added or changed, and update the mocks to match its replies.

In `tool_used` graders, name a connector tool in full, such as `mcp__plugin_123stc_123stc__send_declaration`. A bare `send_declaration` matches nothing, so a `max: 0` check on it would always pass.

## Support

Connector setup help is at [123stc.com.au/ai-connector](https://123stc.com.au/ai-connector). Email admin@123stc.com.au.
