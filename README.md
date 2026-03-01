# Healthcare Author + Clinic – Two-Site Project

Two separate websites with consistent branding and cross-linking, built to the client brief (authority/book site + clinic with Florida, North Carolina, pop-up model).

---

## What's included

### Site 1 – Authority / Book website (`authority-site/`)

- **Home** – Hero, educational focus, email capture, link to book and contact  
- **About** – Author bio section (placeholder content)  
- **Book** – Book title, description, Amazon link + optional direct-sales CTA  
- **Blog** – Article list (placeholder posts; ready for CMS)  
- **Resources** – Resource library (placeholder items)  
- **Contact** – HIPAA-conscious contact form (no PHI in URL; note about secure handling)  
- **Email capture** – Inline signup on home (integrate Mailchimp or similar)  
- **Design** – Clean, professional, medically credible; mobile-optimized  
- **SEO** – Semantic HTML, meta descriptions, structured for growth  
- **Cross-link** – Footer link to clinic site  

### Site 2 – Clinic website (`clinic-site/`)

- **Home** – Hero, two locations, pop-up CTA, schedule button  
- **Services** – Clear service explanation (placeholder content)  
- **Florida** – Dedicated page (address, hours, phone placeholders)  
- **North Carolina** – Dedicated page (same structure)  
- **Pop-up clinics** – Explanation page for pop-up model  
- **FAQ** – FAQ section (placeholder Q&As)  
- **Schedule & contact** – Calendly placeholder + HIPAA-conscious intake/contact form  
- **Design** – Same branding as authority site; clear, confident, not gimmicky  
- **Local SEO** – Location pages and basic on-page structure  
- **Cross-link** – Footer link to authority/book site  

### Shared branding

- **Colors** – Primary teal/navy (`#0f4c5c`), light teal, warm accent; white and neutrals  
- **Typography** – DM Sans (body), Lora (headings)  
- **Tone** – Professional, educational (authority); clear, trustworthy (clinic)  

### Technical

- **Static HTML/CSS** – No framework; easy to move into WordPress, Webflow, or another CMS  
- **HIPAA-conscious forms** – No PHI in URLs; forms ready for HTTPS POST; notices that detailed health info should not be submitted in general forms; intake sent securely after scheduling  
- **Mobile-first** – Responsive layout and touch-friendly controls  
- **Placeholders** – Replace `[Author Name]`, `[Clinic Name]`, `[Book Title]`, addresses, Calendly link, Amazon link, and any placeholder text with real content  

---

## Folder structure

```
/
  index.html          <- Landing (choose clinic or author site)
  README.md
  authority-site/
  clinic-site/
```

---

## What the client still needs to do

1. **Content** – Replace all `[Author Name]`, `[Clinic Name]`, `[Book Title]`, addresses, hours, phone numbers, and placeholder copy.  
2. **Email** – Connect home-page email capture to Mailchimp (or chosen provider).  
3. **Contact forms** – Point form `action` to a backend or form service that uses **HTTPS only** and, if handling PHI, a BAA-compliant vendor.  
4. **Scheduling** – Replace Calendly placeholder link with real Calendly (or similar) embed/link.  
5. **Book** – Add real Amazon link and, if desired, direct-sales flow.  
6. **Hosting** – Deploy both sites with HTTPS. (This repo is set up for GitHub Pages.)  
7. **CMS (optional)** – If the client chooses WordPress/Webflow, use these pages as the design and content structure reference.  
8. **Logo** – Add logo image and refine site name in header if the client provides a logo.  

---

## GitHub Pages

- **Live URL** (after you enable Pages): `https://YOUR_USERNAME.github.io/Clinic/`  
- Root shows a landing page with links to **Clinic website** and **Author & book website**.  
- Enable: repo **Settings → Pages → Source**: Deploy from branch → branch **main** (or **master**) → folder **/ (root)** → Save.
