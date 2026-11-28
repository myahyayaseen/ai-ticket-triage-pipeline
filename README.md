# AI-Powered Support Ticket Triage Pipeline

An automated workflow that ingests support tickets, classifies severity using Google's Gemini AI, logs every ticket for audit purposes, and sends real-time Slack alerts for critical (P1) issues.

## Problem This Solves

Technical support teams spend significant time manually triaging incoming tickets, reading each one, judging severity, and deciding who to escalate to. This project automates that judgment-based first pass using an LLM, while maintaining a full audit trail and routing only truly urgent issues to a live alert channel.

## Architecture
Webhook (ticket in)
-> Google Gemini (AI classifies severity + reasoning)
-> JavaScript Code node (parses + validates AI output, graceful error handling)
-> branches into TWO parallel paths:
- Airtable (logs EVERY ticket - audit trail)
- If node (severity check)
- true (P1)  -> Slack alert to #system-alerts
- false (P2/P3) -> logged only, no alert

## Tools & APIs Used

- **n8n** (self-hosted via Docker, with an external Python/JS task runner container)
- **Google Gemini API** - AI-based ticket classification and reasoning
- **Slack API** - real-time alerting via a scoped OAuth Bot Token
- **Airtable API** - lightweight database for full ticket audit logging
- **JavaScript** - response parsing, validation, and error handling

## Key Engineering Decisions

- **Structured, validated AI output**: The Gemini prompt forces JSON-only responses with a specific schema (severity, product/topic, reasoning). A dedicated parsing step strips markdown formatting Gemini sometimes adds, then validates the result.
- **Graceful failure handling**: If Gemini's response isn't valid JSON (which does happen), the pipeline doesn't crash. It falls back to a `parse_success: false` object containing the raw text and the specific error, fully auditable, nothing silently lost.
- **Full audit trail**: Every ticket is logged to Airtable regardless of severity, not just the urgent ones, mirroring real compliance/traceability requirements.
- **Least-privilege API access**: Slack integration uses a dedicated Bot App with only the `chat:write` scope it needs, not a personal account token.

## Setup

1. Self-host n8n via Docker Compose (see `docker-compose.yml`)
2. Import `workflow.json` into n8n
3. Configure credentials: Google Gemini API key, Slack Bot Token, Airtable Personal Access Token
4. Update the Airtable Base/Table IDs and Slack channel name to match your own setup

## What I'd Add for Production

- Rate limiting / retry logic on the Gemini API call
- PII scrubbing before logging customer data to Airtable
- Monitoring/alerting on pipeline failures (not just ticket severity)
- Automated tests for the JavaScript parsing logic
- Moving secrets to a proper secrets manager instead of n8n's built-in credential store

## Demo

- [P1 Critical Alert Demo](./demo-p1-critical-alert-480p.mov) - shows an urgent ticket triggering a real-time Slack alert
- [P2 Non-Critical Demo](./demo-p2-no-alert-480p.mov) - shows a routine ticket logged to Airtable without triggering an alert
