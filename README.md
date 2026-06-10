[Website Company Enrichment](https://apify.com/pink_comic/website-company-enrichment?fpr=data)

# Website Company Enrichment

Enrich any company domain with structured business intelligence. No API keys required.

## What it does

Given a list of company domains, this actor visits each website and extracts:

- **Company info** -- name, description, industry (from JSON-LD structured data and meta tags)
- **Contact details** -- email addresses, phone numbers, physical addresses
- **Social profiles** -- LinkedIn, Twitter/X, Facebook, GitHub, YouTube, Instagram
- **Technical signals** -- tech stack detection (WordPress, Shopify, React, HubSpot, Stripe, 25+ technologies)
- **SEO data** -- meta title, meta description, language, SSL status
- **Brand assets** -- logo URL, favicon URL

The actor scrapes the homepage plus /about and /contact pages to maximize data coverage.

## Use cases

- **B2B sales prospecting** -- enrich a lead list with emails, phones, and social profiles before outreach
- **CRM data population** -- fill in missing company fields from just a domain
- **Competitive analysis** -- map competitor tech stacks and social presence
- **Lead qualification** -- use company description, industry, and tech signals to score leads
- **Market research** -- build company profiles at scale

## Input

| Field | Type | Description |
| --- | --- | --- |
| domains | array | List of company domains or URLs (e.g., stripe.com, hubspot.com) |
| maxResults | integer | Maximum domains to enrich (default: 10) |

## Output fields

| Field | Description |
| --- | --- |
| domain | Clean domain name |
| url | Final URL after redirects |
| companyName | Company name (from JSON-LD or meta title) |
| companyDescription | Company description |
| industry | Industry classification (from JSON-LD) |
| emails | Email addresses found on homepage, about, and contact pages |
| phoneNumbers | Phone numbers (from tel: links and page content) |
| addresses | Physical addresses (from JSON-LD) |
| socialLinkedIn | LinkedIn company page URL |
| socialTwitter | Twitter/X profile URL |
| socialFacebook | Facebook page URL |
| socialGitHub | GitHub organization URL |
| socialYouTube | YouTube channel URL |
| socialInstagram | Instagram profile URL |
| logoUrl | Company logo or OG image URL |
| faviconUrl | Favicon URL |
| language | Website language |
| metaTitle | Page title |
| metaDescription | Meta description |
| techStack | Detected technologies (e.g., WordPress, React, HubSpot) |
| hasSSL | Whether the site uses HTTPS |
| statusCode | HTTP response status code |

## Example input

```
{
    "domains": ["stripe.com", "hubspot.com", "notion.so"],
    "maxResults": 10
}
```

## Pricing

$0.004 per result ($0.40 per 1,000 domains). Charged automatically via Apify platform usage.

## Compared to alternatives

This actor is a **Clearbit alternative** that requires no API key, no monthly subscription, and no minimum commitment. Pay only for what you use. Works with any domain -- no database lookup required, data is scraped fresh from the actual website.