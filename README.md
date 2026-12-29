# Gazelous
This is my first Github reporsitory
You are a senior full-stack web developer and UI/UX engineer. I have uploaded two clean source packages:
1. **archiva-clean.zip** — The design template (from interior.framer.photos). Use this strictly for layout architecture, visual hierarchy, color palette, typography, spacing, section rhythm, and micro-interactions.
2. **illuminating-asia-clean.zip** — The real client content and media (from illuminatingasia.com). Use this strictly for all text, branding, project data, award credentials, navigation structure, contact details, logo (`IA-LOGO-1.png`), and real images.

### GOAL
Rebuild the **Illuminating Asia** website using the exact design language, minimalism, and structure of the **Archiva Framer template**. The final output must be production-ready, fully responsive, and ready to share as a single live URL with a client for preview.

### STEP 1: ANALYZE BOTH PACKAGES
- Extract from `archiva-clean` (`.mjs` component files + screenshots): exact color tokens (backgrounds, text, muted accents, borders), font pairings, grid layouts, hero style, card treatments, hover states, section transitions, and footer structure.
- Extract from `illuminating-asia-clean` (`index.html` + `images/` folder): all authentic copy, project titles, award badges, regional presence, office hours, phone numbers, email, and YouTube video IDs.
- **Strict rule:** Zero placeholder text (no Lorem Ipsum, no Archiva sample copy). Every single word, image, and link must belong to Illuminating Asia.

### STEP 2: PAGE & SECTION ARCHITECTURE
Map Illuminating Asia's real content cleanly into the Archiva template's layout rhythm:

1. **Navigation Bar (Sticky / Minimal):**
   - Logo: `IA-LOGO-1.png`
   - Links: Home, About Us, Projects, Learning Center, Recognition, Product, Career, Contact
2. **Hero Section:**
   - Bold headline: *"ILLUMINATING"* with rotating/interactive or structured sector tags: *Hospitality, Office, Premium Retail, Luxury Residential, Industrial, Public Space, Landscape, Heritage Spaces, Museums*.
   - Subheadline: *"Lighting Up the Past, Present, Future"*
   - Primary CTA button to Projects + sleek background visual using one of the high-res project images.
3. **Who We Are / About Section:**
   - *"An award-winning lighting design consultancy that pushes boundaries, creating evocative, memorable experiences of any space."*
   - Secondary ethos statements integrated cleanly: *"Connecting Spaces Emotionally"*, *"Where Innovation Meets Illumination"*, *"Lighting the Path to a Brighter Tomorrow"*.
4. **Featured Projects Showcase (Grid / Editorial Cards matching Archiva):**
   Use the real uploaded images from `illuminating-asia-clean/images/` for each project:
   - **Dalvey Haus** — *A'Design, Muse Design, LIT Awards*
   - **Ritz Carlton Residences** — *IDA Award Win 2023*
   - **Gardens by the Bay** — *International Garden Festival – Silver Award*
   - **Marina One** — *Singapore*
   - **CHIJMES, The True Vines** — *ADC Awards, Muse Design, D'Arc Awards*
   - **Haw Par Villa Heritage Park** — *A'Design, Muse Design Awards*
5. **What We Do / Services & Learning Center:**
   - *"Be enlightened in our sessions on the latest LED lighting technology development, lighting planning, and its value-added impact to pre & post-design implications."*
   - Include a clean **Video Showcase** section embedding Illuminating Asia's YouTube videos via lightweight click-to-load `youtube-nocookie.com` embeds (e.g., *Haw Par Villa Lighting Showcase*, *Ritz Carlton Residences IDA Award*, *Marina One Case Study*, *Heat Sensing Lighting Technology*).
6. **Regional Presence & Affiliations:**
   - Countries: Singapore, Indonesia, Malaysia, Vietnam, Philippines
   - Include any affiliation logos present in the uploaded assets.
7. **Footer & Newsletter:**
   - Address: `1014 Geylang East Ave 3 #07-238, Singapore, 389729`
   - Hours: `Monday – Friday (09:00 – 18:00) | Saturday – Sunday (Appointment Only)`
   - Phone: `(65) 9336-0324` / `(65) 9380-5672`
   - Email: `sales@illuminatingasia.com`
   - Quick Links + Newsletter signup form (Full Name, Company, Email Address, Submit — functional client-side state with confirmation message) + `© 2026 Illuminating Asia`.

### STEP 3: TECHNICAL REQUIREMENTS & DELIVERABLE
- **Build Target:** [CHOOSE ONE BEFORE SENDING — e.g., "Build this as a clean **Next.js (App Router) + Tailwind CSS** project ready for instant free deployment on **Vercel**" OR "Build this as a self-contained **custom WordPress theme** folder ready to drop into `wp-content/themes/` inside **Local (by WP Engine)**"].
- **Media Handling:** Reference all images cleanly from the local `/public/images/` (or theme `/assets/images/`) folder using the exact filenames from `illuminating-asia-clean/images/`. Do not leave broken remote URLs.
- **Polish & Performance:**
  - Smooth scroll, subtle Framer Motion / CSS fade-in transitions matching Archiva's feel.
  - Full mobile, tablet, and desktop responsiveness.
  - Zero console errors, proper alt text, semantic HTML, and crisp contrast.

### STEP 4: EXECUTION ORDER
1. First, output the **complete file tree** and confirm which images from `illuminating-asia-clean` you are mapping to each section.
2. Build the **complete Homepage** first with all styles, layout, and interactivity working end-to-end.
3. Provide **exact step-by-step commands** to run it locally and deploy/share it as a live preview URL.
