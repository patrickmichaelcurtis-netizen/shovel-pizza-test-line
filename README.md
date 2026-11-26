# Shovel Pizza practice phone line

Requires Node.js 22+, an OpenAI API project with Realtime access, a public HTTPS host, and a dedicated SIP test number. The app quotes sample prices and runs a practice call. It sends no order to Clover and persists no customer information.

1. On the host, run `npm install openai ws` in this folder.
2. Store `OPENAI_API_KEY` and `OPENAI_WEBHOOK_SECRET` in the host's secret manager. Create the webhook in the OpenAI project for `realtime.call.incoming` and point it at `https://YOUR-HOST/webhook`. Use the signing secret from that webhook. Start with `node server.mjs` and check `/health`.
3. Connect your SIP test number to `sip:YOUR_OPENAI_PROJECT_ID@sip.api.openai.com;transport=tls` following OpenAI's telephony guide. Keep the shop's public number on its current route.
4. Call the test number. Ask for a 16-inch Supreme with no onions and six garlic parmesan wings. Expect a $33 practice subtotal before tax. Replace the wing sauce and verify a fresh readback. Confirm, then check that the assistant identifies the result as practice only.

OpenAI telephony guide: https://developers.openai.com/api/docs/guides/voice-sip?api=realtime
