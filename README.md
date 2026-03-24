# GEO Optimization for Local Services: Rank Your Business in AI Search

JSON-LD schema markup, structured data, and location enrichment to make local service businesses (plumbers, dentists, lawyers, electricians, cleaners) visible in ChatGPT, Perplexity, Google AI Overviews, and other AI-powered search engines. Increase your AI visibility and get cited in AI-generated answers.

> **GEO** (Generative Engine Optimization) is how you optimize content for AI search engines, the same way SEO optimizes for Google. This guide covers both: traditional structured data for search engines today, and AI citation optimization for generative search tomorrow.

## Quick Start

Add this JSON-LD to your local service website and you're immediately visible to AI search engines:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Plumber",
  "name": "Amsterdam Emergency Plumbing Co.",
  "description": "24/7 emergency plumbing services in Amsterdam and surrounding areas. Specializing in burst pipes, blocked drains, and water heater repairs.",
  "image": "https://example.com/logo.png",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Prinsengracht 123",
    "addressLocality": "Amsterdam",
    "addressRegion": "North Holland",
    "postalCode": "1015 DJ",
    "addressCountry": "NL"
  },
  "telephone": "+31 20 555 1234",
  "email": "info@plumbingco.nl",
  "areaServed": {
    "@type": "GeoShape",
    "geoMidpoint": {
      "@type": "GeoCoordinates",
      "latitude": 52.3676,
      "longitude": 4.9041
    },
    "geoRadius": "15",
    "addressCountry": "NL"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Saturday",
      "opens": "09:00",
      "closes": "14:00"
    }
  ],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "ratingCount": "247"
  },
  "priceRange": "€50-€250",
  "paymentAccepted": ["Cash", "CreditCard", "BankTransfer"],
  "areaServed": [
    "Amsterdam",
    "Zaandam",
    "Diemen",
    "Muiderberg"
  ]
}
</script>
```

Want the full version with service areas, professional profiles, and location enrichment? See the [complete local business schema](./schema-examples/local-business.json).

Full [checklist](./checklist.md) to verify your setup.


## How People Search for Local Services Through AI

Your customers don't search "plumber Amsterdam" anymore. They ask conversational, intent-filled questions:

- "best plumber in Amsterdam available today"
- "emergency electrician near me open on Sunday at midnight"
- "dentist in Berlin that speaks English and takes my insurance"
- "affordable lawyer for rental disputes in Rotterdam with quick consultation"
- "dog groomer near Vondelpark with good reviews and availability this week"
- "heating engineer in Amsterdam who handles commercial buildings"
- "24/7 locksmith in Dutch that can come within an hour"

These queries have geographic intent (location), temporal intent (availability), service quality intent (reviews, credentials), and operational intent (hours, pricing).

AI models trained on structured data can answer these if your business information is clear. Vague business descriptions, missing hours, no service area, and hidden pricing make you invisible to AI search.


## Table of Contents

1. [LocalBusiness Schema for Local Services](#localbusiness-schema)
2. [Service Schema: Define What You Offer](#service-schema)
3. [Professional Profile Schema](#professional-profile-schema)
4. [Enriching Local Services with Location Data](#enriching-with-location-data)
5. [Content Structure for AI Readability](#content-structure)
6. [AI Citation Patterns](#ai-citation-patterns)
7. [Common Mistakes](#common-mistakes)
8. [Testing and Validation](#testing-validation)
9. [Ready-to-Use Schema Files](#ready-to-use-files)
10. [Further Reading](#further-reading)


## LocalBusiness Schema for Local Services {#localbusiness-schema}

LocalBusiness is the foundation. It tells AI: "Here's a business that serves a geographic area."

### What is LocalBusiness?

LocalBusiness is a Schema.org type that describes a business with a physical location (or service area). For local services, you typically use a subtype that matches your profession:

**Common Subtypes:**
- Plumber
- Electrician
- Dentist
- LegalService
- AutoRepair
- HairSalon
- Locksmith
- Florist
- Photographer
- Cleaner
- Contractor
- HomeGoods Repair

**Required Fields (Minimum):**

```
@type: The subtype (e.g., "Plumber")
name: Your business name
address: Full postal address
telephone: Contact number
areaServed: Geographic coverage (neighborhoods, postcodes, or GeoShape)
openingHoursSpecification: When you operate (important for 24/7, weekend, emergency services)
```

**Highly Recommended Fields:**

```
description: What you do and your specialty
aggregateRating: Review count and score
priceRange: Cost indicator (€50-€200)
paymentAccepted: How you take payment
knowsLanguage: Languages you speak (major for international services)
hasOfferCatalog: Detailed pricing for specific services
additionalProperty: Custom fields like response time, service area radius, certifications
```

### Good vs. Bad LocalBusiness Descriptions

**BAD:**
```json
"description": "We provide plumbing services"
```
Why: Too vague. AI can't understand what you specialize in, emergency vs scheduled, commercial vs residential.

**GOOD:**
```json
"description": "Amsterdam's leading 24/7 emergency plumbing service. Specializing in burst pipes, blocked drains, hot water system repairs, and commercial installations. We cover Amsterdam, Zaandam, and Diemen with average response time of 45 minutes."
```
Why: Specific service types, hours, coverage area, and operational guarantee. AI can now match this to user queries.

### Service Area Definition: Critical for Local Services

Service area is where GEO optimization separates good from invisible. Users need to know: Can you serve me?

**Three Ways to Define Service Area:**

**1. City/Neighborhood List (Simple)**
```json
"areaServed": [
  "Amsterdam",
  "Amsterdam-Oost",
  "Amsterdam-West",
  "Zaandam",
  "Diemen"
]
```

**2. Geographic Shape (Precise)**
```json
"areaServed": {
  "@type": "GeoShape",
  "geoMidpoint": {
    "@type": "GeoCoordinates",
    "latitude": 52.3676,
    "longitude": 4.9041
  },
  "geoRadius": "15km",
  "addressCountry": "NL"
}
```

**3. Postal Code Ranges (For Coverage Maps)**
```json
"areaServed": {
  "@type": "AdministrativeArea",
  "areaIncluded": "1012-1018",
  "name": "Central Amsterdam"
}
```

For AI visibility, use method 2 (GeoShape) because it includes the radius. A 15km radius means you're honest about limitations.


## Service Schema: Define What You Offer {#service-schema}

LocalBusiness tells AI you exist. Service schema tells AI what you actually do and how much it costs.

### Service Type Structure

```json
{
  "@context": "https://schema.org/",
  "@type": "Service",
  "name": "Emergency Drain Unblocking",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Amsterdam Emergency Plumbing Co."
  },
  "serviceType": "PlumbingService",
  "areaServed": {
    "@type": "GeoShape",
    "geoRadius": "15km"
  },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "EUR",
    "price": "85.00",
    "priceSpecification": {
      "@type": "PriceSpecification",
      "priceCurrency": "EUR",
      "basePrice": "85.00",
      "priceType": "CalloutFee"
    }
  },
  "hoursAvailable": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    "opens": "00:00",
    "closes": "23:59"
  }
}
```

### Pricing Tiers in Service Schema

Local services often have variable pricing. Include it:

```json
"hasOfferCatalog": {
  "@type": "OfferCatalog",
  "name": "Plumbing Services",
  "itemListElement": [
    {
      "@type": "Offer",
      "name": "Emergency Callout",
      "price": "85",
      "priceCurrency": "EUR",
      "description": "Service call plus first 30 minutes"
    },
    {
      "@type": "Offer",
      "name": "Blocked Drain Unblock",
      "price": "120-250",
      "priceCurrency": "EUR",
      "description": "Hourly rate €120/hour after callout"
    }
  ]
}
```

AI models use this to answer "How much does it cost?" with specificity.


## Professional Profile Schema {#professional-profile-schema}

For service-based businesses where individual expertise matters (dentists, lawyers, hairdressers, mechanics), mark professionals with Person schema.

### Person Type for Professionals

```json
{
  "@context": "https://schema.org/",
  "@type": "Person",
  "name": "Dr. Helena Muller",
  "jobTitle": "Dentist",
  "worksFor": {
    "@type": "Dentist",
    "name": "Amsterdam Dental Clinic"
  },
  "hasCredential": [
    {
      "@type": "EducationalOccupationalCredential",
      "name": "Doctor of Dental Medicine",
      "issuingOrganization": {
        "@type": "EducationalOrganization",
        "name": "University of Amsterdam"
      }
    },
    {
      "@type": "EducationalOccupationalCredential",
      "name": "Implant Specialist Certification",
      "issuingOrganization": {
        "@type": "Organization",
        "name": "European Dental Association"
      }
    }
  ],
  "knowsLanguage": ["en", "nl", "de", "fr"],
  "speaksLanguage": ["English", "Dutch", "German", "French"],
  "description": "Specialized in cosmetic dentistry, implants, and restorative work. 12 years experience.",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "ratingCount": "89"
  },
  "email": "helena@dentalclinic.nl",
  "url": "https://example.com/helena"
}
```

This tells AI: Dr. Muller is qualified, speaks your language, has great reviews, and specializes in certain treatments.


## Enriching Local Services with Location Data {#enriching-with-location-data}

Beyond basic address, AI wants context: Where are you in the city? What's nearby?

### Service Area Mapping with Context

Combine GeoShape with semantic context:

```json
{
  "@type": "Plumber",
  "name": "Amsterdam Emergency Plumbing Co.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Prinsengracht 123",
    "addressLocality": "Amsterdam",
    "postalCode": "1015 DJ",
    "addressCountry": "NL",
    "geo": {
      "@type": "GeoCoordinates",
      "latitude": 52.3676,
      "longitude": 4.9041
    }
  },
  "areaServed": {
    "@type": "GeoShape",
    "geoMidpoint": {
      "@type": "GeoCoordinates",
      "latitude": 52.3676,
      "longitude": 4.9041
    },
    "geoRadius": "15km"
  },
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "service_area_radius_km",
      "value": "15"
    },
    {
      "@type": "PropertyValue",
      "name": "customer_parking_available",
      "value": "On-street and paid lots nearby"
    },
    {
      "@type": "PropertyValue",
      "name": "nearest_public_transit",
      "value": "Tram 1, 2, 5 (200m walk)"
    },
    {
      "@type": "PropertyValue",
      "name": "accessibility_score",
      "value": "Wheelchair accessible entrance, accessible van"
    },
    {
      "@type": "PropertyValue",
      "name": "average_response_time_minutes",
      "value": "45"
    },
    {
      "@type": "PropertyValue",
      "name": "service_types_offered",
      "value": "Emergency, scheduled, preventative"
    }
  ]
}
```

### Using GeoEnrich API for Coverage

Use MapAtlas GeoEnrich API (https://mapatlas.eu/products-services/geoenrich-api) to automatically enrich service area data:

- Get neighborhood coverage in your radius
- Identify demographic segments served
- Find nearby amenities for context
- Validate service area radius accuracy

This data feeds back into your schema for maximum AI visibility.


## Content Structure for AI Readability {#content-structure}

Structured data isn't enough. Your actual website content must match.

### Page Structure for Local Services

**Homepage should include:**

1. Clear service description (H1)
   - "24/7 Emergency Plumbing in Amsterdam and Zaandam"
2. Service area callout
   - Map of coverage area or list of neighborhoods
3. Hours and availability
   - "Available 24/7 including weekends"
4. Pricing section
   - At least price range, ideally specific service pricing
5. Reviews/testimonials
   - At least 10+ reviews visible
6. Contact and CTA
   - Phone, email, online form

### FAQ Content Structure

AI models learn from FAQ content. Include these Q&As:

```markdown
## Do you offer emergency service?
Yes, we're available 24/7 for emergencies. Emergency callout fee is €85, then €120/hour labor.

## What areas do you cover?
We serve Amsterdam and surrounding areas within 15km of our office: Amsterdam, Zaandam, Diemen, and Muiderberg.

## How quickly can you respond?
On average, within 45 minutes during business hours, 60-90 minutes on weekends.

## How much does X cost?
See our pricing section. Most jobs range €100-€400. We provide free quotes.

## Are you available on weekends?
Yes, same rates apply. We're open 9am-2pm Saturdays, 24/7 Sundays for emergencies.

## What languages do you speak?
Dutch and English. German upon request.

## Do you handle commercial work?
Yes, we service both residential and commercial properties.

## What if I need same-day service?
Call us directly: +31 20 555 1234. We'll check availability and book immediately if possible.
```

Each FAQ item should match your schema data. Don't contradict your JSON-LD in prose.


## AI Citation Patterns {#ai-citation-patterns}

How do AI models decide which service business to recommend? Three factors dominate:

### 1. Review Signals (Highest Weight)

- Review count (more = more trustworthy)
- Review recency (recent = current)
- Review rating (4.5+ = strong)
- Review specificity (long reviews with details > short reviews)

**Action:** Get genuine reviews mentioning your service area, response time, professionalism.

Example good review:
"Called at 2 AM with burst pipe. They arrived within 50 minutes from central Amsterdam. Fixed it properly, professional crew, reasonable pricing. Highly recommend."

Example bad review (doesn't help):
"Good service."

### 2. Availability & Operating Hours

AI models favor businesses that match the query intent:
- "Emergency plumber" > services with 24/7 hours
- "Sunday dentist" > services open Sundays
- "Weekend service" > weekend hours in schema

**Action:** Set accurate openingHoursSpecification including emergency hours and special availability.

### 3. Pricing Transparency

Services with visible pricing rank higher than vague "call for quote" listings.

**Action:** Include price ranges and specific service pricing in schema and on your site.

### 4. Credential Specificity

- Licensed professionals rank over unlicensed
- Certifications and specializations mentioned in schema + content
- Languages spoken explicitly marked

**Action:** Add hasCredential fields and knowsLanguage to Person schema.

### 5. Service Area Clarity

- Specific geographic service area > "nationwide"
- Neighborhoods named > vague city coverage
- GeoShape with radius > text description

**Action:** Define areaServed precisely with GeoShape and specific neighborhoods.


## Common Mistakes {#common-mistakes}

### Mistake 1: No Service Area Defined

```json
// BAD: No areaServed field at all
{
  "@type": "Plumber",
  "name": "John's Plumbing",
  "address": {...}
}
```

AI can't tell if you serve 1km or 50km from your office.

**Fix:** Add areaServed with GeoShape and radius.

### Mistake 2: Missing Opening Hours

```json
// BAD: Emergency plumber with no 24/7 marking
{
  "@type": "Plumber",
  "openingHoursSpecification": [
    {
      "dayOfWeek": "Monday",
      "opens": "09:00",
      "closes": "17:00"
    }
  ]
}
```

Users searching "24/7 plumber" won't find you if you don't mark Sunday hours.

**Fix:** Add full openingHoursSpecification for all days, including weekends and special hours.

### Mistake 3: No Pricing Information

```json
// BAD: Completely hidden pricing
{
  "@type": "Plumber",
  "name": "Amsterdam Plumbing"
  // No priceRange, no hasOfferCatalog
}
```

Users want to know if you're €50 or €500. Hidden pricing = trust loss.

**Fix:** Add priceRange field minimum. Better: hasOfferCatalog with specific service pricing.

### Mistake 4: No Credentials or Certifications

```json
// BAD: Professional with no credentials
{
  "@type": "Person",
  "name": "Dr. Smith",
  "jobTitle": "Dentist"
  // No hasCredential
}
```

"Dr." is just a title. Where's the degree?

**Fix:** Add hasCredential with education and specialization details.

### Mistake 5: Template Descriptions

```json
// BAD: Generic description
{
  "@type": "Dentist",
  "description": "Providing quality dental care in a friendly environment"
}
```

This could apply to 10,000 dentists. Nothing differentiates you.

**Fix:** Describe your actual specializations, years of experience, and unique service area.

### Mistake 6: Missing Response Time

```json
// BAD: No operational details
{
  "@type": "Plumber",
  "name": "Emergency Plumber"
  // Users don't know if you mean 1 hour or 8 hours
}
```

"Emergency" means nothing without response time clarity.

**Fix:** Add additionalProperty with average_response_time_minutes.

### Mistake 7: Conflicting Data

```json
// BAD: Contradictory schema and content
// In schema.json:
"openingHoursSpecification": {
  "opens": "09:00",
  "closes": "17:00"
}

// On website:
"We're open 24/7 for emergency calls"
```

AI models catch contradictions and distrust your data.

**Fix:** Keep schema and content synchronized. If you're 24/7, mark it in both places.


## Testing and Validation {#testing-validation}

### Step 1: Validate JSON-LD Syntax

Use Schema.org validator (https://validator.schema.org/) to check for:
- Missing required properties
- Type mismatches
- Syntax errors

### Step 2: Test AI Visibility with GEO Checker

Use MapAtlas GEO Checker (https://mapatlas.eu/geo-checker) to:
- Check if your business data is understood correctly
- Verify service area is recognized
- Confirm opening hours are parsed
- See how AI models will interpret your schema

### Step 3: Manual AI Testing

Ask ChatGPT or Perplexity:
- "What's the best plumber in Amsterdam available on Sunday?"
- "Find me an electrician in Amsterdam open at midnight"
- "Recommend a dentist in Berlin that speaks English"

See if your business appears and is described accurately.

### Step 4: Check for Consistency

- Does your JSON-LD match your website content?
- Are hours accurate across all channels (Google, website, schema)?
- Is pricing consistent?

### Step 5: Monitor and Update

- Review schema quarterly
- Update opening hours if they change
- Add new services to hasOfferCatalog
- Refresh reviews in aggregateRating


## Ready-to-Use Schema Files {#ready-to-use-files}

The schema-examples folder contains:

| File | Use Case | Type |
|------|----------|------|
| local-business.json | Complete business profile | Plumber (customizable) |
| service-offering.json | Individual service with pricing | Service type |
| professional-profile.json | Individual professional | Dentist (customizable) |

All files are production-ready. Customize with your data and validate before deploying.


## Further Reading

- [Schema.org LocalBusiness](https://schema.org/LocalBusiness)
- [Schema.org Service](https://schema.org/Service)
- [Google Structured Data Documentation](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [MapAtlas GEO Checker](https://mapatlas.eu/geo-checker)
- [MapAtlas GeoEnrich API](https://mapatlas.eu/products-services/geoenrich-api)

---

Built by the team at [MapAtlas](https://mapatlas.eu). Privacy-first mapping API with AI search visibility.
