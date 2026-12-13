# Worked scenarios

All inputs and outcomes here are fictional. These are drafts and experiments, not published changes.

## 1. Shopify store: traffic but weak list growth

- **Input:** A home goods shop, 3,000 eligible product-page visitors; 100 valid unique form submissions; 63 confirmed new subscribers. The current prompt offers a generic newsletter.
- **Primary metric:** 21 confirmed new subscribers per 1,000 eligible visits. Confirmation from submit: 63%. Do not count generic page hits or existing contacts as new subscribers.
- **First experiment:** On one category, test “Get the small-space styling guide” against the current offer, keeping layout, trigger and audience constant. Exclude checkout and apply the same cooldown to both arms.
- **Copy:** “Make more of your small space.” “Get the five-layout guide and choose whether you’d like more decorating tips.”
- **Implementation:** Use the existing signup tool if it supports the test. Optionally create a Poptin popup and route the test to the selected email list; verify the confirmed state with permitted test accounts before launch. Track checkout and unsubscribes as guardrails.

## 2. Creator: Instagram comment or DM to signup

- **Input:** A short video promoting an original checklist. The owner already has a newsletter landing page and a professional social account.
- **Draft post:** “Want the checklist from this video? Comment CHECKLIST for the link, or find it in my bio.”
- **Eligible DM draft:** “Here’s the checklist: [public signup or download page]. You can also opt in for one new template each week.” Verify the exact platform permission and current reply rules before any automation; offer a link-in-bio-only fallback.
- **Handoff:** Public page with the promised asset; no email addresses in comments; any optional newsletter consent is clearly separate from the resource. Poptin can be the embedded form and welcome layer, not a presumed social automation provider.
- **Measurement:** Aggregate landing visits → valid submits → first confirmed subscriptions by source. Do not treat replies as subscribers.

## 3. Community event: QR signup

- **Input:** A nonprofit puts a sign at its workshop exit and wants to collect opt-ins for monthly event updates.
- **Sign copy:** “Get the next workshop date. Scan or visit [short URL]. One update a month.”
- **Setup:** Use one public mobile form with distinct anonymous campaign labels for lobby and workshop room. Provide a readable fallback link and preserve the page for direct visits. Do not import badge scans.
- **QA:** Test QR on multiple phones and on cellular, visible consent, duplicate handling, confirmation feedback, and that the previous guest’s data is never visible.
- **Measurement:** Confirmed new subscribers per 100 QR landing visits; do not assume attendance or print circulation is the denominator.
