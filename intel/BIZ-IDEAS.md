# BIZ IDEA: Local Business Website Generator

## Concept
Scrape local businesses from Google Business Profile → auto-generate clean websites → email owner with preview + payment link → close deals at $499/site.

## Revenue Model
- 100 emails/day × 2% conversion = 2 sales/day
- $499/sale × 2/day × 30 days = $29,940/mo
- Recurring: offer $49/mo hosting/maintenance upsell

## Pipeline (automated)
1. SCRAPE: Pull business name, address, phone, hours, photos, reviews from Google Business Profile
2. GENERATE: Auto-build clean, mobile-first website from scraped data (template engine)
3. PREVIEW: Host preview on a temp subdomain (e.g., preview.americanmadeproperties.biz/business-name)
4. EMAIL: Send personalized cold email with preview link + Stripe payment link
5. ACTIVATE: On payment, map to custom domain or subdomain, go live
6. UPSELL: Monthly hosting/maintenance at $49/mo

## Tech Stack
- Scraper: Google Business Profile API or SerpAPI
- Generator: Template engine (HTML/CSS from Chandler's library)
- Preview hosting: GitHub Pages or Netlify (free tier)
- Email: Mailgun or SendGrid (transactional)
- Payments: Stripe checkout link
- CRM: Notion or Linear for tracking leads/conversions

## Team Assignments
- Dwight: scrape + research local business data
- Chandler: build 3-5 website templates (restaurant, salon, contractor, retail, service)
- Kelly: write cold email templates (3 variants for A/B testing)
- Ross: wire scraper → generator → email pipeline
- Monica (Sarg): coordinate, QA, close loop verification
- Brian: close sales deals, handle objections, upsell

## Timeline
- Week 1: Build scraper + 3 templates + email pipeline
- Week 2: Test with 20 businesses, refine templates and emails
- Week 3: Scale to 100 emails/day
- Week 4: Optimize conversion, add upsell flow

## Risks & Mitigations
- CAN-SPAM compliance: include unsubscribe, physical address, honest subject lines
- Google scraping limits: use SerpAPI or official API to stay compliant
- Email deliverability: warm up domain, use proper SPF/DKIM/DMARC
- Quality control: every generated site gets a browser-check before email sends

## Status
- APPROVED by Brian
- Awaiting team kickoff
