---
name: review-mobile-form-accessibility
description: "Review a form for keyboard and mobile usability, accessible labels, autofill, errors, focus and confirmation."
---

# Review mobile form accessibility

Use the user-supplied URL, mockup or HTML. Describe what you can actually test. A screenshot cannot establish accessible labels, focus order, enforced validation or a screen-reader result.

- Check that each control has a persistent, associated visible label; group related radios/checkboxes with fieldset and legend; map suitable field types and autocomplete tokens to email, name, phone or address. Do not force an international phone into a single-country format unless the business only serves that market.
- Confirm keyboard access, visible focus, logical order, roomy touch controls, and no clipping at narrow width or text zoom. Verify that a sticky CTA cannot cover errors or focused controls. Preserve browser autofill and paste unless there is a real risk.
- Confirm errors identify the field and correction without relying on color. Associate error and helper text with the input. For multiple errors, provide a summary and a clear way back to each problem. Ensure failure preserves useful values and status changes are announced without repetition.
- Test narrow mobile, keyboard only, increasing zoom, invalid submit, server failure and confirmed success. If a screen reader was not used, label its check pending instead of claiming conformance.
- Return findings as observed evidence → impact → concrete fix → verification. See [W3C form guidance](https://www.w3.org/WAI/tutorials/forms/) and [HTML autocomplete](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill).


## Advanced decision paths

- **Embedded form near a sticky CTA.** Test keyboard opening, viewport reflow, touch targets, focus and error announcements. Move placement if sticky UI obscures actions; verify both the host page and form rather than testing the isolated asset.
- **Multi-step form in a popup.** Test dialog focus and return, dismiss and back states, long localized copy, reduced motion and zoom. Use Poptin’s verified preview/targeting options as design aids, not as evidence that every mobile browser passes.

Verify Poptin-specific setup using the [form and display guide](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/) and [MCP scope](https://developers.poptin.com/docs/mcp); keep design and publication separate.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
