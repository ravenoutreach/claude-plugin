# Raven for Claude Code

Find customers for what you're building, from inside Claude Code: B2B leads and local businesses with published emails, people asking for what you sell, companies like your best customers, newsletters and podcasts that reach your buyers, and cold emails grounded in each company's website.

The plugin connects Claude Code to [Raven](https://ravenoutreach.com) and adds eight skills. Claude picks the right one from what you ask, and asks you before anything that puts Raven's team to work.

| Skill | Ask, for example |
|---|---|
| `find-customers` | "Who should I sell this project to? Find me my first 50 customers." |
| `local-leads` | "Find independent dental practices in Portland with an email, and write each a first email." |
| `find-email` | "What's the contact email on acme.com, and where is it published?" |
| `write-outreach` | "Write a cold email to each of these five companies and send them to my Instantly campaign." |
| `buying-signals` | "Find people on Reddit and LinkedIn asking for a tool like mine this month." |
| `lookalikes` | "Find 20 companies like linear.app and vercel.com." |
| `find-partners` | "Which newsletters and podcasts reach indie SaaS founders, and do they take sponsors?" |
| `team-checkin` | "How's my Raven team doing? Anything new?" |

You can also run one directly, for example `/raven:find-customers`.

## Install

```sh
claude plugin marketplace add ravenoutreach/claude-plugin
claude plugin install raven@ravenoutreach
```

Then sign in to Raven: start Claude Code, run `/mcp`, choose **raven** and finish signing in in your browser. New Raven accounts start with a free trial.

## What you get back

- Leads found on each company's own website, with why each one fits.
- Published business emails, each with the page it was found on. Raven never guesses an address.
- Answers to your own questions about each company ("Do they offer emergency service?"), with a quote from their site.
- First emails written from what each company says, ready for Instantly, Smartlead, HubSpot or Clay.
- A Raven team that keeps finding leads every day, which you check on from Claude Code or the Raven app.

## What it sends, and where

The plugin runs nothing on your machine. It adds one remote connection, Raven's server at `https://api.ravenoutreach.com/mcp`, and eight skills (instructions for Claude).

- **What goes to Raven:** only what Claude passes to a Raven tool when you ask for something: website addresses, what you sell and who you're looking for, your answers to your team's questions, and the leads or tables you choose to send. Claude doesn't send your code or files to Raven; when a skill reads your project (to understand what you're building), that stays in your Claude session.
- **Sign-in:** you sign in to Raven in your browser; Claude Code keeps the sign-in token.
- **A plugin marker:** each request carries the header `X-Raven-Via: claude-plugin/<version>`, so Raven can count how many tool calls come through this plugin. It identifies the plugin, not you.
- **What Raven keeps:** quick lookups (`find_email`, `draft_outreach`, lookalike and partner searches) aren't stored. Teams, Lead List tables and anything you save stay private to your Raven account until you delete them.
- **Where your leads go:** only where you send them: Instantly, Smartlead, HubSpot or Clay, using accounts you connect in Raven. Claude asks you first.
- **Raven's own service providers:** to do the research, Raven's server uses AI, web search and contact-lookup providers, which receive what's needed for each request (for example, search terms). They're listed in Raven's [privacy policy](https://ravenoutreach.com/privacy#service-providers).

Raven reads public business websites live, honours `robots.txt` and opt-outs, and never crawls LinkedIn directly. Anyone can opt out at https://ravenoutreach.com/opt-out. See the [privacy policy](https://ravenoutreach.com/privacy) and [terms](https://ravenoutreach.com/terms).

## Support

support@ravenoutreach.com · [Docs](https://ravenoutreach.com/docs/mcp)
