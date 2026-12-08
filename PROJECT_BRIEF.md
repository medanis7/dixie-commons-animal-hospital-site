PROJECT_NAME: dixie-commons-animal-hospital
REPO_NAME: dixie-commons-animal-hospital-site
CLIENT_NAME: Dixie Commons Animal Hospital
LEAD_VET: Dr. Janet Brown (family-owned & operated with Keith and daughter Katie)
ESTABLISHED_YEAR: 2011
CLIENT_TYPE: Full-Service Veterinary Hospital, Boarding, Grooming & House Calls
SERVICE_AREAS: Bunnell, Daytona North, Flagler Beach, Ormond Beach, and Palm Coast, FL
CLIENT_CITY: Bunnell, FL
CLIENT_ADDRESS: 32 Caroline St, Bunnell, FL 32110
CLIENT_URL: http://dixiecommonsvet.com/
CLIENT_EMAIL: Dixie.Commons@Gmail.com (public email listed in the footer/contact page of http://dixiecommonsvet.com/, verified during research)
CLIENT_PHONE: (386) 437-6075
CLIENT_FAX: (386) 437-6456
WHATSAPP_NUMBER: 13864376075
LANGUAGE: English

CURRENT_SITE_WEAKNESSES:
- Current site runs on an older template (Copyright 2017 / Vetstreet) over plain HTTP (not HTTPS), which browsers and visitors view as outdated or insecure, hurting trust and conversions.
- Dense layout with repeated navigation links and a long ungrouped list of 20+ services makes it harder for busy pet owners on mobile devices to quickly find what they need or request an appointment.

BUSINESS_DETAILS:
- Family Story & Trust: Established in 2011; family-run by Dr. Janet Brown, Keith, and daughter Katie (NYU graduate), serving Bunnell and surrounding coastal/volusia/flagler communities with compassionate care and in-house diagnostics (IDEXX LaserCyte DX and Catalyst One chemistry analyzer).
- Hours (per current site):
  - Monday, Tuesday, Thursday, Friday: 9:00 AM – 6:00 PM
  - Wednesday, Saturday: 9:00 AM – 1:00 PM
  - Sunday: Closed
- Grouped Services (Organize cleanly so pet owners can scan immediately):
  1. Medical & Preventive Care: Wellness Exams, Vaccinations, Puppy & Kitten Care, Senior Care, Parasite Prevention & Control, Nutritional Counseling, Pain Management, Microchipping, Hospice & Euthanasia Services
  2. Diagnostics, Surgery & Advanced Care: Laboratory (IDEXX LaserCyte DX & Catalyst One), Radiology (X-Rays), Dental Care, Surgery, Anesthesia, Blood Transfusions
  3. Boarding, Grooming & House Calls: Boarding, Grooming, Bathing, House Calls, Fully Stocked Pharmacy / Online Store
- Care Guides & FAQs: Include practical Care Guides / FAQ accordion (e.g., Why vaccinate, preparing for wellness/boarding/grooming, house calls & appointment requests).

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Crawl `http://dixiecommonsvet.com/` during `client-research` to download any real logo, Dr. Janet Brown / staff / clinic photos into `public/images/client/`, marking every single file truthfully as `[REAL]` or `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md`.
- Build a modern, secure-feeling, mobile-first veterinary website in `public/` (`public/index.html` + `public/data/content.json`) featuring Dr. Janet Brown and the family story, grouped service cards, Care Guides / FAQ accordion, hours & location map for `32 Caroline St, Bunnell, FL 32110`, and an interactive Appointment / Service Request form (selecting service category such as Wellness Exam, Boarding, Grooming, House Call, Diagnostics/Surgery, preferred day/time, pet & owner info) routing to WhatsApp (`13864376075`) + direct call `(386) 437-6075`.
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://dixie-commons-animal-hospital.pages.dev` — NEVER `*.workers.dev`).
- Create Gmail outreach draft strictly following `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md`:
  - Highlight their strong family reputation since 2011 with Dr. Janet Brown and their broad services, gently point out that their current site is still on HTTP instead of HTTPS and feels dated/hard to scan on phones, and present `https://dixie-commons-animal-hospital.pages.dev` with clear grouped services, FAQs/care guides, and an easy appointment request flow.
  - Honestly state whether real images/logo from their current site were used or temporary placeholders.
  - NO em-dashes, NO bullet lists, NO pricing or admin panel mentions, and end with the exact Anis / Founder, Anixis signature.
