# Rubric UX Audit

Audit a live website the way a careful UX reviewer would, and hand back a report a person can act on. Every finding has a severity (critical, high, medium or low), the evidence Claude saw on the page, and the fix. There is no overall score: the report is sorted worst first, so the problem that costs the most is at the top.

The plugin adds one skill, `ux-audit`, and connects Claude to Rubric's MCP server, which holds a curated library of UX guidelines and audit checklists. The skill carries the method: walk the site first, then fetch the checklist that fits what was actually on the page, judge each check, mark up a screenshot for each finding, and save the audit to your Rubric account.

## Install

    /plugin marketplace add things-studio/rubric-plugins
    /plugin install rubric-audit@rubric

You will be asked once for a Rubric API key. Create one at https://rubric.design/app/setup/mcp (Settings → MCP Setup). Claude Code stores the key for you; it is never written into this repository or your project.

## What you need

- A Rubric account and API key.
- A browser Claude can drive, such as Claude in Chrome or a Playwright MCP server. Contrast, focus, motion and what sits above the fold can only be judged on a rendered page. Without a browser the skill still works, but it audits only what the page source can settle and marks the rest as not reached, so the report shows its own gaps.

## What this plugin sends and stores

- **MCP requests go to Rubric.** The plugin's MCP server is `https://rubric.design/mcp`. Each request carries your API key as a bearer token. The pages Claude audits are judged by Claude in your session; Rubric receives the checklist requests, the findings, the screenshots Claude attaches and the report requests.
- **Each MCP call counts toward your Rubric plan's MCP call allowance** (daily on the free plan, monthly on paid plans). The plugin never starts Rubric's managed audits, heatmaps or Probes.
- Nothing else is sent anywhere. Rubric's privacy policy: https://rubric.design/privacy

## Support

help@rubric.design · https://rubric.design

## License

MIT
