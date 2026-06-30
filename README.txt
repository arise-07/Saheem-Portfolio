SAHEEM PORTFOLIO — NOTES FOR SHANE
====================================

WHAT'S IN HERE
  index.html      — full single-page site
  style.css       — all styling (black/acid-green, matches Primus brand)
  script.js       — typing effect, scroll reveal, WhatsApp form, nav
  assets/Mohamed_Saheem_Resume.pdf        — his actual resume, wired to the "Download Resume" button
  assets/InAmigos_Internship_Certificate.pdf — wired to "View Certificate"
  robots.txt / sitemap.xml — basic SEO files

BEFORE YOU DEPLOY — 3 THINGS TO CHECK
  1. WhatsApp number: I used +91 8122548244 (straight from his resume).
     Confirm that's the number he wants people messaging — if not, change
     WHATSAPP_NUMBER in script.js (one line near the bottom).

  2. His photo: drop a real image at assets/profile.jpg and swap the
     ".photo-placeholder" div in the hero section (index.html) for an
     <img> tag pointing to it. Same pattern for project screenshots —
     ".card-img-placeholder" divs under Projects.

  3. Domain: robots.txt, sitemap.xml, and the canonical/OG tags in
     index.html currently point to a placeholder URL
     (mohamedsaheem-portfolio.vercel.app). Swap in the real domain once
     it's deployed.

CONTENT SOURCE
  Everything (education, skills, projects, certification) was pulled
  directly from his resume and internship certificate — nothing invented.
  No GitHub/LinkedIn links were on the resume, so those buttons are
  disabled gracefully ("Link coming soon") rather than dead links —
  swap them in once he has them.

DESIGN NOTE
  Skipped a separate "Education" timeline section since there's only one
  degree entry — would've looked padded. Folded those facts into the
  "datasheet" about section instead, which doubles as the signature
  visual element (profile framed like a component spec sheet, on-brand
  for an EEE student).
