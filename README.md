# Reply Agent: Instantly + HeyReach v4

## Overview

An AI-powered reply classification and response agent for both Instantly email and HeyReach LinkedIn campaigns. When a prospect replies, the workflow normalizes the data, classifies the reply using Claude Sonnet (interested, not interested, out of office, meeting request, stop request), and routes to the appropriate action: auto-reply, meeting scheduling with calendar slot fetching, stop/unsubscribe handling, OOO logging, or human review escalation. It supports both email and LinkedIn channels with channel-specific response methods.

## How It Works

```
Instantly/HeyReach Reply Webhook -> Normalize -> Classify Reply (Claude Sonnet) -> Route by action:
  - Meeting Requested -> Fetch calendar slots -> Compose reply with times -> Send via Instantly/HeyReach
  - Auto Reply -> Generate and send response
  - Stop -> Stop lead + notify
  - OOO -> Log out-of-office
  - Human Review -> Send notification email
```

## Integrations

- **Instantly** - Email reply webhook, auto-reply, lead stop
- **HeyReach** - LinkedIn reply webhook and response
- **Anthropic Claude (Sonnet)** - Reply classification and response generation
- **Google Calendar** - Available slot fetching for meeting requests

## Setup

1. Import `Reply_Agent_Instantly_HeyReach_v4.json` into your n8n instance.
2. Configure credentials for Instantly, HeyReach, Anthropic, and Google Calendar.
3. Register webhook URLs in Instantly and HeyReach.
4. Activate the workflow.
