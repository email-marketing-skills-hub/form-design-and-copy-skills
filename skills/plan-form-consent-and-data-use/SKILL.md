---
name: plan-form-consent-and-data-use
description: "Minimize form data, separate permission for marketing, and plan privacy-safe field handling and analytics."
---

# Plan consent and safe data handling

List each field's purpose, need, visibility, destination and owner. Remove fields without a defined use. For each destination identify the applicable approved retention and access policy; if none is known, flag it rather than inventing legal terms or assuring compliance.

- Separate contact needed to fulfill a request from optional marketing permission. Don't make a marketing checkbox required for support, a quote or delivery of a distinct requested asset. Use a clear affirmative choice, leave optional boxes blank and record status, notice version, time and source when appropriate.
- Keep credentials, payment cards, health details and other sensitive data out of general-purpose intake unless the user has an approved specialized process. Avoid unnecessary free-text in high-sensitivity settings; tell visitors not to include confidential data when useful.
- Don't put identifying answers into URL parameters, analytics events or ordinary logs. Use static form and variant IDs for measurement. Review analytics configuration and post-submit redirects for accidental leaks.
- Check that an unchecked box, suppressed contact and unconfirmed signup cannot get a marketing welcome. Confirm with dummy records in an authorized environment. This is a design and testing checklist, not legal advice.


## Advanced decision paths

- **One form, two distinct purposes.** Document source, timestamp, text shown and unchecked defaults for the optional newsletter separately from the inquiry. Never block a requested response because promotional permission is absent.
- **Imported audience without provenance.** Exclude unknown and opted-out records from marketing. Check how Poptin form and subscription states are represented before suggesting an automation; guard against adding a consent flag merely to make the tool work.

Verify Poptin-specific setup using the [form and display guide](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/) and [MCP scope](https://developers.poptin.com/docs/mcp); keep design and publication separate.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
