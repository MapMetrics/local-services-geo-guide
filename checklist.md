# GEO Optimization Checklist for Local Services

Use this checklist to ensure your local service business is fully optimized for AI search visibility.

---

## Schema Markup (10 items)

- [ ] LocalBusiness JSON-LD created and added to website
- [ ] Correct business subtype selected (Plumber, Dentist, Electrician, etc.)
- [ ] @context set to "https://schema.org/"
- [ ] Business name matches across all channels (website, Google, schema)
- [ ] Business address is complete and accurate (street, postal code, city, country)
- [ ] Telephone number included and formatted correctly
- [ ] Email address included
- [ ] Business logo/image URL added
- [ ] Website URL (same origin) included
- [ ] Schema validated with Schema.org validator (validator.schema.org)

---

## Service Area Definition (8 items)

- [ ] areaServed field is populated (not empty)
- [ ] Service area uses GeoShape with geoRadius (preferred method)
- [ ] geoRadius value is realistic and honest (not "999km")
- [ ] Specific neighborhoods or postcodes listed in addition to radius
- [ ] Service area matches actual operational coverage
- [ ] Service area is updated if business expands/contracts
- [ ] Multiple service areas supported (if applicable)
- [ ] GeoEnrich API used to validate coverage accuracy

---

## Business Description (5 items)

- [ ] Description is 2-3 sentences, not 1 sentence vague
- [ ] Description mentions specific services offered (not just "we provide X")
- [ ] Description includes any specializations or unique expertise
- [ ] Description mentions years of experience or team size
- [ ] Description avoids generic marketing language ("quality", "friendly", "professional")

---

## Service Definitions (8 items)

- [ ] Individual services defined in hasOfferCatalog
- [ ] Service names are specific (not just "Plumbing Services")
- [ ] Each service has a description explaining what's included
- [ ] Service types use correct Schema.org types (Service, Offer)
- [ ] Service descriptions match actual offerings
- [ ] Service names match website content
- [ ] Emergency services clearly marked in service definitions
- [ ] Special services or add-ons listed separately

---

## Opening Hours & Availability (10 items)

- [ ] openingHoursSpecification populated for all days of the week
- [ ] Monday-Friday hours are accurate
- [ ] Saturday hours included (even if closed)
- [ ] Sunday hours included (even if closed)
- [ ] Public holiday handling specified (if applicable)
- [ ] Emergency/after-hours service marked if available (opens 00:00, closes 23:59 for 24/7)
- [ ] Opening hours match website content exactly
- [ ] Opening hours match Google Business Profile hours
- [ ] Timezone is correct and unambiguous
- [ ] Special hours for holidays documented

---

## Pricing (7 items)

- [ ] priceRange included (at minimum)
- [ ] priceRange format correct (currency symbol + number range)
- [ ] hasOfferCatalog created with multiple service pricing tiers
- [ ] Each offer includes price, currency, and description
- [ ] Pricing matches actual website pricing
- [ ] Emergency/premium pricing clearly marked
- [ ] Payment methods listed (CreditCard, Cash, BankTransfer, etc.)

---

## Credentials & Certifications (6 items)

- [ ] Professional licenses included in hasCredential (if professional service)
- [ ] Educational degrees listed with issuing organizations
- [ ] Specialization certifications documented
- [ ] Years of experience mentioned in description or additionalProperty
- [ ] License numbers or registration IDs included (if public)
- [ ] Credentials are current and valid

---

## Languages (3 items)

- [ ] knowsLanguage field populated with language codes (en, nl, de, fr, etc.)
- [ ] speaksLanguage field populated with language names
- [ ] Language list matches actual staff capabilities

---

## Availability & Response Time (5 items)

- [ ] Average response time documented (additionalProperty)
- [ ] Response time is realistic (not "5 minutes" for all areas)
- [ ] Availability window clear for scheduled vs. emergency services
- [ ] Service availability for mobile/on-call teams documented
- [ ] hoursAvailable matches openingHoursSpecification

---

## Pricing Currency & Payment (4 items)

- [ ] priceCurrency set (EUR, USD, GBP, etc.)
- [ ] currenciesAccepted field populated if multiple currencies accepted
- [ ] paymentAccepted lists all payment methods
- [ ] Payment terms documented (if not immediate)

---

## Location Data Enrichment (7 items)

- [ ] Street address latitude/longitude included in geo field
- [ ] Address-level accuracy verified (not city-level)
- [ ] Parking availability documented (additionalProperty)
- [ ] Public transit accessibility noted (additionalProperty)
- [ ] Wheelchair accessibility status documented
- [ ] Nearby landmarks or reference points added (optional)
- [ ] Office visibility/signage noted if relevant

---

## Service Coverage Context (6 items)

- [ ] Service types clearly mapped to geographic area
- [ ] Residential vs. commercial coverage specified (if different)
- [ ] Urban vs. suburban vs. rural coverage clarified
- [ ] Service availability by neighborhood detailed
- [ ] Travel time estimates provided for outlying areas
- [ ] Any service restrictions documented (e.g., "no emergency calls to suburbs")

---

## Ratings & Reviews (5 items)

- [ ] aggregateRating included with ratingValue and ratingCount
- [ ] Review count is from actual verified reviews (not inflated)
- [ ] Review rating is 4.0+ (lower ratings reduce credibility)
- [ ] Reviews are recent (updated within last 30 days)
- [ ] Reviews are location-specific when possible

---

## Website Content Alignment (8 items)

- [ ] Homepage H1 describes the service and location clearly
- [ ] Service area list/map visible on homepage
- [ ] Hours of operation clearly displayed (24/7 if applicable)
- [ ] Pricing visible (at least price range)
- [ ] Contact information above the fold
- [ ] FAQ section addresses common local service questions
- [ ] Reviews/testimonials visible and recent
- [ ] CTA (call, email, contact form) prominent

---

## FAQ Content (7 items)

- [ ] FAQ includes "Do you offer emergency service?" and answer
- [ ] FAQ includes "What areas do you cover?" with specific neighborhoods
- [ ] FAQ includes "How much does X cost?" with price examples
- [ ] FAQ includes "Are you available on weekends?"
- [ ] FAQ includes response time/availability guarantees
- [ ] FAQ includes service scope questions (e.g., "commercial or residential?")
- [ ] FAQ answers match schema data exactly

---

## Freshness & Updates (5 items)

- [ ] Schema last updated within 3 months
- [ ] Opening hours verified current (seasonal changes applied)
- [ ] New services added to hasOfferCatalog as they launch
- [ ] Pricing updated when changed
- [ ] Reviews/rating count refreshed monthly

---

## Testing & Validation (8 items)

- [ ] JSON-LD validated with Schema.org validator
- [ ] No console errors when schema loads
- [ ] GEO Checker used to verify AI interpretation
- [ ] Business appears in manual ChatGPT/Perplexity searches
- [ ] Schema matches website content (no contradictions)
- [ ] Hours accurate across all channels
- [ ] Price ranges consistent
- [ ] Service area radius matches actual operations

---

## Mobile & Accessibility (4 items)

- [ ] Click-to-call phone number works on mobile
- [ ] Address is clickable and opens maps app
- [ ] Contact form is mobile-responsive
- [ ] All fields in schema render without encoding issues

---

## Competitive Positioning (4 items)

- [ ] Unique value proposition clear in description
- [ ] Specializations documented (not generic)
- [ ] Years of experience/track record mentioned
- [ ] Certifications that competitors lack highlighted

---

## Additional Properties Enrichment (12 items)

- [ ] service_area_radius_km documented
- [ ] average_response_time_minutes documented
- [ ] customer_parking_available documented
- [ ] nearest_public_transit documented
- [ ] accessibility_score documented
- [ ] service_types_offered documented
- [ ] business_established_year documented
- [ ] team_size documented
- [ ] service_guarantees documented (warranty, satisfaction)
- [ ] service_exclusions documented (areas not served)
- [ ] certifications_held documented
- [ ] industries_served documented (B2B vs B2C)

---

## Optional Enhancements (8 items)

- [ ] Video embedded on homepage
- [ ] Before/after photos for visual services
- [ ] Service duration documented
- [ ] Booking URL integrated
- [ ] Team member profiles with Person schema
- [ ] Partner/vendor integrations documented
- [ ] Social media links included
- [ ] Press mentions or awards highlighted

---

**Total Items: 50+**

**Scoring:**
- 0-15 items complete: Basic presence, low AI visibility
- 16-30 items complete: Moderate visibility, missing key data
- 31-45 items complete: Strong visibility, needs refinement
- 46+ items complete: Excellent AI visibility, competitive advantage

Review this checklist quarterly and aim for 100% completion.

---

Built by the team at [MapAtlas](https://mapatlas.eu). Privacy-first mapping API with AI search visibility.
