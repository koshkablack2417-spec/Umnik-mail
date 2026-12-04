# UMNIK MAIL — Figma Design

**Figma file:** https://www.figma.com/design/eugehrfZzDhu7QYZNY3tl0

## Screens delivered

- **UMNIK MAIL — Desktop Inbox** — 1440px desktop composition with dark navigation sidebar, brand area, compose action, folder navigation, storage meter, profile block, search header, inbox heading, toolbar, six message rows and footer.
- **UMNIK MAIL — Mobile Inbox** — 390 × 844 mobile composition with compact header/search, inbox heading, message list and compose action.

## Visual direction

- Product identity: UMNIK MAIL.
- Typeface: DM Sans (resolved from the frontend prototype and available in Figma).
- Palette: deep navy navigation, white content surfaces, cool light-gray canvas, indigo-blue primary accent.
- Style: restrained, modern productivity UI with clear hierarchy, soft radii and subtle borders.
- Reusable Figma components: Sidebar Navigation Item, Mail List Row.

## GitHub implementation

The current web prototype is in [index.html](./index.html). It is a static frontend demonstration. The UI interactions are local demo behavior only; it does not yet authenticate users or deliver real email.

## Next implementation milestones

1. Implement the inbox UI as React + TypeScript components.
2. Add accessible message detail and compose flows.
3. Build UMNIK ID authentication and account settings.
4. Design and implement backend mail storage and safe mail transport.
5. Configure a verified domain, DNS, SMTP/IMAP infrastructure, abuse prevention and operational monitoring before public launch.
