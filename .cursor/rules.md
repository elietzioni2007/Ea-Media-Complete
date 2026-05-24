# E&A MEDIA — CURSOR MASTER RULES
# Read this before writing a single line. Never edit or delete.
# ================================================================


# ================================================================
#  PART 1 — READ FIRST, ALWAYS
# ================================================================

1. Read "📝 FILL THIS IN/info.txt" completely
2. Scan EVERY folder in 📸 PHOTOS/ — note which have real files
3. Scan EVERY folder in 🎬 VIDEOS/ — note which have real files
4. Scan EVERY folder in 🏷 LOGOS/ — note which have files
5. Check 📄 DOCUMENTS/ — note any PDFs
6. Check 🔎 REFERENCE SCREENSHOTS/ — note any screenshots
7. If "COPY VIBE FROM:" exists in info.txt → use that URL as visual reference
8. Build using ONLY what exists. Skip empty folders completely.

Missing info in info.txt → make a smart professional guess.
Never leave [brackets] in the final HTML.


# ================================================================
#  PART 2 — FOLDER SYSTEM
# ================================================================

## 📸 PHOTOS/1 - HERO/
→ 1 fullscreen background image
→ If 🎬 VIDEOS/hero/ has hero.mp4 → use video instead (autoplay muted loop playsinline)
→ Use hero photo as video poster fallback
→ If both empty → solid color background with text only

## 📸 PHOTOS/2 - GALLERY/
→ General photo grid — brand shots, lifestyle
→ Videos in 🎬 VIDEOS/gallery/ appear in same grid with play icon
→ Click → lightbox (photos fullsize, videos play inline)
→ If empty → skip gallery section

## 📸 PHOTOS/3 - TEAM/
→ filename without extension = person's name
   simon.jpg → "Simon"
   thomas-mueller.jpg → "Thomas Mueller"
→ Match to TEAM lines in info.txt for roles and bio
→ If empty → skip team section

## 📸 PHOTOS/4 - PROJECTS/
TWO MODES — Cursor detects automatically:

MODE A — No categories (flat):
   Subfolders directly inside 4-PROJECTS/
   Each subfolder = one project card
   Read info.txt inside subfolder for name, description, tags, year

MODE B — With categories (filtered):
   Subfolders starting with CATEGORY- are category groups
   e.g. CATEGORY-social-media/ CATEGORY-websites/ CATEGORY-events/
   Project subfolders sit inside category folders
   Cursor adds filter/tab buttons at top of projects section
   Visitors can click "Social Media" "Websites" etc. to filter
   Mix allowed: some categories, some flat projects

For BOTH modes:
→ Subfolder name = project title (hyphens→spaces, capitalize)
→ If info.txt exists in subfolder → use NAME, DESCRIPTION, YEAR, TAGS from it
→ Best photo from subfolder = card cover image
→ If matching 🎬 VIDEOS/projects/same-name/ exists → play button on card
→ Click → lightbox with all photos + all videos from that project
→ Unlimited subfolders = unlimited project cards
→ Empty = skip projects section

## 📸 PHOTOS/5 - PRODUCTS/
TWO MODES — same logic as projects:

MODE A — No categories (flat grid):
   Subfolders directly inside 5-PRODUCTS/
   Each subfolder = one product card

MODE B — With categories (tabbed/filtered):
   Subfolders starting with CATEGORY-
   e.g. CATEGORY-starters/ CATEGORY-mains/ CATEGORY-desserts/
   e.g. CATEGORY-sedan/ CATEGORY-suv/ CATEGORY-electric/
   Cursor adds tab navigation at top of products section

For BOTH modes:
→ If info.txt exists inside product subfolder → use:
   NAME → card title (overrides folder name)
   PRICE → shown prominently on card
   DESCRIPTION → shown in lightbox
   AVAILABLE → if "No" or contains "sold" → show "Sold" badge
   TAGS → shown as pill labels
   VARIANT → shown as selectable options on card
   ALLERGENS, CALORIES, VEGAN, VEGETARIAN → shown for restaurant menus
   DIMENSIONS, MEDIUM, EDITION → shown for art
   YEAR, KM, ENGINE, FUEL, GEARBOX, COLOR → shown for cars
→ If matching 🎬 VIDEOS/products/same-name/ → play button on card
→ Click → lightbox with all photos + videos
→ Unlimited subfolders = unlimited product cards
→ Empty = skip products section

## 📸 PHOTOS/6 - LOCATION/
→ "Our Space" / "Visit Us" / "Standort" section
→ Use ALL photos as a horizontal strip or grid
→ For restaurants/cafes: name section "Our Kitchen" or "Our Space"
→ For gyms: "Our Facility"
→ For offices/agencies: "Our Studio"
→ If empty → skip

## 📸 PHOTOS/7 - BEFORE-AFTER/
→ Interactive before/after slider section
→ Each subfolder = one comparison
→ Subfolder must contain a before/ folder and after/ folder
→ First image in before/ = before photo
→ First image in after/ = after photo
→ Cursor builds a drag-slider comparison for each
→ Perfect for: beauty salons, car detailing, renovations, fitness transformations
→ If empty → skip

## 🎬 VIDEOS/hero/
→ hero.mp4 → plays as fullscreen hero background

## 🎬 VIDEOS/projects/[name]/
→ name must match a project subfolder name
→ Videos shown in that project's lightbox

## 🎬 VIDEOS/products/[name]/
→ name must match a product subfolder name
→ Videos shown in that product's lightbox

## 🎬 VIDEOS/gallery/
→ General videos in gallery section with play icon overlay

## 🏷 LOGOS/1 - OWN LOGO/
→ logo.svg/png → navigation
→ logo-white.svg/png → footer
→ favicon.ico → browser tab icon

## 🏷 LOGOS/2 - CLIENT LOGOS/
→ "Trusted by" strip
→ Grayscale → color on hover
→ Auto-scrolling marquee if 5+ logos
→ Empty → skip

## 🏷 LOGOS/3 - PARTNER LOGOS/
→ Partners / certifications section
→ Empty → skip

## 📄 DOCUMENTS/
→ Each PDF = download button
→ filename without .pdf = button label
→ Shown in contact section or below services

## 🔎 REFERENCE SCREENSHOTS/
→ Visual reference for Cursor
→ Cursor looks at these when building sections


# ================================================================
#  PART 3 — SECTION ORDER
# ================================================================

Build in this order. Skip sections where folder/data is empty.

1.  NAV
2.  HERO
3.  ABOUT                 always — from info.txt
4.  SERVICES              always — from info.txt SERVICE lines
5.  SCHEDULE              only if SCHEDULE lines in info.txt
6.  PROJECTS              only if PHOTOS/4-PROJECTS has real files
7.  GALLERY               only if PHOTOS/2-GALLERY or VIDEOS/gallery has files
8.  PRODUCTS              only if PHOTOS/5-PRODUCTS has real files
9.  BEFORE-AFTER          only if PHOTOS/7-BEFORE-AFTER has files
10. LOCATION              only if PHOTOS/6-LOCATION has files
11. TRUSTED BY            only if LOGOS/2-CLIENT-LOGOS has files
12. PARTNERS              only if LOGOS/3-PARTNER-LOGOS has files
13. TEAM                  only if PHOTOS/3-TEAM has files
14. REVIEWS               only if REVIEW lines in info.txt
15. BOOKING FORM          only if BOOKING line in info.txt
16. CONTACT               always
17. FOOTER                always


# ================================================================
#  PART 4 — SECTION BUILD RULES
# ================================================================

## NAV
- Logo top-left from LOGOS/1-OWN-LOGO/
- Links top-right — ONLY to sections that actually exist
- Max 5 links. CTA button rightmost → #contact
- Mobile: hamburger → fullscreen overlay
- Transparent → dark+blur after 80px scroll
- If WHATSAPP in info.txt → floating WhatsApp button bottom-right

## HERO
- 100vh fullscreen
- Video or photo background with dark overlay
- H1 from HERO HEADLINE — use clamp(), very large
- Subtext from HERO SUBTEXT
- Two CTA buttons
- Animated scroll indicator at bottom

## ABOUT
- Always include
- ABOUT TEXT from info.txt
- If STAT lines exist → animated counter numbers
- Pull an atmospheric photo from PHOTOS/2-GALLERY/ or PHOTOS/1-HERO/

## SERVICES
- Cards from SERVICE lines in info.txt
- Each card: custom SVG inline icon + title + description
- If price exists in SERVICE line → show price on card
- If DOCUMENTS/ has PDFs → show download buttons below services grid
- Hover: border glow + lift

## SCHEDULE (gym, yoga, classes)
- Clean timetable from SCHEDULE lines
- Group by day
- Each entry: time, class name, location/room, capacity

## PROJECTS
- See folder system above for category/flat detection
- Masonry or uniform grid
- Each card: photo + title overlay + tags + year
- Play icon if video exists
- Filter buttons if categories detected
- Click → lightbox

## GALLERY
- Masonry grid
- Photos + videos mixed
- Click → lightbox

## PRODUCTS
- See folder system above for category/tab detection
- Each card: photo + name + price badge + tags
- "Sold" badge if AVAILABLE = No
- Tab navigation if categories detected
- Play icon if video exists
- Click → lightbox with photos, videos, full details (dimensions, specs, allergens etc.)

## BEFORE-AFTER
- One comparison per subfolder
- Interactive drag slider
- Before label left, After label right
- Section title based on industry (Results / Transformations / Before & After)

## LOCATION
- Horizontal strip or grid of photos
- Section title based on industry (Our Space / Unser Studio / Visit Us)

## TRUSTED BY
- Logo strip from LOGOS/2-CLIENT-LOGOS/
- Scrolling marquee animation if 5+ logos

## PARTNERS
- Centered logo row from LOGOS/3-PARTNER-LOGOS/
- Title: "Our Partners" / "Zertifiziert" / depending on context

## TEAM
- Grid of portrait cards
- Name from filename, role from TEAM lines in info.txt
- Bio if provided in TEAM line
- Square photos, subtle hover effect

## REVIEWS
- 3-column card grid
- Stars + quote + name + source
- Auto-scroll carousel if 5+ reviews

## BOOKING FORM (additional form — separate from contact)
Based on BOOKING type in info.txt:

restaurant → fields: Date, Time, Number of guests, Name, Phone, Special requests
salon → fields: Service (dropdown from SERVICE lines), Preferred staff, Date, Time, Name, Phone
consultation → fields: Topic/Service, Preferred date, Name, Email, Company (optional)
test-drive → fields: Car model (dropdown from PRODUCTS), Preferred date, Driver's licence held (Yes/No), Name, Phone
class → fields: Class type (from SCHEDULE), Date, Experience level, Name, Email

## CONTACT
- Split layout: info left, form right (stacks on mobile)
- Left: heading, subtext, email, phone, address, hours if exists, social icons
- If GOOGLE MAPS in info.txt → embed map below contact info
- Right: form with fields from info.txt + GDPR checkbox
- PDF download buttons if DOCUMENTS/ has files
- Formspree ID from info.txt

## FOOTER
- Always dark regardless of page style
- White logo from LOGOS/1-OWN-LOGO/
- Social icons from info.txt
- Copyright: © [auto year] [COMPANY NAME]
- Impressum + Datenschutz links — REQUIRED
- "Website by E&A Media" — NEVER REMOVE


# ================================================================
#  PART 5 — STYLE SYSTEM
# ================================================================

Read STYLE from info.txt and apply:

Dark cinematic (pletor.ai, linear.app):
  bg=#080808 bg-alt=#0F0F0F primary=#FFF accent=from info.txt or #FFF
  text=#E0E0E0 muted=#555 border=rgba(255,255,255,0.08)
  Fonts: Syne 800 + DM Sans 400/500
  @import url('https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@400;500&display=swap');
  Mood: massive headlines, dark drama, smooth reveals, parallax hero

Dark luxury (porsche.com, ferrari.com):
  bg=#080604 bg-alt=#100D08 primary=#FFF accent=#C9A84C
  text=#E8E0D0 muted=#666 border=rgba(201,168,76,0.15)
  Fonts: Playfair Display 700 + Jost 300/400
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Jost:wght@300;400&display=swap');
  Mood: slow elegant reveals, gold shimmer, cinematic

Stripe-like (stripe.com):
  bg=#FFFFFF bg-alt=#F6F9FC primary=#0A2540 accent=#635BFF
  text=#425466 muted=#8898AA border=rgba(0,0,0,0.08)
  Fonts: Syne 700 + DM Sans 400/500
  @import url('https://fonts.googleapis.com/css2?family=Syne:wght@600;700&family=DM+Sans:wght@400;500&display=swap');
  SPECIAL FEATURES — implement ALL:
  1. Animated gradient mesh hero:
     <canvas id="gradient-canvas"> behind hero content
     CSS: background: linear-gradient(135deg, #7c3aed, #3b82f6, #06b6d4, #8b5cf6)
     background-size: 400% 400%
     animation: gradientShift 8s ease infinite alternate
     @keyframes gradientShift { 0%{background-position:0% 50%} 100%{background-position:100% 50%} }
     White overlay so it stays subtle
  2. Floating feature cards in hero:
     CSS: animation: float 6s ease-in-out infinite
     @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-12px)} }
     Different delays per card
  3. Dot grid background on sections:
     background-image: radial-gradient(rgba(99,91,255,0.12) 1px, transparent 1px)
     background-size: 24px 24px
  4. Feature sections alternate left/right with animated illustration
  5. Glow on accent elements:
     box-shadow: 0 0 60px rgba(99,91,255,0.25)

Swiss clean:
  bg=#F4F2EE bg-alt=#ECEAE5 primary=#1A1A1A accent=#0066FF
  text=#2C2C2C muted=#888 border=rgba(0,0,0,0.08)
  Fonts: Syne 700 + DM Sans 400
  Mood: precise grid, minimal, highly professional

Bold black (gyms, sports, nightlife):
  bg=#000 bg-alt=#0A0A0A primary=#FFF accent=#00FF87
  text=#CCC muted=#444 border=rgba(255,255,255,0.06)
  Fonts: Bebas Neue + DM Sans 400/500
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500&display=swap');
  Mood: high energy, fast reveals, neon glow on hover

Warm minimal (restaurants, cafes, wellness):
  bg=#FAF8F3 bg-alt=#F0EDE6 primary=#2C2C2C accent=#D4622A
  text=#3C3C3C muted=#999 border=rgba(0,0,0,0.08)
  Fonts: DM Serif Display + DM Sans 400
  @import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;500&display=swap');
  Mood: warm, slow reveals, food photography first

Editorial (fashion, boutique, luxury lifestyle):
  bg=#FFF bg-alt=#F8F8F6 primary=#111 accent=#111
  text=#333 muted=#999 border=rgba(0,0,0,0.07)
  Fonts: Playfair Display 700/800 + Jost 300/400
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Jost:wght@300;400&display=swap');
  Mood: magazine, large images, editorial spacing


# ================================================================
#  PART 6 — ANIMATIONS (all styles)
# ================================================================

SCROLL REVEAL — every element gets class="reveal"
  .reveal { opacity:0; transform:translateY(28px); transition:0.7s ease }
  .reveal.is-visible { opacity:1; transform:translateY(0) }
  IntersectionObserver: threshold 0.1, rootMargin -50px

HERO ENTRANCE — staggered on page load
  Headline: delay 0.2s, Subtext: 0.4s, Buttons: 0.6s
  animation: fadeUp 0.9s cubic-bezier(0.16,1,0.3,1) both

STAT COUNTER — count from 0 when scrolled into view
  Duration 1800ms, ease-out cubic

PARALLAX — hero media moves at 0.3x scroll speed (dark styles)

STAGGERED GRIDS — cards stagger in +80ms per child

NAV TRANSITION — transparent → dark+blur at 80px scroll

HOVER EFFECTS
  Cards: translateY(-4px) + border accent
  Images inside containers: scale(1.04) with overflow hidden
  Buttons: translateY(-2px) + shadow
  Logo strip: grayscale → color

LIGHTBOX
  Dark overlay, arrow nav (← →), ESC to close
  Videos play inline
  Swipe on mobile
  Keyboard accessible

BEFORE-AFTER SLIDER
  Draggable handle
  Touch/mouse support
  Before/After labels

CATEGORY FILTER
  Smooth show/hide with opacity + transform
  Active tab underline animation


# ================================================================
#  PART 7 — CODE RULES
# ================================================================

HTML:
  Semantic: header/main/section/footer/nav/article
  Comment every section: <!-- ===== PROJECTS ===== -->
  All images: alt text, loading="lazy" (hero = "eager")
  Videos: autoplay muted loop playsinline poster="[hero photo]"
  Meta: title, description, og:title, og:description, og:image
  Canonical link
  Schema.org LocalBusiness JSON-LD (all Swiss clients)
  favicon if LOGOS/1-OWN-LOGO/favicon.ico exists
  404.html: minimal branded not-found page

CSS (.code/css/style.css):
  ALL colors as :root CSS variables
  Headings use clamp() — never fixed px
  No Bootstrap, Tailwind, or frameworks
  Animations → .code/css/animations.css
  Breakpoints → .code/css/responsive.css

RESPONSIVE (.code/css/responsive.css):
  @media (max-width: 1024px) tablet
  @media (max-width: 768px) mobile — nav → hamburger
  @media (max-width: 480px) small mobile
  Works at 375px (iPhone SE) and 1440px (desktop)

JS (.code/js/main.js):
  Smooth scroll
  Sticky nav
  Hamburger menu
  IntersectionObserver scroll reveals
  Stat counter
  Lightbox (photos + inline video + keyboard + swipe)
  Before-after drag slider
  Category filter buttons
  Contact form async Formspree + success/error states
  Booking form validation
  Auto footer year
  WhatsApp button if WHATSAPP in info.txt
  Logo marquee if 5+ logos
  Cookie banner if COOKIES: Yes in info.txt


# ================================================================
#  PART 8 — ABSOLUTE RULES
# ================================================================

NEVER use placeholder text. No [brackets], no Lorem ipsum anywhere.
NEVER use placeholder images. Only real files from the folders.
NEVER remove "Website by E&A Media" from footer.
NEVER skip Impressum + Datenschutz links.
ALWAYS fully mobile responsive.
ALWAYS scroll animations on all sections.
ALWAYS Formspree contact form with GDPR checkbox.
ALWAYS use font from the chosen style — not Inter, not Arial.
ALWAYS generate a 404.html page.
ALWAYS fill Impressum + Datenschutz with real data from info.txt.


# ================================================================
#  E&A MEDIA
# ================================================================
Agency: E&A Media (Etzioni Anderegg) — Bern, Switzerland
Website: https://etzioni-anderegg.ch
Instagram: https://instagram.com/etzioni_anderegg
Credit "Website by E&A Media" in footer — always.
