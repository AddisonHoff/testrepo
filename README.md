# HCP GTM Intelligence

Turn NPPES and CMS provider data into a self-serve GTM database that helps healthcare vendors find, segment, and monitor the exact practices and HCPs they should sell to.

## Product concept

HCP GTM Intelligence is a self-serve account-intelligence tool for healthcare vendors selling into independent outpatient practices.

The product is not a generic database of every healthcare provider. NPPES is already public, and raw access to it is not the value. The value is the normalization layer:

```text
messy provider records
-> normalized practices and HCPs
-> commercially useful filters
-> account lists
-> territory planning
-> trigger alerts
-> CRM-ready export
```

## Positioning

**Headline:** Build targeted lists of healthcare practices and providers in minutes.

**Subheadline:** Search millions of HCP and practice records by specialty, geography, affiliation, provider count, and growth signals. Export the exact accounts your sales team should target.

**Short pitch:** Apollo for healthcare-provider GTM: build targeted lists of practices and clinicians using specialty, location, affiliations, utilization, ownership, and growth signals.

**Positioning statement:** For healthcare vendors selling into medical practices, HCP GTM Intelligence is a self-serve provider-intelligence platform that turns fragmented public healthcare data into targeted account lists and actionable sales triggers.

## Initial ICP

Start with vendors that sell to practices without requiring enterprise hospital procurement.

| ICP | Why they care | Useful targeting filters |
| --- | --- | --- |
| Medical-device vendors selling into outpatient specialties | Need targeted practice lists and territory planning | Specialty, provider count, procedure volume, geography, affiliations |
| Healthcare SaaS companies selling to practices | Need accounts likely to buy billing, scheduling, compliance, referral, or workflow tools | Practice size, specialty, ownership, location count, new-provider signals |
| Medical recruiters and staffing firms | Need practice and provider segmentation | Provider type, specialty, geography, affiliations |
| Billing, credentialing, and revenue-cycle vendors | Need new or growing practices and providers | New NPIs, practice changes, enrollment data, taxonomy |
| Lab, imaging, and diagnostic-service vendors | Need clinics likely to generate referrals or testing volume | Specialty, location, utilization, CLIA-related signals |
| Pharma and medtech field sales teams | Need territory lists and prioritization | Specialty, practice affiliation, prescribing or procedure proxies where available |

Do not start with hospitals. Hospital sales cycles are slower, more political, and less self-serve.

## Narrowest viable wedge

Best v1 wedge:

> A provider and practice database for vendors selling into outpatient specialty practices.

Start with one specialty cluster:

- Orthopedics
- Dermatology
- Behavioral health
- Physical therapy
- OB-GYN
- Primary care

The clearest first landing-page promise:

> Build a list of every independent orthopedic practice in your territory with 3+ providers, relevant specialties, practice locations, affiliations, and procedure-volume signals.

## Core workflow

Example user:

- Sales rep at a healthcare SaaS company selling prior-authorization software to orthopedic groups.

Query:

- Independent orthopedic practices
- California and Arizona
- 3-30 relevant providers
- Not hospital-owned
- At least 2 locations or growing provider count
- Exclude current CRM accounts

Output:

- 428 matching practices
- 2,140 associated providers
- 73 high-priority accounts
- 31 practices with recent provider additions
- 18 practices with new locations

Actions:

- Save list
- Export accounts and contacts
- Sync to HubSpot or Salesforce
- Receive weekly new-account alerts

## Product capabilities

### Search and filters

Users can search and segment by:

- Specialty and taxonomy code
- Provider type
- Individual vs. organization
- State, county, ZIP, and radius
- Practice location
- Number of providers at a practice
- Practice affiliation
- Hospital affiliation
- Newly enumerated provider
- Active vs. deactivated NPI
- Organization name
- Independent vs. health-system affiliated
- Medicare participation
- Procedure-volume signals
- Ownership signals

### Account building

Filtered results produce CRM-ready account records:

- Practice name
- Practice locations
- Provider count
- Specialties
- Individual HCPs
- NPI
- Phone
- Website, when enriched
- Email, when contractually enriched
- Hospital or group affiliations
- Commercial-priority score
- Reason the account matches

### Exports and workflow

Users can:

- Export CSV
- Save lists
- Push to HubSpot
- Push to Salesforce
- Download territory maps
- Create trigger alerts

### Trigger alerts

Recurring subscription value comes from monitoring meaningful change:

- New provider appears in a territory
- Provider joins or leaves a practice
- New practice location appears
- Practice adds a specialty
- New organization NPI appears
- Practice grows above a provider-count threshold
- Ownership or affiliation changes
- Medicare enrollment changes
- Facility ownership changes
- New lab or healthcare facility appears

## Data-source strategy

Do not ingest everything upfront. Use NPPES as the identity layer, then selectively enrich records only when a user searches, saves, or exports a list.

| Priority | Data source | What it adds | Why it matters for GTM | Pull strategy |
| --- | --- | --- | --- | --- |
| 1 | NPPES API | NPI, name, organization name, taxonomy, practice address, phone, status, enumeration date | Basic provider discovery | Query live and cache results |
| 2 | CMS Doctors & Clinicians API | Practice groups, enrollment records, addresses, group affiliations | Turns individual HCPs into targetable practices | Enrich searched or exported providers |
| 3 | CMS Facility Affiliation Data | Clinician relationships with hospitals and other facilities | Helps distinguish independent practices from health-system-affiliated providers | Enrich profiles and accounts |
| 4 | Medicare Fee-for-Service Public Provider Enrollment | PECOS-derived enrollment records | Confirms active Medicare enrollment and adds organizational context | Enrich saved accounts |
| 5 | Medicare Physician & Other Practitioners data | Procedure utilization, service counts, payments, submitted charges by NPI and HCPCS code | Creates commercial-priority scores for medtech, lab, SaaS, and billing vendors | Pull only for high-value specialties |
| 6 | Practice websites | Website, services, physician bios, locations, contact page, booking system, specialty details | Adds real sales context that government datasets miss | Crawl only selected accounts |
| 7 | Email and firmographic enrichment vendor | Work emails, domains, LinkedIn URLs, company details | Makes exports outreach-ready | Enrich only exported contacts |

### Layer 1: provider identity

Use NPPES for:

- Individual and organization NPIs
- Provider names and organization names
- Taxonomy classifications
- Practice addresses
- Phone numbers
- NPI status
- Enumeration dates
- Additional practice locations

NPPES is the search entry point, not the finished product. An NPI does not prove that a provider is licensed, credentialed, active, or commercially relevant.

### Layer 2: practice and affiliation graph

Use CMS Doctors & Clinicians data to answer:

- Which clinicians work at the same practice?
- How many relevant providers are in the group?
- Which practice locations belong together?
- Which group affiliations are stable enough to treat as target accounts?

Use CMS Facility Affiliation Data to label accounts:

- Independent outpatient practice
- Hospital affiliated
- Health-system affiliated
- Facility relationship unknown

### Layer 3: commercial-priority signals

Use CMS utilization datasets selectively to create filters such as:

- Orthopedic providers with high joint-injection volume
- Dermatologists with high biopsy volume
- Physical therapists with meaningful Medicare volume
- Cardiology practices with high diagnostic-testing activity

For medtech and pharma use cases, add Open Payments only when the ICP needs relationship or KOL intelligence.

For lab and diagnostic vendors, add CLIA datasets only when the ICP needs lab demographics and testing-service information.

### Layer 4: enrichment

Government datasets provide structure. They do not provide complete outbound context.

Enrich selected accounts with:

- Practice website
- Services
- Provider bios
- Locations
- Contact page
- Online booking system
- Specialty keywords
- Work emails, when contractually permitted
- CRM account ownership and pipeline context

Do not pretend NPPES provides reliable outbound emails. Start with phone, address, specialty, and practice intelligence. Add email enrichment separately.

## Data model

Primary entities:

- `providers`
- `organizations`
- `practice_locations`
- `affiliations`

Supporting tables:

- `taxonomies`
- `licenses`
- `enrollments`
- `utilization_metrics`
- `ownership_records`
- `facility_records`
- `trigger_events`
- `enrichment_records`
- `saved_lists`
- `exports`

Entity resolution is the product. Customers pay for answers to questions like:

- Which clinicians belong to the same practice?
- Which locations belong to the same organization?
- Is this independent or health-system owned?
- How many relevant providers work there?
- Is this a new practice or merely a duplicate address?
- Did a meaningful change occur this month?

## Minimal v0

Build only:

1. NPPES API for provider discovery by specialty and geography.
2. CMS Doctors & Clinicians API for practice grouping.
3. Practice website enrichment for domains, services, and locations.
4. Supabase for cached normalized results.
5. CSV export for outreach-ready account lists.
6. Saved searches with weekly reruns.
7. Alerts for new providers and new practice locations.

Ship:

- Search
- Filters
- Practice grouping
- Provider profiles
- CSV export
- Saved lists
- Weekly new-provider alerts
- Weekly new-location alerts

Defer:

- National bulk ingestion
- Hospitals as the primary market
- Full API product
- Broad facility intelligence
- Upfront email enrichment for every record
- Every healthcare vertical

## SaaS packaging

| Plan | Price | Included |
| --- | --- | --- |
| Starter | $99/month | 1 user, saved searches, CSV exports, basic filters, 1 state, monthly refresh |
| Growth | $299/month | Multiple states, advanced filters, practice grouping, affiliation data, weekly trigger alerts, CRM export |
| Pro | $749+/month | National access, API, daily refresh, higher export limits, team seats, custom scoring, CRM integrations |

The API is not the first product. The first product is the self-serve search and export workflow.

## Landing-page benefits

- Find every relevant practice in your territory.
- Prioritize accounts using provider and affiliation signals.
- Export CRM-ready lists without manual research.

## Product boundary

This product should answer:

> Show me every independent orthopedic practice in California with at least three providers, their locations, associated HCPs, website, phone number, and recent growth signals.

That is a GTM product. A searchable NPI mirror is not.
