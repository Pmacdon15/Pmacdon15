# Hi, I'm Pat

I'm a software developer in Calgary. I build Next.js apps that you can use in a browser or from an AI assistant: the website is the source of truth, and an MCP server on the same app lets Claude, ChatGPT, Gemini or Muse do the same work by chat.

Software Development diploma, Bow Valley College. Open to junior developer and QA roles.

## Live apps

| App | What it does | Use it from AI |
| --- | --- | --- |
| [Invoice Pro](https://invoicepro.patmac.ca) | Invoices, customers and products for small teams, with organizations and plans | [MCP connector](https://invoicepro.patmac.ca/mcp) |
| [Budget](https://budget.patmac.ca) | Monthly budget: fixed bills, take-home pay, spending and receipt scanning | [MCP connector](https://budget.patmac.ca/mcp) |
| [Clock Out](https://clockout.patmac.ca) | Time clock and weekly timecards for teams, with geofenced clock-in and PDF/Excel exports | [MCP connector](https://clockout.patmac.ca/mcp) |
| [Pat's PreTrips](https://www.patspretrips.ca) | Pre-trip inspections and defect tracking for truck drivers | [MCP connector](https://github.com/Pmacdon15/pats-pretrips/blob/main/docs/mcp-ai-guide.md) |
| [Blogs](https://blogs.patmac.ca) | Blog with a block editor; draft and publish posts from an AI chat | [MCP connector](https://blogs.patmac.ca/mcp) |
| [AB DOT Watch](https://www.abdotwatch.com) | Crowd-sourced live map of DOT checks and weigh scale status in Alberta | |

Also live: [Gas Load Calculator](https://gwc.patmac.ca) (truck load calculator for gas cylinders, with an Android widget), [Santa Tracker](https://santa.patmac.ca), and [Patmac MCP](https://github.com/Pmacdon15/patmac-mcp), a self-hosted MCP server for my own GitHub, Vercel and Search Console work.

## Stack

Next.js 16 (App Router, Cache Components), TypeScript, React 19, Tailwind CSS, Clerk, Neon Postgres, TanStack Query, Zod on client and server, Vercel, Sentry, Biome and Vitest.

## How I work

- **Tests:** Invoice Pro, Clock Out, Blogs and Pat's PreTrips enforce 100% test coverage in CI, and a build test fails if any page loses its prerendered static shell.
- **CI on every pull request:** the main apps run Biome, type checking, tests and a dependency audit, plus a Vercel preview deployment. Commits are signed.
- **Errors to fixes:** a GitHub Actions workflow polls Sentry, opens an issue for each new production error and hands it to Claude Code, which opens a fix PR for me to review. Closing the issue resolves the error in Sentry.

## Contact

[patmac.ca](https://patmac.ca) · [Get in touch](https://patmac.ca/contact)
