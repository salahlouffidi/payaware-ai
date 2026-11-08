# PayAware AI — Think Before You Pay
An independent payment-awareness MVP by LOUFFI. Calm, contextual guidance with animated payment-flow arrows, URL signals, English-language coaching, screenshot/camera input, optional AI vision and PayPal Sandbox order approval.

## Run
Node 20+: `npm run dev`. No dependencies. Optional environment variables are listed in `.env.example`; export them in your environment before starting. Never commit real secrets.

`npm test` verifies deceptive hostname boundaries, cross-origin protection and honest integration failures. `node build.mjs` builds the Cloudflare Worker.

## Current behavior
- Link checking works without credentials using explicit deterministic rules. It does not fetch arbitrary URLs, consult reputation feeds or monitor browser activity.
- With DEEPSEEK_API_KEY configured, DeepSeek produces contextual coaching. If unavailable, link checking falls back to local rules and labels itself accordingly.
- Images are previewed locally; clicking Analyze image explicitly uploads the selected image to this server and DeepSeek. No application database or image storage. Provider data policies still apply. Redact private content first.
- PayPal integration creates a $1 USD SANDBOX order and redirects to PayPal approval. No funds are captured and no real-money payments are supported. Production payment support is intentionally absent.
- Ordinary websites cannot overlay or inspect PayPal's login page. This is a separate educational companion / merchant-controlled flow, not PayPal's internal security layer.
- AI output and recognized hostnames never guarantee safety or seller honesty. Screenshot content can be misleading. No credentials are collected.

## Before public use / hackathon submission
Configure and test real Sandbox credentials and AI key; complete end-to-end approval testing; add authentication/rate limits and privacy/retention terms appropriate to deployment; evaluate accuracy and accessibility with users. The current private deployment is a review MVP, not a production fraud detector. Never submit this as a completed AI integration until credentials and end-to-end checks are finished.

MIT License. Not affiliated with or endorsed by PayPal.

## Jev integration
TYPESAFE_API_KEY enables Jev to select a focused awareness lesson from derived hostname signals. It does not block payments or certify safety. Missing or unavailable providers fall back to local guidance.
