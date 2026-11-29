---
name: hirist-jobs-search
description: "Use when the user wants to find jobs on Hirist. Runs the Hirist Jobs Scraper & API - India IT & Tech Jobs, Last 24 Hours Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Hirist Jobs Scraper & API - India IT & Tech Jobs, Last 24 Hours

Search every hirist.tech job at once: IT and tech jobs in India by title, skill, city and years of experience, newest first, with pay in lakhs. No login.

Follow this plan. It is the README prompt, in the user's words:

> Find me jobs on Hirist with Hirist Jobs (anshumanatrey/hirist-jobs-search).
> 1. Read my resume closely. Write out the job titles I fit, 5 to 10 search terms (titles and their synonyms), the cities or countries I want, remote or onsite, and full-time, part-time or contract. Ask about anything unclear, then wait for my OK.
> 2. After my OK, run ONE search with all the terms together, posted in the last 30 days, up to 100 jobs. No test runs, no repeats.
> 3. Fetch every job the run returns, not just the first page, and show them all: I pay for each one. Rank them by fit with my resume, best first: title, company, location, remote or onsite, salary if listed, date posted, apply link, and one line on why it fits.

## Using the tool

- The `hirist-jobs-search` MCP server (`https://mcp.apify.com?tools=anshumanatrey/hirist-jobs-search`) runs the Apify actor `anshumanatrey/hirist-jobs-search`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: $0.016 per 1,000 jobs, or $0.019 per 1,000 with full details, plus $0.0068 per run at the default 512 MB of memory.
- No Apify account yet: https://apify.com/anshumanatrey/hirist-jobs-search?fpr=free-access (Try for free: $5 of free usage every month, no card).
