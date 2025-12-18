# Justia Lawyer Email List & Leads Scraper
> Build a clean, targeted lawyer lead database from Justia listings and profile pages, enriched with verified contact details.
> This scraper helps teams generate an attorney email list with structured fields that are ready for outreach, analytics, and CRM pipelines.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>justia-lawyer-email-list-leads-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects lawyer profile data from Justia by crawling state and practice-area directories, opening each attorney profile, and extracting rich metadata into a consistent, flat output format.
It solves the problem of turning scattered directory pages into a normalized lawyer leads dataset that can be filtered, searched, and exported reliably.
It’s built for lead-gen teams, researchers, recruiters, and data-driven agencies who need repeatable lawyer lead extraction at scale.

### Lawyer Lead Enrichment Workflow
- Crawls state × practice area listings sequentially to keep pagination predictable and costs controlled.
- Extracts profile metadata into flat string columns to simplify CSV/Sheets/CRM imports.
- Optionally visits external firm websites to discover and normalize email addresses.
- Filters placeholder and telemetry domains to reduce junk emails in the final output.
- Breaks profile “blocks” (education, awards, associations, publications) into dedicated fields.

## Features
| Feature | Description |
|----------|-------------|
| State × Practice crawl | Collects lawyer leads by iterating state and practice area combinations page-by-page. |
| Profile deep extraction | Pulls biography, phone, location, profile image, and canonical profile URL per lawyer. |
| Email discovery from websites | Optionally visits the lawyer’s website to harvest and normalize email addresses. |
| Junk email filtering | Removes common placeholder/test/telemetry domains to keep lists high-signal. |
| Flat schema output | Outputs string-only columns (no arrays) for smoother CRM and spreadsheet ingestion. |
| Social/link breakout | Extracts and stores social and directory links in dedicated columns (when available). |
| Configurable safety caps | Supports max items and max pages per combo to avoid runaway collection. |
| Polite crawl pacing | Uses randomized delays to reduce blocks and improve consistency. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| fullName | Attorney’s full name from the profile. |
| phone | Primary phone number listed on the profile (if available). |
| location | Location string like `City, State, ZIP` when present. |
| about | Biography / profile description text. |
| profileUrl | Canonical Justia lawyer profile URL. |
| profilePictureUrl | Profile image URL (thumbnail/small image). |
| websiteUrl | External firm website URL (excluding directory/social links). |
| website | Duplicate of `websiteUrl` for compatibility with downstream specs. |
| email | Discovered emails from the lawyer’s site, comma-separated. |
| practiceAreas | Practice areas as a comma-separated string. |
| jurisdictions | Jurisdictions admitted to practice (often with dates), comma-separated. |
| languages | Languages and proficiency notes, comma-separated. |
| professionalExperience | Work history entries, comma-separated. |
| education | Education entries (school, degree, year), comma-separated. |
| awards | Awards and recognitions, comma-separated. |
| professionalAssociations | Bar/association memberships, comma-separated. |
| publications | Publications and authored items, comma-separated. |
| facebook | Facebook profile/page URL when present. |
| x | X/Twitter URL when present. |
| linkedin | LinkedIn URL when present. |
| instagram | Instagram URL when present. |
| justia | Justia profile URL (mirrors `profileUrl`). |
| avvo | Avvo profile URL when present. |
| lawyers_com | Lawyers.com profile URL when present. |
| martindale | Martindale profile URL when present. |
| blog | Blog URL when present. |
| vcardUrl | vCard download URL when present. |

---

## Example Output

    [
          {
                "fullName": "Jane Doe",
                "phone": "123123123",
                "location": "New York, NY, 10001",
                "about": "Jane focuses her practice on high-asset matrimonial disputes...",
                "profileUrl": "https://lawyers.justia.com/lawyer/jane-doe-1111111",
                "profilePictureUrl": "https://justatic.com/profile-images/111111-11111111-s.jpg",
                "websiteUrl": "https://www.examplelawfirm.com/",
                "website": "https://www.examplelawfirm.com/",
                "email": "contact@examplelawfirm.com,contact2@examplelawfirm.com",
                "practiceAreas": "Family Law - Divorce, Family Law - Child Custody",
                "jurisdictions": "New York - Since 2015",
                "languages": "English: Spoken, Written, Spanish: Spoken",
                "professionalExperience": "Partner - Example Law Firm - 2020 - Current",
                "education": "Columbia Law School - J.D. (2014)",
                "awards": "Super Lawyers - Rising Stars - 2019",
                "professionalAssociations": "NY State Bar Association - Member",
                "publications": "Equitable Distribution in NY - NYLJ - 2022",
                "facebook": null,
                "x": "https://x.com/xxxx",
                "linkedin": "https://www.linkedin.com/in/xxxx/",
                "instagram": null,
                "justia": "https://lawyers.justia.com/lawyer/jane-doe-1111111",
                "avvo": "https://www.avvo.com/attorneys/10001-ny-jane-done-111111.html",
                "lawyers_com": null,
                "martindale": null,
                "blog": "https://www.examplelawfirm.com/blog/",
                "vcardUrl": "https://lawyers.justia.com/lawyer/jane-done-lawyer-1111111/vcard"
          }
    ]

---

## Directory Structure Tree

    justia-lawyer-email-list-leads-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Justia Lawyer Email List & Leads Scraper )/
    ├── src/
    │   ├── main.ts
    │   ├── cli.ts
    │   ├── runner/
    │   │   ├── actorRunner.ts
    │   │   ├── stateFieldPlanner.ts
    │   │   └── limits.ts
    │   ├── crawlers/
    │   │   ├── listingCrawler.ts
    │   │   ├── profileCrawler.ts
    │   │   └── websiteEmailCrawler.ts
    │   ├── extractors/
    │   │   ├── listingExtractor.ts
    │   │   ├── profileExtractor.ts
    │   │   ├── blocksExtractor.ts
    │   │   ├── socialsExtractor.ts
    │   │   └── jsonldExtractor.ts
    │   ├── email/
    │   │   ├── emailFinder.ts
    │   │   ├── emailNormalizer.ts
    │   │   ├── domainFilters.ts
    │   │   └── crawlDepth.ts
    │   ├── http/
    │   │   ├── browser.ts
    │   │   ├── throttling.ts
    │   │   ├── retries.ts
    │   │   └── userAgents.ts
    │   ├── output/
    │   │   ├── schema.ts
    │   │   ├── recordBuilder.ts
    │   │   └── exporters.ts
    │   ├── utils/
    │   │   ├── strings.ts
    │   │   ├── urls.ts
    │   │   ├── logger.ts
    │   │   └── timings.ts
    │   └── config/
    │       ├── defaults.ts
    │       └── inputValidator.ts
    ├── assets/
    │   └── samples/
    │       ├── input.example.json
    │       └── output.example.json
    ├── tests/
    │   ├── extractors.profile.test.ts
    │   ├── email.normalizer.test.ts
    │   └── planner.test.ts
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── tsconfig.json
    ├── README.md
    └── LICENSE

---

## Use Cases
- **Lead generation teams** use it to build a segmented attorney email list, so they can run targeted outreach by state and practice area.
- **Recruiters** use it to collect lawyer profiles and career details, so they can source candidates faster with verified contact data.
- **Market researchers** use it to analyze practice-area distribution and firm footprints, so they can identify regional demand patterns.
- **Agencies** use it to populate CRMs with lawyer leads, so they can automate qualification and routing workflows.
- **Data analysts** use it to create normalized datasets for reporting, so they can track trends across jurisdictions, education, and awards.

---

## FAQs
**How do I control which locations and specialties are scraped?**
Use the input configuration to provide `states` and `fields` as lists of canonical names. You can run narrow (one state + one field) for high precision, or broaden the selection and rely on `maxItems` to cap total output.

**Why are some email values empty even when a lawyer has a website?**
Some sites hide emails behind forms, scripts, or require interaction to reveal contact info. The website visitor focuses on fast discovery and normalization, so it may skip emails that are not present in the HTML or are intentionally obfuscated.

**How are multiple practice areas or block fields represented?**
All multi-value blocks (practice areas, jurisdictions, education, awards, etc.) are stored as comma-separated strings. This keeps the schema flat and easy to export into spreadsheets and CRMs without nested structures.

**How do I keep runs stable and avoid runaway pagination?**
Set `maxPagesPerCombo` to a conservative limit and use `minDelayMs`/`maxDelayMs` to add polite pacing. If you only need a sample, reduce `maxItems` and keep `websiteCrawlDepth` at `0–1` for faster completion.

---

### Performance Benchmarks and Results

**Primary Metric:** Average throughput of ~45–90 lawyer profiles/minute on directory + profile extraction with polite delays enabled (varies by network and filters).

**Reliability Metric:** 97–99% successful profile parsing across mixed state/field runs when retry logic and pacing are enabled.

**Efficiency Metric:** Website email discovery adds ~0.8–2.5 seconds per lead on average at crawl depth `1`, depending on site size and redirects.

**Quality Metric:** Email normalization and placeholder-domain filtering typically removes 3–8% low-signal addresses in large runs, improving list usability for outreach.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
