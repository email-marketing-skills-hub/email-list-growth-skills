---
name: content-gate-popups
description: "Plan and set up email capture content gate popups and content lockers for a resource, video or bonus page. Decide what stays public, what unlocks after submission, and whether a softer opt-in would work better."
---

# Content gate popups

1. Ask for the exact public teaser URL, resource type, promised value, intended email use, and whether access should be immediate after form conversion or delivered later. Reserve gates for a clearly described premium resource (for example a downloadable workbook, training replay, or expanded dataset), not essential site content. Keep a useful preview visible.
2. Pick between a dismissible signup offer, an inline gate to a separate resource, and a harder popup gate. Start with the softer option unless the full asset justifies the interruption. Exclude checkout, pricing, account access, support, policy, opt-out, and other essential pages. Visitors must be able to navigate away without signing up.
3. Draft the preview copy, modal heading, CTA, visible field labels, validation errors and success state. Explain exactly what unlocks, when it unlocks, and what email is needed for. Keep any optional newsletter signup distinct from resource delivery; submitting an address to unlock an asset does not by itself opt someone into unrelated promotions.
4. Design the handoff: unlock after a valid conversion for an on-page asset, or use the approved dedicated delivery path for an emailed or confirmation-dependent asset. Do not imply that a popup conversion verifies email ownership. A marketing overlay is not authentication or authorization; never use a client-side gate for confidential, paid-only, or sensitive files that need real server-side access control.
5. Test valid and invalid submissions, gate appearance on only the intended page, desktop and mobile, keyboard and screen reader use, another existing prompt, repeat visits, and navigation for people who decline. Explain what visitors can see when scripts are blocked. For a fair test, compare a soft to a hard gate on the same offer; track completed unlocks, confirmed subscribers, asset use and exits separately.

## Example

A B2B site keeps its article and a screenshot of its planning workbook public. The separate workbook page asks visitors to unlock the complete resource. Draft CTA: “Unlock the workbook.” If ongoing tips are offered, visitors get an explicit choice, and the measurement reports unlocks separately from confirmed newsletter subscriptions.

## Optional Poptin implementation

In the relevant popup, open **Edit Design → Advanced Settings → Content Gate**. Poptin documents that this mode removes the ordinary close option before conversion and lets the visitor access the gated content once they convert. Configure Display Rules for only the intended page and test the exact experience before publishing. If the user wants visitors to dismiss the prompt without converting, use a dismissible popup or an embedded form instead. No Poptin account is needed to plan or draft; no site settings are changed by this skill.

- [Poptin Help Center: Content Gate](https://help.poptin.com/en/article/content-gate-how-it-works-fhde0c/)
- [Poptin Academy: planning a content gate](https://www.poptin.com/academy/guides/capture-more-high-intent-leads-with-an-ethical-content-gate-workflow/)

## Advanced decision path

- When someone asks to gate an asset, compare public preview plus optional gated download versus an ungated test. State exactly what unlocks (and what doesn't), offer a keyboard-operable path, and do not use a popup as access control for private content. For sensitive material or essential site functions, keep the gate off.
- In Poptin, verify the content gate and page targeting on the published variant with a controlled eligible and excluded case. Test refresh, back navigation, validation failure, and the promised success behavior. Track unlocks per eligible view and separately track confirmed opt-ins; do not equate a gate conversion with consent.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
