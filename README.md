# Meeting Intelligence Engine

Live: https://meeting-intelligence-engine-clean.vercel.app

Standalone Next.js app. Enter a company name, describe your context, pick stakeholders, and get back a complete pre-call brief: sentiment, ranked next steps, stakeholder LinkedIn links, and a follow-up email draft. Optionally syncs a contact to HubSpot CRM.

Powered by Claude (claude-sonnet-4-5), Upstash Redis (rate limiting), and optionally HubSpot.

## Setup

```bash
cp .env.local.example .env.local
# fill in your keys
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key |
| `APP_ACCESS_TOKEN` | No | Shared secret for the access gate (see below) |
| `KV_REST_API_URL` | No | Upstash Redis REST URL — enables rate limiting |
| `KV_REST_API_TOKEN` | No | Upstash Redis REST token |
| `RATE_LIMIT_DAILY` | No | Max meeting-prep requests per day (default: `50`) |
| `HUBSPOT_ACCESS_TOKEN` | No | HubSpot Private App token with CRM read/write scope |
| `NEXT_PUBLIC_HUBSPOT_ENABLED` | No | Set to `true` to show the HubSpot CRM sync UI |

## Access gate

Set `APP_ACCESS_TOKEN` to a random secret:

```bash
openssl rand -base64 32
```

Share `https://yoursite.com/?token=<value>` with your customer. On first visit the token is stored in a cookie valid for 30 days. Subsequent visits don't need the token in the URL. Leave `APP_ACCESS_TOKEN` unset to skip the gate entirely.

## HubSpot integration (optional)

If `HUBSPOT_ACCESS_TOKEN` is not set, all HubSpot calls are skipped and the CRM sync UI is hidden. To enable:

1. Create a HubSpot Private App with `crm.objects.contacts.read` and `crm.objects.contacts.write` scopes
2. Set `HUBSPOT_ACCESS_TOKEN` in your env
3. Set `NEXT_PUBLIC_HUBSPOT_ENABLED=true` (build-time flag — requires redeploy to take effect)

## Rate limiting

If `KV_REST_API_URL` and `KV_REST_API_TOKEN` are set, the meeting-prep endpoint is rate-limited to `RATE_LIMIT_DAILY` requests per day (default 50). If Redis is not configured, all requests are allowed through.

## Deploy to Vercel

```bash
npm i -g vercel
vercel link
vercel env add ANTHROPIC_API_KEY production
vercel env add APP_ACCESS_TOKEN production
vercel env add KV_REST_API_URL production
vercel env add KV_REST_API_TOKEN production
vercel --prod
```

## Key files

- `app/components/agents/MeetingPrepAgent.tsx` — main agent UI (wizard + brief output)
- `app/components/agents/MeetingIntelligenceHub.tsx` — meeting history, Q&A, transcripts
- `app/components/agents/ActionItemTracker.tsx` — action item tracker
- `app/api/agents/meeting-prep/route.ts` — Claude API route, rate limiting
- `app/api/integrations/hubspot/route.ts` — HubSpot token health check
- `app/api/integrations/hubspot/push/route.ts` — push brief data to HubSpot
- `proxy.ts` — access gate (APP_ACCESS_TOKEN)
