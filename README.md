# Clinic AI Concierge website

The website for an AI front desk service for aesthetic clinics in Singapore. The service is built around **Kate**, an AI assistant that answers patients on WhatsApp, Instagram and Facebook Messenger.

**Live site:** https://keitgh.github.io/clinic-ai-concierge/
**Live demo of Kate:** https://keitgh.github.io/clinic-chatbot-demo/

## What's on the site
- The problem: where clinics lose patients, from enquiry to rebooking
- Kate's team: five agents that work with patients, and four that work for the clinic team (morning report, follow-up drafts, hot-lead alerts, Friday scorecard)
- Features, safety for medical clinics, and how the service is set up around each clinic
- **What does your clinic need?**: a checklist that suggests which agents to start with, then sends the clinic's priorities to you on WhatsApp or by email
- FAQ and contact

## Change the name, contacts or channels
Edit **`config.js`**. Everything on the site updates from it, with no code changes:

| Setting | What it does |
|---|---|
| `name` | The business name shown everywhere |
| `assistant` | The AI assistant's name (Kate) |
| `email` | Email for the contact section and the "Email it" button |
| `whatsapp` | WhatsApp number, digits only with the country code, for example `6591234567` |
| `phoneDisplay` | How the number is shown, for example `+65 9123 4567` |
| `messenger` | Facebook Page username. Fill it in to add a Messenger button |
| `instagram` | Instagram username. Fill it in to add an Instagram button |
| `demoContacts` | `true` shows a note that the contact details are placeholders. Set to `false` when they're real |

The email and WhatsApp number in `config.js` are **demo placeholders** that can't reach anyone: `example.com` is a reserved demo domain, and Singapore numbers never start with 0. Replace them before sharing the site with clinics.

## Notes
- Plain HTML, CSS and JavaScript, with no build step. GitHub Pages serves it from the `main` branch.
- All text and design are original. The site names no other companies, and makes no claims about results, prices or guarantees.
- The sample conversation uses sample prices.
