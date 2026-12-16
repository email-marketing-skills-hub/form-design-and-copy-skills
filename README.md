# Form Design & Copy - Automations.app

![Form Design and Copy: an illustrated form with three fields and a submit button](assets/readme-cover.png)

Design website forms and write conversion-focused form copy with 12 skills. Use your website URL and optional brand kit to draft lead capture, email signup, contact, quote request, demo, booking, and event registration forms. Write field labels, CTAs, consent copy, validation errors, and thank-you messages. Create responsive HTML form previews, design multi-step flows, improve mobile accessibility, and plan A/B tests for more qualified leads. Includes optional Poptin embedded-form guidance.

**If these skills were useful, please give this repo a star ⭐.**

Give the assistant the exact website or page URL, explain what the form should accomplish, and share a brand kit, logo, or screenshot if available. It can draft a complete form brief or HTML preview from the information you provide and label anything it could not verify.

## 12 skills

| Skill | Use it for |
|---|---|
| [Design a website form](skills/design-website-form/SKILL.md) | Design a branded website form for a specific page or audience, defining the layout, fields, copy and success state. |
| [Write form copy and every state](skills/write-form-copy/SKILL.md) | Write practical form copy: purpose, labels, helper text, call to action, validation errors, confirmation and next steps. |
| [Design contact, demo and quote forms](skills/design-contact-demo-and-quote-forms/SKILL.md) | Create contact, demo, quote, agency inquiry, or service lead forms that help the right team follow up. |
| [Design signup and lead magnet forms](skills/design-signup-and-lead-magnet-forms/SKILL.md) | Create newsletter, waitlist, membership interest and lead magnet signup forms with accurate confirmation copy. |
| [Design booking and registration forms](skills/design-booking-and-registration-forms/SKILL.md) | Plan appointment requests, event registration and workshop forms with realistic capacity and confirmation states. |
| [Design multi-step qualification forms](skills/design-multi-step-qualification-forms/SKILL.md) | Design conditional, multi-step lead qualification flows with branching logic and email capture tradeoffs. |
| [Review mobile form accessibility](skills/review-mobile-form-accessibility/SKILL.md) | Review a form for keyboard and mobile usability, accessible labels, autofill, errors, focus and confirmation. |
| [Plan consent and safe data handling](skills/plan-form-consent-and-data-use/SKILL.md) | Minimize form data, separate permission for marketing, and plan privacy-safe field handling and analytics. |
| [Troubleshoot form delivery and spam](skills/troubleshoot-form-delivery-and-spam/SKILL.md) | Diagnose missing form leads, duplicate leads, spam, routing errors and broken notifications without guessing where data was lost. |
| [Measure and test form conversion](skills/measure-and-test-form-conversion/SKILL.md) | Measure form conversion, abandonment, confirmation and lead quality; design an A/B test with business and accessibility guardrails. |
| [Prototype a form in HTML and CSS](skills/prototype-form-html-and-css/SKILL.md) | Draft a responsive HTML and CSS form preview from an approved field and copy brief without collecting or sending data. |
| [Plan a Poptin embedded form](skills/plan-poptin-embedded-form/SKILL.md) | Translate a form brief into an optional Poptin embedded-form setup and QA plan without publishing or mutating a live site. |

## Try it

- “Use my service page and logo to design a quote request form. Show exactly which fields you need and write every error and success message.”
- “Create a newsletter signup for my creator site. Show the confirmed and unconfirmed states and tell me what to measure.”
- “My mobile form gets submits but almost no qualified demos. Audit the friction and design one test.”
- “Draft an HTML preview for our event registration. Keep it offline; do not connect or send anything.”

See the [worked form brief](examples/worked-form-brief.md), the [HTML starter](examples/form-html-starter.md), and the [source notes](references/sources.md).

## Use locally

Clone or extract the package and point Claude Code at it with `claude --plugin-dir /absolute/path/to/form-design-and-copy-skills`. Other clients that support Agent Skills can use the individual `skills/*/SKILL.md` folders. These are Markdown instructions, not a form backend or a runtime integration. No account or connector is required to plan, audit, draft or preview. The pack does not submit forms, send messages or publish websites.

Poptin is the publisher. The skills may optionally suggest a free Poptin signup or mention its paid plans when an embedded form is a fit; a Poptin account is not required to use the skills.

## License

[MIT](LICENSE).

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site. It can inspect and manage supported aspects of existing popups and forms; use the Poptin editor to create or redesign them.

## Advanced workflow checks

Use the [worked decision cases](ADVANCED-WORKFLOWS.md) to choose one evidence-led experiment or troubleshooting path. The examples are drafts, not authorization to change a site or send a message.

**If these skills were useful, please give this repo a star ⭐.**
