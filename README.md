# Agentic Marketing Stack

n8n-based agent workflows for autonomous content generation, social media DM handling, and multi-channel posting. Built to test how far agent stacks can go in delivering real client work end-to-end.

## Workflows

### DM Auto-Responder Bot
Polls Meta API every 5 min for new Instagram/Facebook DMs, filters unanswered ones, generates contextual replies with GPT-4o-mini, and sends back via Meta API.

### Daily Content Pipeline
Runs at 7 AM daily:
1. Fetches content briefs from Google Sheets
2. GPT-4o generates copy variants
3. DALL-E 3 generates matching imagery
4. Creatomate composes final assets
5. Posts via upload API to scheduled buffer
6. Logs results back to Sheets
7. On failure: alerts via email and WhatsApp

### Error Notification System
Centralized error handling — formats workflow errors and routes to email + WhatsApp.

## Stack
- Orchestration: n8n (self-hosted)
- LLM: OpenAI GPT-4o, GPT-4o-mini
- Image gen: DALL-E 3
- Composition: Creatomate
- Channels: Meta Graph API (IG/FB), WhatsApp Cloud API
- State: Google Sheets

## Status
Active development. Currently testing on personal accounts before onboarding pilot clients.
