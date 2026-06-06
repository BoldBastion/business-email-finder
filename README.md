[Business Email Finder](https://apify.com/kojitheog/business-email-finder?fpr=data)

# Business Email Finder

Find contact emails for any list of businesses automatically. Visits each website and extracts owner/contact emails from homepages, contact pages, about pages, and footers.

## What it does

- Accepts a list of business website URLs
- Visits the homepage + common contact pages (/contact, /about, /contact-us, etc.)
- Extracts all valid email addresses found
- Filters out spam/system emails (noreply, donotreply, etc.)
- Outputs a clean list of emails per business

## Perfect for

- Completing your outreach pipeline after using a lead scraper
- Agencies doing cold email campaigns
- Sales teams that need direct contact info
- Anyone building a targeted email list

## Pairs perfectly with

- [Google Maps Lead Scraper](https://apify.com/kojitheog/google-maps-lead-scraper)
- [Yellow Pages Lead Scraper](https://apify.com/kojitheog/yellowpages-lead-scraper)

## Example input

```
{
  "websites": ["https://example-plumbing.com", "https://dallasroofing.com"],
  "businessNames": ["Example Plumbing", "Dallas Roofing Co"]
}
```

## Output fields

`businessName`, `website`, `emails`, `emailCount`, `status`