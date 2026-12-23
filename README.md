# ChinaFilings API & MCP Server (CNINFO)


[![mcptry](https://mcptry.com/badge/cn.cnpulse.filings/chinafilings)](https://mcptry.com/servers/cn.cnpulse.filings/chinafilings) [![Run in Postman](https://run.pstmn.io/button.svg)](https://www.postman.com/xiaoliyang74-9050642/cnpulse-china-a-share-filings-supply-chain-real-time-news-apis/collection/1uhrkkx/chinafilings-api-cninfo-a-share-filings-supply-chain-roadshows-ir-q-a)

**The China Equivalent of SEC EDGAR** — Real-time official **CNINFO** China A-share corporate filings (SSE / SZSE / BSE), classified into actionable trading events with **AI English investor impact takeaways, sentiment scores (`-1.0` to `+1.0`), direct PDF links**, and native **HTTPS Model Context Protocol (MCP)** support.

- **Live HTTPS Demo & Portal**: https://filings.cnpulse.cn
- **RapidAPI Marketplace**: https://rapidapi.com/liyangxiao/api/chinafilings-china-a-share-filings-event-signals
- **Interactive OpenAPI Docs**: https://filings.cnpulse.cn/docs
- **Postman Public Workspace**: [Try live in Postman](https://www.postman.com/xiaoliyang74-9050642/cnpulse-china-a-share-filings-supply-chain-real-time-news-apis/collection/1uhrkkx/chinafilings-api-cninfo-a-share-filings-supply-chain-roadshows-ir-q-a) | [Direct Collection JSON](https://filings.cnpulse.cn/postman_collection.json)
- **Dify Research Workflow (One-Click Import)**: [Import DSL URL](https://filings.cnpulse.cn/dify_workflow.yml) (Input A-share ticker -> cited institutional brief)

## Key Features

- **Direct CNINFO Official Disclosures** (refreshed every 10 minutes from Shanghai infrastructure, zero scraping fragility)
- **8 Actionable Event Categories**: `earnings`, `buyback`, `insider` (buy/sell/pledge), `ma` (M&A/related-party), `dividend`, `regulatory` (inquiries/penalties), `contract`, `general`
- **AI Institutional Enrichment**: English headline (`title_en`), 1-sentence investor impact takeaway (`impact_en`), sentiment (`bullish`/`neutral`/`bearish`) + score (`-1.0` to `+1.0`)
- **Annual Report Supply-Chain Extraction**: Top-5 customer & supplier concentration, disclosed entity names, related-party share, and exact CNINFO PDF page citations
- **Global Ticker Reverse Supply-Chain Proxy**: Input any US/global ticker (`NVDA`, `TSLA`, `AAPL`, `AMD`, `LLY`) to aggregate its corroborated China A-share supply-chain footprint across annual-report Top-5s, CNINFO filings, institutional roadshows & denoised IR Q&As
- **Regulatory Inquiry & Warning Letter Red-Flag Analyzer**: Screen official SSE/SZSE/BSE inquiry letters (`问询函`/`关注函`), CSRC warning letters (`警示函`/`监管函`), and investigation notices (`立案`) — auto-excluding noisy routine stock-volatility replies — and extract English risk categories, regulator questions, concrete financial anomalies, and a 1–10 management reply evasion score (`evasion_score`)
- **Earnings Pre-Announcement & Revision ("Face-Change") Radar**: Track official CNINFO earnings pre-announcements (`业绩预告`) and sudden revisions (`业绩预告修正`) filed 1–3 months before formal financial statements, extracting RMB million profit ranges, YoY % growth, revision surprise direction, and core-operations vs. non-recurring/impairment earnings quality
- **Institutional Roadshows & Research Notes**: Official CNINFO Investor Relations Activity Records (`投资者关系活动记录表`) summarized into participating institution counts, notable/foreign fund flags, management tone, forward guidance, and key Q&A highlights
- **Denoised Board Secretary Q&A**: Official SZSE IRM (`互动易`) Q&As with 3-layer denoising (drops shareholder-count spam, stock-price venting, absurd/troll questions & evasive boilerplate) and two-axis AI English signal grading (`confirmed` / `in_progress` / `denied`) with transparent `denoising_stats`
- **Ambiguity-Safe Filing Lineage & Correction Tracking**:
  - **Correction vs. Supplement Separation**: Distinguishes superseding corrections (`amendment_type: "correction"` -> links via `supersedes_id`, marks prior filing `superseded`) from additive supplements (`amendment_type: "supplement"`, e.g. `补充公告` -> links via `supplements_id`, keeps the original filing `current` and visible in default feeds so core numbers are never hidden).
  - **Cited-Date Lineage Matching**: Extracts the cited original disclosure date (`cited_date`) from page 1 of correction/supplement PDFs (`+0.45` exact-day / `+0.35` +/-1-day scoring bonus), allowing cross-event-type matching (e.g., `general` -> `regulatory`) and disambiguating close-together filings.
  - **Ambiguity Safety Guard**: Every filing exposes `lineage_status` (`resolved` | `ambiguous` | `unresolved` | `null`) and `lineage_candidates`; whenever multiple recent filings score within `< 0.15` within 30 days, ChinaFilings marks `lineage_status: "ambiguous"` with `lineage_candidates` and keeps all candidate originals `current` and visible.
- **Dual Protocol**:
  - REST JSON / low-token Markdown (`/v1/filings`, `/v1/events`, `/v1/company/{symbol}`, `/v1/search`, `/v1/supply-chain/{symbol}`, `/v1/supply-chain/{symbol}/trend`, `/v1/supply-chain/search`, `/v1/roadshows`, `/v1/roadshows/summary`, `/v1/ir-qa`, `/v1/global-proxy/{ticker}`, `/v1/inquiries`, `/v1/inquiries/analyze`, `/v1/earnings-pre`, `/v1/earnings-pre/analyze`)
  - Native **HTTPS Streamable HTTP MCP Server** (`POST /mcp`) with 15 tools: `get_cn_filings`, `get_company_filings`, `get_event_signals`, `search_cn_filings`, `get_supply_chain`, `get_supply_chain_trend`, `search_supply_chain_mentions`, `get_institutional_roadshows`, `get_roadshow_summary`, `search_ir_qa`, `get_global_ticker_china_proxy`, `get_regulatory_inquiries`, `analyze_regulatory_inquiry`, `get_earnings_preannouncements`, `analyze_earnings_preannouncement`

## Quick Start (HTTPS MCP Server)

Add this directly to **Cursor**, **Claude Desktop**, or any MCP client using the public demo key (`50 req/day per IP`):

```json
{
  "mcpServers": {
    "chinafilings": {
      "url": "https://filings.cnpulse.cn/mcp",
      "headers": {
        "X-API-Key": "cf_demo_public_readonly"
      }
    }
  }
}
```

## Quick Start (REST API)

```bash
curl -H "X-API-Key: cf_demo_public_readonly" \
  "https://filings.cnpulse.cn/v1/events?lang=en&limit=5"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/supply-chain/300750"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/global-proxy/NVDA?limit=8"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/inquiries?letter_type=all&limit=5"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/inquiries/analyze?symbol=603557"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/earnings-pre?revisions_only=true&limit=5"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/earnings-pre/analyze?symbol=000096"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/roadshows?symbol=002475&limit=5"

curl -H "X-API-Key: cf_demo_public_readonly" "https://filings.cnpulse.cn/v1/ir-qa?keyword=humanoid+robot&limit=8"
```

## MCP Tools

| Tool | Description |
| :--- | :--- |
| `get_cn_filings` | Retrieve latest real-time China A-share corporate filings from CNINFO (SSE / SZSE / BSE) |
| `get_company_filings` | Retrieve official CNINFO filings and AI English enrichment for a specific A-share company symbol |
| `get_event_signals` | Query classified actionable event signals (`earnings`, `buyback`, `insider`, `ma`, `dividend`, `regulatory`, `contract`, `general`) with sentiment scores |
| `search_cn_filings` | Full-text search across China A-share CNINFO corporate filings |
| `get_supply_chain` | Extract Top-5 Customer & Top-5 Supplier concentration numbers, disclosed entity names (when non-anonymized), related-party share, and exact CNINFO PDF page citations directly from a China A-share company's official annual report (`symbol`, optional `year`) |
| `get_supply_chain_trend` | Compare multi-year (FY2023–FY2025) Top-5 Customer, Top-1 Customer, Related-Party, and Top-5 Supplier concentration trends from official CNINFO annual reports (`symbol`, optional `years=2..5`, `format=json\|markdown`) |
| `search_supply_chain_mentions` | Reverse supply-chain lookup across CNINFO full-text filings + cached Top-5 customer/supplier disclosures, with built-in EN->ZH entity resolution (`entity` in EN/ZH e.g. `NVIDIA`, `Huawei`, `Tesla`, `CATL`, optional `days=365`, `limit=15`, `format=json\|markdown`) |
| `get_institutional_roadshows` | List official CNINFO institutional roadshow / site-visit disclosures by symbol or keyword (with English aliases) |
| `get_roadshow_summary` | Extract structured English Q&A, participating funds, foreign institution flag, and management guidance from an official roadshow PDF |
| `search_ir_qa` | Search official China A-share Board Secretary Q&As (SZSE IRM / 互动易) with 3-layer denoising and English signal grading (`confirmed`, `in_progress`, `denied`) |
| `get_global_ticker_china_proxy` | Input any global ticker (`NVDA`, `TSLA`, `AAPL`, `AMD`, `LLY`) to retrieve ranked China A-share supply-chain proxies across all 4 official data streams |
| `get_regulatory_inquiries` | List official SSE/SZSE/BSE regulatory inquiry letters (`问询函`/`关注函`), CSRC warning letters (`警示函`/`监管函`), investigation notices (`立案`), and company replies (excludes noisy routine volatility replies by default) |
| `analyze_regulatory_inquiry` | Download and analyze an official exchange inquiry/warning/reply PDF into structured English red flags: severity, risk categories, regulator questions, concrete financial anomalies, and a 1–10 management reply evasion score |
| `get_earnings_preannouncements` | List official CNINFO Earnings Pre-Announcements (`业绩预告`) and Revisions (`业绩预告修正`) filed 1–3 months ahead of formal financial reports (`revisions_only=true` screens specifically for earnings face-changes) |
| `analyze_earnings_preannouncement` | Extract structured English guidance from an official earnings pre-announcement or revision PDF: RMB million net profit range, YoY % range, recurring net profit, revision surprise direction, and core-operations vs. non-recurring/impairment earnings quality |

## REST API Endpoints

| Endpoint | Description |
| :--- | :--- |
| `GET /v1/filings` | List latest official CNINFO A-share corporate filings with AI English enrichment and direct PDF links |
| `GET /v1/events` | Filter actionable trading event signals across 8 categories with sentiment scores (`-1.0` to `+1.0`) |
| `GET /v1/company/{symbol}` | Retrieve filings and event signals for a specific China A-share stock symbol |
| `GET /v1/search` | Search A-share corporate filings by keyword |
| `GET /v1/supply-chain/{symbol}` | Extract Top-5 Customer & Top-5 Supplier concentration numbers, disclosed entity names, related-party share, and exact CNINFO PDF page citations from official annual reports. Optional query params: `year` (e.g. `2025`) and `format=json\|markdown` |
| `GET /v1/supply-chain/{symbol}/trend` | Compare multi-year (FY2023–FY2025) Top-5 Customer, Top-1 Customer, Related-Party, and Top-5 Supplier concentration trends from official CNINFO annual reports. Optional query params: `years=2..5` (default `3`) and `format=json\|markdown` |
| `GET /v1/supply-chain/search` | Reverse supply-chain lookup across CNINFO full-text filings + cached Top-5 customer/supplier disclosures, with built-in EN->ZH entity resolution. Query params: `entity` (in EN/ZH e.g. `NVIDIA`, `Huawei`, `Tesla`, `CATL`), optional `days=365`, `limit=15`, and `format=json\|markdown` |
| `GET /v1/roadshows` | List official CNINFO Institutional Investor Relations Activity Records (投资者关系活动记录表 — mandatory disclosures of closed-door broker/fund site visits & analyst briefings). Params: `symbol`, `keyword`, `days`, `limit`, `format=json\|markdown` |
| `GET /v1/roadshows/summary` | Download and summarize an official CNINFO Institutional Roadshow PDF into structured English research notes (participating institution count & notable funds, foreign fund flag, management tone, forward guidance on orders/margins/capacity/overseas-tariffs, and key Q&A highlights). Params: `symbol`, `announcement_id`, `format=json\|markdown` |
| `GET /v1/ir-qa` | Search official SZSE IRM (互动易) Board Secretary Q&As with 3-layer denoising (drops shareholder-count spam, stock-price venting, absurd/troll questions & evasive boilerplate) and two-axis AI English signal grading (confirmed / in_progress / denied) with transparent `denoising_stats`. Params: `symbol`, `keyword`, `only_high_signal` (default `true`), `limit`, `format=json\|markdown` |
| `GET /v1/global-proxy/{ticker}` | Map any US/global ticker (`NVDA`, `TSLA`, `AAPL`, `AMD`, `LLY`) to its corroborated China A-share supply-chain footprint (annual-report Top-5, CNINFO filings, roadshows & denoised IR Q&A) |
| `GET /v1/inquiries` | List official SSE/SZSE/BSE regulatory inquiry letters, CSRC warning letters, investigation notices & company replies. Params: `symbol`, `letter_type` (`all\|inquiry\|warning\|investigation\|reply`), `include_routine_volatility` (default `false`), `days`, `limit`, `format=json\|markdown` |
| `GET /v1/inquiries/analyze` | Extract structured English governance red flags (severity, risk categories, regulator questions, concrete financial anomalies & 1–10 management reply evasion score) from an official inquiry/warning PDF. Params: `symbol`, `announcement_id`, `format=json\|markdown` |
| `GET /v1/earnings-pre` | List official CNINFO Earnings Pre-Announcements (`业绩预告`) and Revisions (`业绩预告修正`). Params: `symbol`, `revisions_only` (default `false`), `days`, `limit`, `format=json\|markdown` |
| `GET /v1/earnings-pre/analyze` | Extract structured English guidance (RMB million net profit range, YoY % range, recurring net profit, revision direction & core-operations vs. non-recurring/impairment earnings quality) from an official PDF. Params: `symbol`, `announcement_id`, `revisions_only`, `format=json\|markdown` |
