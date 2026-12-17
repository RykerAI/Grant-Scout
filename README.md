# Grant Scout

**Season of Giving hackathon, Lane 3: helping nonprofits receive.**

Most small nonprofits never hear about the grants meant for them. Grant Scout turns hours of grant research into about a minute. A nonprofit describes its mission once, and Grant Scout pulls **live open grants** and **local foundations that already fund similar work**, cleans the data, sorts it by deadline, and exports a shortlist the whole office can make decisions from.

Live demo (runs inside Claude): https://claude.ai/artifact/R3cjgCtaBWUxwz2yrP9KGA

## What it does

1. **Describe your work.** Mission, city and state, and a few focus keywords.
2. **Open grants (Granted connector).** Live opportunities for nonprofits in your state, soonest deadline first, with Granted's fit score. Anything due within three weeks is flagged.
3. **Local funders (Kindora Funder Discovery connector).** Foundations from IRS 990 records that give where you work: annual giving, latest filing, and whether they accept unsolicited applications.
4. **Past grants.** One click shows a funder's real recent grants (recipient, amount, year, purpose) from its 990-PF filings.
5. **Shortlist and export.** Star grants and funders, then:
   - **Create shared Doc (Claude Docs connector):** a decision sheet with an at-a-glance summary, grants by deadline, funders by giving, and a blank Decisions table (go / no go, owner, next step, due). It exports to Word or PDF.
   - **Download printable file:** a self-contained, print-ready HTML report.
   - **Copy as text:** for Slack or email.

## Real data, cleaned

Every search passes a validation step before anything is shown, and a summary line reports what it did:

- duplicate grants (same title and funder) and duplicate funders (same EIN) are removed
- closed grants (deadline already passed) are hidden
- inactive funders, operating foundations you can't apply to, and rows with no name are dropped
- ALL-CAPS IRS names are converted to normal capitalization
- boilerplate summary sentences are stripped
- only `https://` links are kept, with tracking parameters removed
- fit scores outside 0–99 are discarded

## Connectors and APIs

| Connector | Tools used | Purpose |
|---|---|---|
| Granted | `search_grants` | Live open grant opportunities, filtered to nonprofits and the user's state |
| Kindora Funder Discovery | `search_funders`, `get_foundation_grants` | Funders by cause and where their grants land; a funder's 990 grant history |
| Claude Docs | `batch` | Creates the shareable shortlist Doc |

The page calls these through the Claude artifact runtime's `mcp` capability (`claude.use("mcp")`), using the viewer's own connector credentials. No API keys are in the code. It also uses the `downloads` capability for the printable file.

## Running it

`index.html` is a single self-contained page. The live connector calls only work when it runs as a Claude artifact with these capabilities declared:

```json
{
  "mcp": { "servers": [
    { "server": "Granted", "tools": ["search_grants"] },
    { "server": "Kindora Funder Discovery", "tools": ["search_funders", "get_foundation_grants"] },
    { "server": "Claude Docs", "tools": ["batch"] }
  ]},
  "downloads": true
}
```

The viewer needs the Granted and Kindora Funder Discovery connectors connected in claude.ai (both are free and need no sign-in). Opened as a plain file in a browser, the page renders and explains that it needs Claude for live data.

## Demo script (60 seconds)

1. "Small nonprofits miss grants because finding them is a full-time job."
2. Run the default Cleveland after-school example. Point out the deadline ordering and fit scores.
3. Open **Past grants** on a local foundation: real IRS 990 data on who they fund.
4. Star two or three items and press **Create shared Doc**: the decision sheet the office works from.
5. Click a preset (animal shelter, food pantry) to show it works for any cause.

## Notes

Results are a starting list, not a verdict. Check each funder's own website for eligibility and deadlines before applying.
