Drop your image files in this folder using these exact names and they'll appear
automatically on the site (no code editing needed):

  portrait.jpg                          - About page photo
  ndot-01.jpg .. ndot-03.jpg             - NDOT project cards (ndot-03 = Protective Tortoise Fencing & Drainage Systems)
  research-01.jpg, research-02.jpg       - Formal Research cards
  bu-01.jpg .. bu-06.jpg                 - Boston University cards (B-03 Rocket Nozzle, B-04 Acrylic Truss, B-05 water project, B-06 Mechanical Fidget Device)
  ata-01.jpg .. ata-04.jpg               - ATA cards
  hobby-01.jpg .. hobby-03.jpg           - "Outside Hobbies" cards (About page)
  volunteer-01.jpg                       - Volunteering: Nevada Boys State
  volunteer-02.jpg                       - Volunteering: Critical Care Comics
  contact.jpg                            - Contact page photo (optional)

Any slot with no matching image just shows a small dashed placeholder box
instead of a broken image icon -- so it's safe to leave images out until
you have them. These same images automatically show up on each project's
detail page too (project.html), since it pulls from the same file.

The front page (index.html) is the animated cover screen, fully drawn in
code (SVG + CSS). "Enter Portfolio" opens the Projects page; About Me and
Outside Hobbies live on about.html.

Recommended: keep images under ~500KB each (resize/compress before adding)
so the site stays fast to load.

-------------------------------------------------------------------
PROJECT PHOTOS, GALLERIES AND VIDEOS
-------------------------------------------------------------------
Each project has a thumbnail plus an optional gallery of extra photos
and videos shown on its project page.

  bu-04                         thumbnail (card + main photo)
  bu-04_Caption Text            thumbnail with a caption under it
  bu-04-2_CAD Model of Nozzle   gallery item #2 (photo or video)
  bu-04-3_Static Fire Test      gallery item #3 ...

- The number after the project code sets the gallery order.
- Card codes also work: B-03_NewPhoto1_Caption.png is added to the end
  of B-03's gallery (NewPhoto1, NewPhoto2, ... keep their order).
- Text after the underscore becomes the caption.
- Photos: JPG, PNG or HEIC. Videos: MP4 or MOV (short clips; the
  GitHub website caps uploads at 25 MB each).
- Upload to the claude/busy-babbage-8xe2nq branch. Uploads are
  resized/compressed, location data is stripped, and videos are
  converted to web MP4 with a preview frame before going live.
- Processed files live in images/ (thumbnails) and images/gallery/.

-------------------------------------------------------------------
RESUME
-------------------------------------------------------------------
The Contact page links to PedroTZ_Resume.pdf. To update it, upload a
new PDF and the link is pointed at it.

-------------------------------------------------------------------
PROJECT PAGE ADDRESSES
-------------------------------------------------------------------
Each project has a clean address named after its card label:
pedrotapiazamora.com/b-03, /n-01, /r-02, ... These pages (b-01.html
etc.) are generated from the project.html template by
    node tools/build-project-pages.js
Re-run it after changing project.html, adding a project, or editing a
project's title, summary or thumbnail. Old project?id=... links
redirect to the clean address.

