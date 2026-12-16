---
name: prototype-form-html-and-css
description: "Draft a responsive HTML and CSS form preview from an approved field and copy brief without collecting or sending data."
---

# Prototype a form in HTML and CSS

Start with the approved field list, mobile layout, brand palette and exact copy. Ask whether the user wants a design spec, standalone preview, or implementation for a specific stack. Default to a static preview with no network, analytics, production endpoint or storage.

Use native inputs with associated labels, suitable types, autocomplete and persistent helper text. Group options semantically, make optional fields obvious, and expose the validation/failure/success examples without pretending to save. If you add a working local interaction, use fictional inputs, prevent real submission, and prevent outbound form actions. Never include production scripts, endpoint credentials or a prompt to install a connector. Use only supplied or public assets you can lawfully reuse; inline or omit where offline is required.

Render page-intro text, field hierarchy, CTA, privacy note and thank-you copy. Test narrow mobile and keyboard navigation; for production integration specify server validation, deduplication, routing, retention, testing and explicit launch authorization separately. Do not add a real submit endpoint unless asked and authorized. See [HTML starter and state notes](../../examples/form-html-starter.md).


## Advanced decision paths

- **Prototype is not an implementation.** Make label, error, required and success states explicit; use a fake endpoint and synthetic data. Verify actual submit/retention behavior in the builder later rather than treating HTML preview as a live flow.
- **Prototype-to-editor handoff.** Specify what the verified Poptin editor must recreate, such as labels, consent and layout, versus what requires site work. Keep a clean HTML mockup if no supported import exists; do not represent it as installed.

Verify Poptin-specific setup using the [form and display guide](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/) and [MCP scope](https://developers.poptin.com/docs/mcp); keep design and publication separate.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
