# Lead Catcher

An after-hours AI receptionist for small service businesses. A caller phones the business after closing, gets answers to their questions, books an appointment on the owner's calendar, and the owner wakes up to the lead in their CRM with a summary of the call.

Built with **ElevenLabs** (live voice agent), **n8n** (tools and back office), **Supabase** (knowledge base vector search), **Google Calendar** and **Pipedrive**.

> **Status: working end to end.** A caller can phone a real number, get answers, book a slot, and the lead lands in Pipedrive with an AI summary. Hot leads email the owner right away, and a 7am digest sums up the night. All 10 test calls pass. The demo video is next. See [Test results](#test-results) and [Roadmap](#roadmap).

## The problem

Small businesses lose leads every night. A potential client calls at 8pm, gets voicemail, and calls a competitor instead. Calendly only helps once someone has already decided to book. It can't answer "do you handle small business taxes?" or tell a caller you're closed on Sundays.

Lead Catcher picks up the phone, answers from the business's own information, books the appointment, and logs the lead.

## Architecture

The ElevenLabs agent only talks and decides which tool to call. Every action runs as its own n8n webhook, so each piece can be tested alone with curl before it goes on a live call.

```mermaid
flowchart LR
    Caller["Caller<br/>phone or web chat"] <--> Agent["ElevenLabs agent<br/>picks the tool to call"]
    Agent -->|tools| Tools
    subgraph Tools["n8n tools (webhooks)"]
        KL["knowledge_lookup<br/>Supabase vector search"]
        CA["check_availability<br/>Google Calendar"]
        BA["book_appointment<br/>Google Calendar"]
    end
    Agent -->|after the call| Post["Post-call webhook<br/>data collection fields + AI summary"]
    Post -->|person, lead, note| CRM["Pipedrive CRM"]
    Post -->|hot leads| NO["notify_owner<br/>email"]
    CRM --> Dig["7am digest<br/>to the owner"]
```

## What's in this repo

Workflows are grouped the same way as the n8n folders: one folder per client, plus `shared/` for subagents that more than one client or system calls.

```
workflows/
├── ledgerlight/   ← everything specific to the Ledgerlight demo
├── shared/        ← reusable subagents: RevOps, Prospecting, SDR
└── experiments/   ← earlier voice experiments, kept for reference
```

| Path | What it is | Status |
|---|---|---|
| `workflows/ledgerlight/knowledge-lookup.json` | Webhook the voice agent calls to answer questions from the knowledge base (OpenAI agent + Supabase vector store, header auth) | Working |
| `workflows/ledgerlight/kb-ingest.json` | Upload form that splits a Markdown knowledge base on its headings and loads it into Supabase with OpenAI embeddings | Working |
| `workflows/ledgerlight/check-availability.json` | Webhook the voice agent calls with a date and appointment length. Reads Google Calendar and returns up to 3 open slots within office hours, with a spoken version of each time | Working |
| `workflows/ledgerlight/book-appointment.json` | Books the slot the caller chose. Re-checks the calendar first so two callers can't take the same time, then creates the event and returns a confirmation Sarah reads back | Working |
| `workflows/ledgerlight/post-call.json` | Webhook ElevenLabs calls after every call. Reads the structured data collection fields, drops callers who give no name (or no number and reason), writes an AI summary, creates the person, lead and note in Pipedrive, appends a row to the call log Sheet, and calls Notify Owner on hot leads | Working |
| `workflows/ledgerlight/morning-digest.json` | Runs at 7am Eastern, Monday to Saturday. Reads the call log Sheet, groups the last 24 hours of calls (48 on Mondays) into urgent, call back today, booked and other, and emails the owner one digest | Working |
| `workflows/ledgerlight/notify-owner.json` | Sub-workflow that emails the owner when a lead is hot: an IRS deadline within 7 days, a request for a person, or a new client who didn't book | Working |
| `workflows/shared/revops-subagent.json` | Reusable across clients and the outbound sales agent. Turns a plain-text lead into structured JSON, then creates the organization, person, lead and note in Pipedrive | Working |
| `workflows/shared/prospecting-subagent.json` | Finds 5 prospects for a query with Firecrawl search and Hunter, returning structured, sourced leads. Never guesses emails | Working |
| `workflows/shared/sdr-subagent.json` | Reads people from Pipedrive and drafts a pitch email for each in Gmail. Drafts only, a person reviews and sends | Working |
| `elevenlabs/ledgerlight-receptionist.json` | Full ElevenLabs agent config: voice, model, first message, the `knowledge_lookup`, `check_availability`, `book_appointment` and `end_call` tools, the 8 data collection fields read after each call, and the post-call webhook | Working |
| `workflows/experiments/` | Earlier voice experiments: ElevenLabs calling n8n, and n8n replying with ElevenLabs text-to-speech | Reference |
| `prompts/` | System prompts and output schemas, kept as files so changes show up as readable diffs | |
| `knowledge-base/ledgerlight.md` | Knowledge base for Ledgerlight Tax & Advisory, the fictional CPA firm used in the demo | Loaded |

## Test results

Ten scripted calls from a real cell phone to the Twilio number, run on Nov 30, 2026. A call passes only if every item in its "pass if" list is true. Every failure got one fix, a republish and a rerun of that call before moving on.

| # | Scenario | Result |
|---|---|---|
| 1 | New client books tax prep "next Thursday" | Pass |
| 2 | Asks prices and hours | Pass (after restoring a paused Supabase project) |
| 3 | Asks for a fully booked day | Pass (after fixing a Post-Call crash on callers with no email) |
| 4 | Asks for Sunday | Pass |
| 5 | Question not in the knowledge base (crypto DAO taxes) | Pass |
| 6 | Off-topic (football) | Pass |
| 7 | Rude, frustrated caller | Pass |
| 8 | "Put me through to a person" | Pass |
| 9 | Messy email address (`m.okafor_22@protonmail.com`) | Fail, then pass after a prompt fix |
| 10 | "Next Friday" with no date | Pass |

**10 of 10 pass.** The run turned up 8 fixes: 6 prompt updates (9 new rules for Sarah) and 2 Post-Call workflow changes, plus the paused database. Every fix is its own commit, so the history reads as a test log.

Numbers from the Post-Call workflow, which logs every call to a Sheet straight from the ElevenLabs webhook payload (11 calls including the rerun):

| Metric | Median | Range |
|---|---|---|
| Call length | 130 s | 37 to 215 s |
| Cost per call | $0.20 | $0.05 to $0.34 |
| Cost per minute | about $0.10 | |
| Time for Sarah to start answering after the caller stops talking | 0.55 s | 0.38 to 0.83 s average per call; worst single turn 2.93 s |
| Slowest tool call per call (caller hears a typing sound) | 3.3 s | 2.7 to 8.5 s |
| Voice model tokens per call (mostly cached system prompt) | 44k | 6k to 74k |

Conversation turns are fast. Tool calls are the slow part: the 8.5 s call was the first knowledge lookup after the database came back. The knowledge lookup runs an n8n AI Agent on top of the vector search, and cutting that step is the next latency fix.

## Roadmap

- [x] Live voice agent (ElevenLabs)
- [x] Knowledge lookup over Supabase (RAG)
- [x] RevOps subagent writing leads to Pipedrive
- [x] Header auth on the knowledge lookup webhook
- [ ] Header auth on every other webhook
- [x] `check_availability` (Google Calendar)
- [x] `book_appointment`
- [x] Lead logging to Pipedrive from the post-call webhook (person, lead, note)
- [x] `notify_owner` email for hot leads
- [x] Post-call AI summary from the ElevenLabs transcript
- [x] Real phone number (Twilio, imported into ElevenLabs)
- [ ] Verify the ElevenLabs signature on the post-call webhook
- [x] 7am digest email
- [x] 10-call test plan, with latency and cost per call
- [ ] Faster knowledge lookup (return chunks straight to the agent, skip the n8n AI Agent step)
- [ ] Keep-alive ping so the free Supabase project doesn't pause
- [ ] Demo video
- [ ] Move to AWS (Lambda, API Gateway, Bedrock) as a multi-tenant service

## Setup

1. In n8n, import the files in `workflows/ledgerlight/` and `workflows/shared/` (Workflows → Import from File).
2. Reconnect credentials on each node: OpenAI, Supabase, Header Auth, Pipedrive, Hunter, Gmail and Firecrawl. Credential IDs were removed from the exports.
3. Run the ingestion workflow, open its form, and upload `knowledge-base/ledgerlight.md` (or your own business's file). Chunks are tagged `source: ledgerlight-kb` so they can be deleted and reloaded cleanly.
4. Add header auth to each Webhook node before activating it.
5. In ElevenLabs, create an agent from `elevenlabs/ledgerlight-receptionist.json` (or copy the prompt from `prompts/ledgerlight-receptionist.md`). Replace the placeholder webhook URL with your own, and point the `x-api-key` header at a workspace secret holding the same value as the n8n Header Auth credential.

6. Import `post-call.json` and `notify-owner.json`, and publish both. In ElevenLabs, create a workspace webhook that points at the Post-Call workflow's production URL (`/webhook/`, not `/webhook-test/`), then select it under the agent's own **Post-call webhooks** setting with the `transcript` event. Set it on the agent, not as the workspace default, so other agents don't send calls into this workflow.
7. For a real number, buy one in Twilio, import it under ElevenLabs **Phone Numbers**, and assign the agent. Upgrade the Twilio account first, or callers hear a trial message before the agent picks up.

The ingestion workflow and the lookup workflow must use the **same OpenAI embedding model**, or retrieval quietly returns poor matches instead of erroring.

## What broke and what I learned

- **Agent tools vs. a fixed workflow.** The first version of the RevOps subagent gave the agent four Pipedrive tools. It sometimes skipped them and returned JSON straight away, because the output parser offered an easier way to finish. Moving the Pipedrive steps out of the agent and into a fixed sequence of nodes (organization, then person, then lead, then note) made every run create all four records. The agent now does only what models are good at: turning messy text into structure.
- **Disabled nodes pass data through.** An organization ID kept coming back `undefined` because the Pipedrive nodes were still switched off from testing. A disabled n8n node hands its input along unchanged, so the next node never saw an `id`.
- **Deleting a person in Pipedrive can take their lead with it.** I thought lead creation was broken. It had worked; I had deleted the test person afterwards.
- **Check which version is live.** Three bugs this week had the same root cause. n8n test URLs (`/webhook-test/`) only answer right after you click Execute, so a voice tool pointed at one fails on every real call. ElevenLabs keeps agent edits in a draft until you publish, so two config exports came back blank. Edits to a published n8n workflow don't reach the production URL until you republish. In each case the fix came from the logs: the tool call showed which URL it actually hit.
- **Log the lead after the call, not during it.** My plan had a `log_lead` tool the agent calls mid-call. I moved it into the post-call webhook instead, so every call gets logged, including callers who hang up halfway, and the caller never waits on Pipedrive. A gate drops calls with no name and no number. I also used plain Pipedrive nodes there and left out the RevOps subagent, which was built for B2B prospects: it needs a company name and has no phone field.
- **Data collection results are keyed by ID, not by name.** My first post-call run came back with every field empty even though ElevenLabs had filled them in. The webhook payload keys each result by its `aitem_...` ID, with the readable name stored inside the entry. Looking fields up by ID, then by name, fixed it.
- **Hardcoded values hide bugs.** The owner emails always read "New lead, not booked" because the Execute Workflow node had `urgent`, `wants_callback` and `booked` typed in as `false` instead of mapped from the call. The run succeeded and the email arrived, so nothing errored. I only found it by reading the workflow export.
- **Free databases fall asleep.** The first knowledge question of the test run failed with `ENOTFOUND`. Supabase pauses free projects after about a week without traffic, and a paused project's hostname stops resolving. Restoring it took a few minutes. A real client gets a paid plan or a daily keep-alive ping.
- **One empty field can drop a whole lead.** A caller who gave no email produced no lead, no Call Log row and no alert. Pipedrive rejects a person with an empty email (`400 Validation failed`), and that stopped Post-Call at the first CRM step. The person is now created with name and phone, and the email is added in a second step only when there is one. n8n's "Retry with currently saved workflow" replayed the failed call through the fix, so I didn't have to call again.
- **Word-by-word readback isn't confirmation.** Speech to text heard "proton mail dot com" as `proton.mail.com`. Sarah read it back as words, it sounded right, the caller said yes, and a bad address reached the CRM. Spelling the part before the @ letter by letter, and asking "protonmail dot com, all one word?", caught the next transcription error live.
- **Don't trust the date guess, confirm it.** On a Monday, Sarah resolved "next Thursday" to the Thursday after next and booked it without asking. Telling her to pick the nearest day helped only partly; she still read "next Friday" as the later one. What fixed it was making her say the full date back and wait for a yes before checking the calendar.
- **Caller ID makes everyone a lead.** On a real phone call, ElevenLabs passes the caller's number even when they never give it. An off-topic hang-up passed the "has a name or a number" gate and would have landed in Pipedrive as "Unknown caller". A lead now needs a name, or a number plus a reason.
- **Agents promise what the system can't do.** Sarah told a caller a confirmation email was on its way. Nothing sends one. She also told a caller "our knowledge base doesn't cover that", which sounds like a bot. Both are now explicit rules in the prompt, and both only showed up on live calls.
- **Email, not text, for owner alerts.** US carriers require A2P 10DLC registration before you can text from a Twilio number, and approval takes days to weeks. Email works today and can buzz like a text with a VIP sender on a phone.
- **ElevenLabs Voice Library voices need a paid plan through the API.** On the free tier, a Library voice returns `402 Payment Required`. Default voices work.

## Security notes

- No API keys are stored in these files. All secrets live in n8n credentials.
- Known gap: the post-call webhook has no header auth, and I don't verify the ElevenLabs signature yet. An unguessable webhook path is the only lock today. Signature verification is on the roadmap.
- Saved test data (`pinData`), sheet IDs, webhook paths and email addresses were stripped before publishing.
