# Raven Outreach for Claude

Find leads and your first customers from inside Claude. Raven reads company websites live, finds the business email each one publishes, shows you the page it came from, and writes a cold email from what the site says. It also finds people asking for what you sell, companies like your best customers, and newsletters and podcasts that reach your buyers.

Try this first, with your own kind of business and place:

> Use Raven to find dentists in Portland, Oregon, and the email each one publishes on its own website.

The plugin connects Claude to [Raven](https://ravenoutreach.com) and adds nine skills. Claude picks the right one from what you ask, and asks you before anything that puts Raven's team to work.

| Skill | Ask, for example |
|---|---|
| `find-leads` | "Find me 50 leads: software companies hiring their first salesperson." |
| `find-customers` | "Who should I sell this project to? Find me my first 50 customers." |
| `local-leads` | "Find independent dental practices in Portland with an email, and write each a first email." |
| `find-email` | "What's the contact email on Acme's website, and where is it published?" |
| `write-outreach` | "Write a cold email to each of these five companies and send them to my Instantly campaign." |
| `buying-signals` | "Find people on Reddit and LinkedIn asking for a tool like mine this month." |
| `lookalikes` | "Find 20 companies like Linear and Vercel." |
| `find-partners` | "Which newsletters and podcasts reach indie SaaS founders, and do they take sponsors?" |
| `team-checkin` | "How's my Raven team doing? Anything new?" |

You can also start a skill yourself from the slash-command menu.

## Getting started

Add Raven from Claude's plugin directory, or from this repository:

```sh
claude plugin marketplace add ravenoutreach/claude-plugin
claude plugin install raven-outreach@ravenoutreach
```

The first time Claude needs Raven, sign in: run `/mcp`, choose **raven** and finish signing in in your browser. New Raven accounts start with free funds to try the team.

## What you get back

- Leads found on each company's own website, with why each one fits.
- Published business emails, each with the page it was found on. Raven never guesses an address.
- Answers to your own questions about each company ("Do they offer emergency service?"), with a quote from their site.
- First emails written from what each company says, ready for Instantly, Smartlead, lemlist, HeyReach, Apollo, HubSpot or Clay.
- A Raven team that keeps finding leads every day, which you check on from Claude Code or the Raven app.

## What it sends, and where

The plugin runs nothing on your machine. It adds one remote connection, Raven's server at `https://api.ravenoutreach.com/mcp` (the same server as the Raven connector in Claude's connector directory), and nine skills (instructions for Claude).

- **What goes to Raven:** only what Claude passes to a Raven tool when you ask for something: website addresses, what you sell and who you're looking for, your answers to your team's questions, and the leads or tables you choose to send. Claude doesn't send your code or files to Raven. If you ask Claude to work out what you sell from your project, it reads the project's own description in your session and sends Raven only a short description of the product.
- **Sign-in:** you sign in to Raven in your browser; Claude Code keeps the sign-in token.
- **What Raven keeps:** quick lookups (`find_email`, `draft_outreach`, lookalike and partner searches) aren't stored. Teams, Lead List tables and anything you save stay private to your Raven account until you delete them.
- **Where your leads go:** only where you send them: Instantly, Smartlead, lemlist, HeyReach, Apollo, HubSpot or Clay, using accounts you connect in Raven. Claude asks you first.
- **Raven's own service providers:** to do the research, Raven's server uses AI, web search and contact-lookup providers, which receive what's needed for each request (for example, search terms). They're listed in Raven's [privacy policy](https://ravenoutreach.com/privacy#service-providers).

## What Raven's tools can do

Most of Raven's tools read: they search, look things up and return results. The ones below act. Every skill tells Claude to get your go-ahead before using them, and Claude Code also asks your permission before a tool you haven't allowed.

- **Send:**
  - `send_to_sequencer` adds leads and their drafts to a campaign in your own Instantly, Smartlead, lemlist, HeyReach or Apollo account. It never starts or resumes the campaign; you send from there.
  - `send_to_hubspot` creates contacts, companies and notes in your HubSpot.
  - `send_to_clay` adds rows to one of your Clay tables.
  - `create_schedule` and `update_schedule` can post a recurring search's results to a webhook address you give.
  - `message_team` sends your message to your Raven team. `report_outreach` tells Raven what happened to emails you sent; a bounce, unsubscribe or complaint stops that person being contacted through Raven again.
  - No tool sends an email, LinkedIn message or contact-form message itself. Raven writes drafts; you send them.
- **Delete:** `delete_team`, `purge_team`, `delete_schedule`, `delete_signal_monitor` and `delete_buying_signal_watch` permanently delete what they name from your Raven account. `update_task` can cancel a teammate's task, and `update_team` can pause or archive a team.
- **Pay:** no tool makes a payment or changes your plan; you add funds or change your plan only in Raven's Billing page. Tools that put Raven's team to work (for example `create_team`, `approve_plan`, `run_column`, `fill_from_directory`, `draft_outreach`, the lookalike, partner and buying-signal searches, or raising a team's daily hours or a target) use the time teammates work, paid from your funds (a new account starts with free funds) or billed by monthly invoice, up to your monthly limit.
- **Publish or change access:** no tool publishes anything publicly or changes who can access your account, workspaces or connected tools.

## Whose data Raven returns, and how to be removed

Raven returns the business contact details of named people: name, role, the work email published on their company's website, a LinkedIn profile when public search shows one, and public social posts.

- **Where it comes from:** public business websites, read live by RavenBot, which honours `robots.txt`; public web search results (Brave Search and Exa); Raven's directory of public business listings (names, websites, locations and categories, never email lists); public social posts on Reddit, X, LinkedIn, Hacker News, YouTube and TikTok, found through public search and those platforms' public APIs; Hunter, when you look for a person by role; and contact-data accounts you connect yourself, such as Clay. Raven never crawls LinkedIn directly and never guesses an email address.
- **Legal basis:** Raven processes publicly available business contact information only on its customer's instruction, as a data processor for B2B research and outreach. Each customer is the data controller and relies on their own lawful basis, such as legitimate interest for B2B communication under GDPR Art. 6(1)(f) or the equivalent local law, and must follow outreach law such as CAN-SPAM, GDPR, PECR and CCPA. Raven is not a data broker: contact data is never pooled, shared between customers or sold.
- **How to be removed:** anyone listed can opt out at https://ravenoutreach.com/opt-out or by emailing support@ravenoutreach.com. Raven then deletes their address and details everywhere it holds them, and keeps only a one-way hash of the address (or the domain, for a whole-domain opt-out) so it isn't researched again.

See the [privacy policy](https://ravenoutreach.com/privacy) and [terms](https://ravenoutreach.com/terms).

## Troubleshooting

- **Raven's tools don't appear, or Claude says Raven needs sign-in:** choose **raven** in Claude Code's list of MCP servers and sign in again in your browser.
- **Raven's tools appear twice:** you've also added the Raven connector in Claude. Both reach the same Raven account; turn one of them off.
- **A call stops with a funds or plan message, or Raven says the team is waiting:** the funds have run out or the month's limit is reached. Claude shares the Billing link: add funds or raise the limit there, and the team can work again.
- **No email found:** the site doesn't publish one Raven can read. Raven never guesses one; ask Claude to find the right person at the company instead, or use the company's contact form.
- **A site was skipped:** it opted out of Raven, or its robots.txt rules don't allow Raven. That's on purpose.
- **A team seems quiet:** teams work in short stretches through the day, up to their daily hours. Ask "How's my Raven team doing?" to see what each teammate is on.
- **Anything else:** email support@ravenoutreach.com.

## Support

support@ravenoutreach.com · [Docs](https://ravenoutreach.com/docs)
