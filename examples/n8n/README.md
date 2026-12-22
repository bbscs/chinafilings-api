# ChinaFilings — Daily A-Share Filing Alerts (n8n)

A small daily watchlist monitor for official CNINFO A-share disclosures (including corrections and supplements), using [ChinaFilings](https://filings.cnpulse.cn/), an independent third-party API. No LLM node is required. Each alert contains the stock code, company, title, published date, and issuer disclosure PDF link.

## Quick start

1. Download `chinafilings-daily-alerts.json` (use the Raw download button) and import it into n8n.
2. Open the **ChinaFilings** HTTP Request node. Create a **Header Auth** credential: header name `X-API-Key`; value your ChinaFilings key. The [public sandbox](https://filings.cnpulse.cn/) publishes a demo key, documented as 50 requests/day per IP. Higher quotas are paid; see the [subscription page](https://rapidapi.com/liyangxiao/api/chinafilings-china-a-share-filings-event-signals/pricing). RapidAPI gateway credentials are not automatically direct-host credentials.
3. In **Watchlist**, edit the six-digit ticker strings, e.g. 600519, 300750, 002475. Keep the leading zero. The default is three API calls/run (one per symbol, no retry or pagination). For a smoke test select a ticker with a recent disclosure; on Dec 22, 2026, 301552 returned filings whereas 600519 and 300750 returned empty arrays.
4. Leave sendTelegram = false and the Telegram node disabled. Execute **Manual Trigger**, then inspect **Preview only**. No notification is sent. A valid empty response produces a no-new-filings message. HTTP 401/403 (auth), 429 (quota), other failures and invalid payloads stop the workflow rather than reporting false no-data results.

## Optional daily Telegram delivery

Enable **Telegram - optional**, configure your own bot credential, and set telegramChatId in **Watchlist** to your own chat/channel ID. Never paste a token into workflow code. Ensure the bot can message the chosen recipient. Set sendTelegram = true and test with a chat you control. Manual runs can send real messages when enabled, but do not persist workflow static data. When happy, save and publish/activate the daily 19:30 workflow (Asia/Shanghai). The export is inactive by default.

The workflow uses announcement IDs rather than title/timestamp to distinguish corrections and supplements. It records IDs only after successful Telegram responses. Preview mode never records IDs. n8n persists global workflow static data only after successful active executions. The first active run may send the returned window; the last 10,000 delivered IDs are retained. Partial delivery failure can resend previously delivered chunks on retry; no exactly-once guarantee. Each request is capped at 50 latest results; reaching the cap produces a truncation warning. This is a small watchlist starter, not a guaranteed exhaustive feed.

## Verification

Run node test.cjs next to the workflow JSON to test the actual Code nodes using synthetic inputs, state and mocked Telegram responses: duplicate IDs, corrections/supplements, source links, empty and error responses, successful and failed delivery, and repeat runs.

Tested with the official n8n 2.50.18 npm runtime on Dec 22, 2026: exact inactive credential-free export imported successfully. Separate test copies used the public demo Header Auth credential, with modified watchlist/limit. One manual run returned two filings for 301552 (including a correction); a second mixed an empty response for 600519 and the same two real filings for 301552 and produced a preview digest with original CNINFO PDF links. No notification was sent. Production schedule persistence and real Telegram delivery remain untested.

The output is informational and not investment advice. Consult the original disclosures; ChinaFilings is not the CNINFO operator.

## References

- [ChinaFilings API docs](https://filings.cnpulse.cn/docs)
- [n8n Header Auth](https://docs.n8n.io/integrations/builtin/credentials/httprequest/)
- [n8n Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [n8n workflow static data](https://docs.n8n.io/code/cookbook/builtin/get-workflow-static-data/)
