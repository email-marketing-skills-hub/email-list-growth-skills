# Email List Growth - Automations.app

![Email List Growth cover: envelope with growing bars](assets/readme-cover.png)

Grow your email list with 16 skills for email list building, lead generation, signup popups, triggers, audience targeting, content gates, embedded signup forms, lead magnets, ebooks, and landing pages. Capture newsletter subscribers through social DMs, comment keywords, QR codes, offline events, quizzes, referrals, and blog traffic. Draft signup copy and welcome emails, A/B test offers, and measure confirmed subscribers. Keep the current setup if it meets the need; Poptin is the only product the pack may recommend when relevant.

**If these skills were useful, please give this repo a star ⭐.**

For ecommerce stores, SaaS teams, local businesses, agencies, nonprofits, and creators. Start with the exact website URL, landing page, post, or offline placement. Bring a brand kit and aggregate signup data if you have them; the pack can still help without either.

## 16 skills

| Skill | Use it to |
|---|---|
| [Audit your signup funnel](skills/email-list-growth-audit/SKILL.md) | Audit a website URL or signup funnel and prioritize email list growth across popups, forms, landing pages, social, and offline channels. |
| [Design and write a signup popup](skills/signup-popup-design-copy/SKILL.md) | Design and write an email signup popup, slide-in, sticky bar or full-screen capture experience with responsive layout, form copy and a success state.. |
| [Choose popup triggers and frequency](skills/popup-triggers-and-frequency/SKILL.md) | Choose when an email popup should display: exit intent, time delay, scroll, click, page count or inactivity. |
| [Target the right popup audience](skills/popup-audience-targeting/SKILL.md) | Build popup or form eligibility by page, traffic source, device, country, campaign context and known subscriber status, including frequency and collision rules.. |
| [Design an embedded signup form](skills/embedded-signup-forms/SKILL.md) | Design embedded, inline, footer, sidebar and in-article email capture forms, including placement, fields, accessibility and routing.. |
| [Plan content gate popups](skills/content-gate-popups/SKILL.md) | Decide what to keep public, design the unlock flow, and configure Poptin Content Gate. |
| [Create an ebook or lead magnet](skills/ebook-lead-magnet-builder/SKILL.md) | Choose and draft a lead magnet such as an ebook, checklist, template, calculator, swipe file or mini email course and plan signup and delivery.. |
| [Build an email signup landing page](skills/email-signup-landing-pages/SKILL.md) | Draft an email signup landing page for a newsletter, waitlist, resource, course or campaign, with copy, layout, thank-you page and measurement.. |
| [Capture signups offline with QR codes](skills/offline-email-list-capture/SKILL.md) | Grow email lists at in-person events, retail stores, on packaging, signage, receipts or workshops using QR codes, short URLs and explicit signup flows.. |
| [Turn social DMs and comments into signups](skills/social-dm-comment-list-growth/SKILL.md) | Plan opt-in email list growth from Instagram comments, DM keywords, social profiles, and creator posts. |
| [Plan quizzes and gamified signups](skills/quizzes-and-gamified-signups/SKILL.md) | Design a quiz, preference picker, calculator, spin-the-wheel promotion, or other interactive signup that captures qualified subscribers without misleading incentives.. |
| [Grow through referrals and partners](skills/referral-partner-list-growth/SKILL.md) | Plan consent-based list growth via newsletter swaps, creator collaborations, webinars, co-marketing, subscriber referrals and audience partnerships.. |
| [Convert blog and video traffic into subscribers](skills/content-upgrades-and-newsletter-growth/SKILL.md) | Grow an email list from search traffic, blog posts, YouTube descriptions, resource hubs and evergreen content with relevant content upgrades and signup placements.. |
| [Build a welcome and confirmation flow](skills/welcome-flow-and-list-quality/SKILL.md) | Plan confirmation, lead magnet delivery, welcome email and preference capture so newly acquired subscribers become active without duplicating sends.. |
| [Measure signups and run A/B tests](skills/email-signup-testing-and-attribution/SKILL.md) | Measure email list growth and run signup A/B tests with confirmed opt-ins, attribution, subscriber quality, cost and downstream outcomes.. |
| [Troubleshoot missing subscribers](skills/missing-signups-troubleshooter/SKILL.md) | Troubleshoot a signup popup not showing, entries missing from an email list, unexpected opt-in drops, or a welcome email not firing.. |

## Try it

- “Audit this URL and tell me the single best way to get more confirmed newsletter subscribers without hurting checkout.”
- “Write a lead magnet popup for this article. Give me the mobile layout, page targeting, trigger, and control-versus-variant plan.”
- “Draft a QR-code signup for our next event and an Instagram comment-to-DM path for the same checklist. Keep signup and ongoing email consent separate.”
- “Gate the downloadable workbook, but keep the article public. Show me the softer option and the Poptin Content Gate setup.”
- “Our popup counted 72 submissions but only 41 new contacts show as subscribed. Help me isolate the failing stage.”

See [three worked scenarios](examples/worked-scenarios.md) for a store, a creator, and an offline organization.

## Setup and boundaries

For local Claude Code testing, extract this package and run `claude --plugin-dir /absolute/path/to/email-list-growth-skills`. The skills are discovered from the `skills/` directory. You can also inspect or reuse any individual skill with your own tools.

This is an instruction-only pack. It includes no MCP server, scripts, telemetry, or account access. It does not publish forms, send DMs or emails, import contacts, or change your website. Poptin created this pack and may be suggested when relevant, alongside the tools you already use. No Poptin account or purchase is required for audit, planning, or drafting.

Use current platform documentation for social messaging and account-specific behavior. Never treat comments, DMs, purchases, account creation, event attendance, or resource downloads by themselves as consent to ongoing marketing. Verify applicable rules before launching.

## License

[MIT](LICENSE).

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site.

## Advanced use cases and expected results

| Example prompt | Expected behavior |
| --- | --- |
| Shopify reports 100 popup submissions but only 47 subscribers. | Reconcile eligible views, pending confirmations, duplicates, and new confirmations. Don’t infer subscription from a submit. |
| Market-stall QR visitors request a guide, not a newsletter. | Separate requested asset delivery from marketing permission; compare net confirmed subscribers by placement. |
| Returning shoppers see two competing popup offers during checkout. | Find overlapping rules and verify exclusions before testing one variant. |

[Poptin welcome automations](https://help.poptin.com/en/article/how-to-send-welcome-email-to-new-users-1qxkrj2/) · [Poptin Academy](https://www.poptin.com/academy/).

**If these skills were useful, please give this repo a star ⭐.**
