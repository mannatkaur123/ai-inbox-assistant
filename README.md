# AI Inbox Assistant

**An n8n automation that triages every new Gmail message with AI, drafts replies in the thread, and sends a morning digest, without ever sending an email on its own.**

[▶ Watch the demo](DEMO_VIDEO_LINK) · [Portfolio](https://mannatkaur123.github.io)

![Labeled inbox](screenshots/inbox-labels.png)

## What it does

1. **Triage:** within a minute of arriving, each email is classified by an LLM as **Urgent**, **Needs Reply**, **FYI** or **Low** and gets the matching Gmail label.
2. **Draft:** for Urgent and Needs Reply emails, it writes a short, natural reply and saves it as a draft **in the same thread**. Where it would otherwise have to guess a fact, it leaves a `[PLACEHOLDER]` instead.
3. **Digest:** every morning at 7am, it emails a scannable summary of the last 24 hours: what to do today, what's waiting on a reply, and what's FYI.
4. **Optional auto-archive:** Low-priority mail (newsletters, promotions) can skip the inbox entirely.

| Labeled inbox | Drafted reply | Morning digest |
|---|---|---|
| ![](screenshots/inbox-labels.png) | ![](screenshots/draft-reply.png) | ![](screenshots/digest.png) |

![n8n workflow](screenshots/workflow.png)

## Design decisions

- **Structured output, not free text.** The classifier returns JSON (`priority`, `reason`, `draft_reply`) through a structured output parser, so routing never depends on parsing prose.
- **Never sends.** Replies are drafts only: the AI writes and I decide.
- **No invented facts.** The prompt forbids making up dates, prices or commitments and uses placeholders instead.
- **Easy to tune.** The priority rules are plain English in one prompt, so changing behaviour is a one-line edit.

## Tech stack

n8n · Gmail API · OpenAI API (gpt-4o-mini) · LLM structured output · prompt design

## Run it yourself

1. In Gmail, create the labels `AI/Urgent`, `AI/Needs Reply`, `AI/FYI`, `AI/Low`
2. Import `workflows/inbox-zero-assistant.json` into n8n
3. Connect Gmail and OpenAI credentials and pick a label in each **Label:** node
4. Put your email address in **Send Digest**, test with one email, then publish

## What I'd build next

- **Write in my voice:** give the model examples of my past sent emails so drafts match my tone
- Calendar awareness, so meeting requests get replies that suggest real free times
- A weekly report on response times and inbox volume
