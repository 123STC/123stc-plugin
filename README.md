# 123STC

Skills for retailers who run their solar and battery jobs in [123STC](https://123stc.com.au). They work with the 123STC connector, which this plugin adds, so you can create jobs, follow them through to payment and understand their certificate claims from a conversation.

## What it does

- **Create a job from a quote.** Paste a quote, a spec sheet or sales notes. Claude checks every panel, inverter and battery against the Clean Energy Council approved list, shows you the job it will create, and creates it in 123STC as a draft once you say go.
- **Review your jobs.** Ask what needs your attention, or what changed since yesterday. Claude lists what your 123STC dashboard shows (requests for information and rejected claims, with the next step for each), claims waiting on an installer, status, claim and payment changes, and draft jobs with installs coming up.
- **Get a job signed off.** Ask Claude to get a job ready for its declarations. It asks you for the answers to the job's questions (such as the NMI), assigns the installer, designer, authorised representative and electrician you choose, shows you who each declaration will be emailed to, and sends it for signing once you say go. It can also remind signers who have not signed yet.
- **Onboard a tradie.** Give Claude an installer's, designer's, electrician's or authorised representative's details. It shows you what it will add, adds them to 123STC once you say go, and follows their accreditation and licence checks and the text 123STC sends them until they are verified. Ask why someone isn't verified and it says what is holding them up and who can fix it.
- **Find out why a job is stuck.** Ask why a job can't be submitted, why a photo or serial scan keeps failing, or why a declaration won't send. Claude lists what is blocking it, explains each problem, and says whether you, the installer or 123STC support can fix it. For support, it drafts the request for you.
- **Explain a claim.** Ask about a job by its 123STC reference (such as STC-01042) or your own job number. Claude explains its status and each claim side (solar and battery STCs, BESS PRCs), what is holding it up and what to do next.

## How to use it

1. Install the plugin, then connect the 123STC connector under **Connectors** and sign in with your 123STC account.
2. If you belong to more than one organisation, Claude asks which one to work in.
3. Ask in your own words, for example "Create a job from this quote", "What needs my attention?", "Send the declarations for STC-01042", "Add Sam Lee as an installer", "Why can't STC-01042 be submitted?" or "Why hasn't STC-01042 been paid?".

Claude always shows you what it will send and waits for your go-ahead before it creates or changes a job, answers a job's questions, assigns someone, adds a person, or sends a declaration or an onboarding text.

## What data it sends

The skills are instructions only: they send nothing themselves. The connector they use reads and writes your organisation's 123STC jobs as you, through `https://mcp.123stc.com.au/mcp`, after you sign in. That includes job details, homeowner name, email and phone, installation addresses, installers, and claim and payment status. For people in your organisation it reads their name, email, mobile and roles, their accreditation and licence numbers, expiry dates and check results (never the name held on the accreditation or licence register), and their onboarding status. For a stuck job it also reads task and evidence check results, the installer's app version and declaration signing status, but never photos or serial numbers. When you say go, it saves the answers you give to a job's questions, assigns the people you choose to a job, adds the people you describe, with their address and credentials (123STC then checks their credentials and texts them an onboarding code), sends a person's onboarding text again, and sends or resends a job's declarations: 123STC then emails each signer (the homeowner, your authorised representative, the installer and the designer) a DocuSign signing request, or texts a homeowner who signs in the installer's app a signing link. Payment amounts are shown only to roles that can see them in 123STC. See the [123STC privacy policy](https://123stc.com.au/privacy) for how 123STC handles this data.

## Development

The eval suite and how to run it are described in [evals/README.md](evals/README.md).

## Support

Connector setup help is at [123stc.com.au/ai-connector](https://123stc.com.au/ai-connector). Email admin@123stc.com.au.
