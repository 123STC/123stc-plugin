# 123STC

Skills for retailers who run their solar and battery jobs in [123STC](https://123stc.com.au). They work with the 123STC connector, which this plugin adds, so you can create jobs, follow them through to payment and understand their certificate claims from a conversation.

## What it does

- **Create a job from a quote.** Paste a quote, a spec sheet or sales notes. Claude checks every panel, inverter and battery against the Clean Energy Council approved list, shows you the job it will create, and creates it in 123STC as a draft once you say go.
- **Review your jobs.** Ask what changed since yesterday, or what needs your attention. Claude lists status, claim and payment changes, open requests for information, rejected claims and draft jobs with installs coming up.
- **Find out why a job is stuck.** Ask why a job can't be submitted, why a photo or serial scan keeps failing, or why a declaration won't send. Claude lists what is blocking it, explains each problem, and says whether you, the installer or 123STC support can fix it. For support, it drafts the request for you.
- **Explain a claim.** Ask about a job by its 123STC reference (such as STC-01042) or your own job number. Claude explains its status and each claim side (solar and battery STCs, BESS PRCs), what is holding it up and what to do next.

## How to use it

1. Install the plugin, then connect the 123STC connector under **Connectors** and sign in with your 123STC account.
2. If you belong to more than one organisation, Claude asks which one to work in.
3. Ask in your own words, for example "Create a job from this quote", "What changed on my jobs since Monday?", "Why can't STC-01042 be submitted?" or "Why hasn't STC-01042 been paid?".

Claude always shows you what it will send and waits for your go-ahead before it creates or changes a job.

## What data it sends

The skills are instructions only: they send nothing themselves. The connector they use reads and writes your organisation's 123STC jobs as you, through `https://mcp.123stc.com.au/mcp`, after you sign in. That includes job details, homeowner name, email and phone, installation addresses, installers, and claim and payment status. For a stuck job it also reads task and evidence check results, the installer's app version and declaration signing status, but never photos or serial numbers. Payment amounts are shown only to roles that can see them in 123STC. See the [123STC privacy policy](https://123stc.com.au/privacy) for how 123STC handles this data.

## Support

Connector setup help is at [123stc.com.au/ai-connector](https://123stc.com.au/ai-connector). Email admin@123stc.com.au.
