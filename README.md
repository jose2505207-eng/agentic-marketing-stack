# Agentic Marketing Stack

This repository is an autonomous marketing agency built as three n8n workflows. Together they write a social media post every morning with GPT-4o, illustrate it with DALL·E 3, publish it to Instagram and Facebook through Buffer, answer incoming DMs with GPT-4o-mini, and alert a human when something breaks. The demo client is a fictional life insurance agency serving Spanish-speaking families in California.

The practical goal is to let one person run a client's social media desk without touching it day to day:

- publish a new, on-brand post every morning at 7 AM
- generate the matching image, a narration track, and a short video clip
- reply to customer DMs within minutes, in Spanish or English
- keep a record of every post and every conversation in Google Sheets
- get an email or Slack alert, ranked by severity, when a step fails

The workflows are sanitized. Every credential, token, and account ID is a `REPLACE_...` placeholder, so nothing here can post anywhere until you connect your own accounts.

![Agentic Marketing Stack: three n8n workflows — a daily content machine (GPT-4o copy, DALL·E 3 image, Buffer publish, Sheets log), a DM auto-responder that polls every 5 minutes, and an error watchdog that sends severity-ranked alerts](docs/assets/overview.png)

## The three workflows

### 1. Content machine

`workflows/demo_autonomous_content_machine.json` · 14 nodes · runs daily at 7 AM

| Step | Node | What happens |
|---|---|---|
| 1 | GPT-4o | Writes one post as strict JSON: hook, caption, call to action, headline, image prompt, video prompt, hashtags, topic. The prompt asks for a different topic and hook style each day so posts do not repeat. |
| 2 | Parse and validate | Rejects the run if the JSON is malformed or a required field is missing. Builds the Instagram caption (with hashtags), the Facebook caption, and a narration script. |
| 3 | DALL·E 3 | Generates a 1024×1024 HD image from the image prompt. |
| 4 | Buffer | Publishes the image and caption to three profiles: two Instagram and one Facebook. |
| 5 | Google Sheets | Logs the post when generation starts, then updates the row to `published` with the image link and Buffer IDs. |

Two more assets are produced alongside each post:

- **Narration:** ElevenLabs (`eleven_multilingual_v2`) reads the post aloud, and the MP3 is uploaded to Google Drive.
- **Video:** a 5-second image-to-video job is submitted to Kling through fal.ai, using the generated image and a motion prompt.

### 2. DM auto-responder

`workflows/dm_auto_responder_bot.json` · 6 nodes · polls every 5 minutes

1. Fetches the page's recent conversations from the Meta Graph API.
2. Keeps only messages that came from a customer in the last 5 minutes.
3. GPT-4o-mini drafts a reply of under 80 words, in Spanish by default or in English if the customer wrote in English.
4. Sends the reply through the Meta API.
5. Logs the customer message and the reply to a `DM_Log` sheet.

### 3. Error watchdog

`workflows/error_notification_system.json` · 4 nodes · fires when the content machine fails

It reads which node failed, assigns a severity, and sends the details (node, error message, execution ID, and what to do next) by email and, optionally, to Slack.

| Failed step | Severity | Why |
|---|---|---|
| GPT-4o copy | CRITICAL | No content was generated |
| Buffer publish | HIGH | Posts were not published |
| DALL·E 3 image | MEDIUM | No image was generated |
| ElevenLabs narration | LOW | The post can still go out without audio |

`workflows/demo_full_agency_pipeline.json` bundles all three workflows in one file.

## Guardrails

Letting an LLM talk to customers and publish on a brand's behalf needs limits. These are built into the workflows:

- **Structured output only.** GPT-4o must return JSON in a fixed shape, and the next node validates it before any image is generated or anything is posted.
- **No prices or coverage amounts.** The DM bot is told it is not a licensed agent. Pricing questions are redirected to a free consultation with a human.
- **No pretending to be human.** If a customer asks, the bot says it is an assistant for the agency.
- **No silent failures.** Any failed run produces an alert that names the step and the severity.

## Run it yourself

1. Install [n8n](https://docs.n8n.io/hosting/) (self-hosted).
2. In n8n, choose **Import from File** and import the workflow JSON files from `workflows/`.
3. Create credentials in n8n for OpenAI, Google Sheets, Google Drive, ElevenLabs, Buffer, and SMTP, then select them on the matching nodes.
4. Replace the remaining placeholders inside the nodes:

| Placeholder | Where it comes from |
|---|---|
| `REPLACE_SHEET_ID`, `REPLACE_SHEET_NAME` | The Google Sheet used as the content log |
| `REPLACE_DRIVE_FOLDER_ID` | The Google Drive folder for narration files |
| `REPLACE_BUFFER_PROFILE_IG1`, `_IG2`, `_FB` | Your Buffer profile IDs |
| `REPLACE_VOICE_ID` | An ElevenLabs voice |
| `REPLACE_WITH_YOUR_FAL_API_KEY` | A fal.ai API key (Kling video) |
| `REPLACE_PAGE_ID`, `REPLACE_PAGE_ACCESS_TOKEN` | Your Meta page and its access token |
| `REPLACE_PHONE` | The agency phone number the DM bot hands out |
| `REPLACE_WITH_WORKFLOW_1_ID` | The n8n ID of the content machine, so the watchdog can watch it |
| `REPLACE_WITH_YOUR_EMAIL`, `REPLACE_WITH_SLACK_WEBHOOK_URL` | Where alerts go |

5. Activate the workflows.

## Tech stack

| Layer | Tools |
|---|---|
| Orchestration | n8n (self-hosted) |
| Text | OpenAI GPT-4o, GPT-4o-mini |
| Image | DALL·E 3 |
| Video | Kling image-to-video via fal.ai |
| Voice | ElevenLabs |
| Publishing | Buffer API (Instagram, Facebook) |
| Messaging | Meta Graph API |
| State and logs | Google Sheets, Google Drive |
| Alerts | SMTP email, Slack webhook |

## Status and limitations

This is a working prototype, tested on personal accounts before onboarding pilot clients.

- The published post uses the still image. The video job is submitted to fal.ai, but the finished clip is not yet fetched or attached to the post.
- The DM bot answers whatever arrived in the last 5 minutes. It does not yet track which messages it has already answered, so a late or overlapping run can miss a message or answer it twice.
- The brand voice, audience, and offer live inside the GPT prompts. Serving a second client means duplicating the workflows and editing those prompts.
