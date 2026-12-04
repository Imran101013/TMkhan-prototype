=== TMKhan Builders & Developers — homepage prototype ===

A static prototype of the TMKhan Builders & Developers homepage, in three
design directions to compare side by side. There is no build step and no
server code: each page is one HTML file styled with the Tailwind CDN.
The site is published with GitHub Pages from the main branch.

== Pages ==

index.html       Main direction. Navy, ivory and brass; Cormorant Garamond
                 and Manrope, self-hosted. Hero film, track record, about,
                 projects, expertise, facts, and a contact section with an
                 enquiry form.
index1.html      "Built on experience." Georgia and Arial; project photos
                 come from Unsplash.
index2.html      "Built on Experience. Driven by Vision. Defined by Trust."
                 Built on a design-token system; fonts and icons from Google
                 Fonts (DM Serif Display, Cabin, DM Mono, Material Symbols);
                 project photos hot-linked from googleusercontent.com.
img-assets.html  Logo gallery: every logo option on one page, click to enlarge.

Each page trials a different logo in its header and footer. A bar at the top
of every page links all four, for switching between them in the browser.

== Run it locally ==

Serve the folder, then open http://localhost:8000:

  python -m http.server 8000

An internet connection is needed: Tailwind loads from its CDN, and
index1.html and index2.html load images (and index2 fonts) from other sites.

== Enquiry forms ==

Not connected. Nothing is sent anywhere.
  index.html   checks a name was entered, then says the preview doesn't send.
  index2.html  shows a confirmation and clears the form.
Connect them to a real endpoint before launch.

== Files ==

assets/fonts/      Cinzel, Cormorant Garamond and Manrope (woff2) and licences
assets/img/        Logo options, transparent cut-outs, favicon
assets/img/film/   Stills used on index.html
assets/video/      The films the pages play, with their poster frames
TMKhan-logo-pack/  Logo source pack: wordmarks, marks, app and site icons
                   (SVG and PNG)
style.css          @font-face rules only; no page links to it

== Videos ==

The pages play web-sized copies, made from full-size masters:

  assets/video/tmkhan-aerial-landscape.mp4  1920×1080, 25 fps, ~3 Mbps
      from "top view 1080p.mp4" (339 MB)
  assets/video/tmkhan-portrait.mp4           720×1280, 25 fps, ~2 Mbps
      from "For SMD.mp4" (130 MB)

The masters are not in git (they are listed in .gitignore). Keep them backed
up somewhere else, such as a shared drive.

Both are muted with no audio track, and have their index at the front of the
file so playback starts before the download finishes. They are stored as
regular git files, not Git LFS: GitHub Pages serves LFS files as pointer
text, so the films would not play. GitHub rejects any file over 100 MB.

To replace a film, re-encode the master to the same settings, for example:

  ffmpeg -i "top view 1080p.mp4" -vf scale=1920:1080 -r 25 -c:v libx264 \
    -b:v 3M -an -movflags +faststart assets/video/tmkhan-aerial-landscape.mp4

then replace the matching -poster.jpg frame.

== Credits ==

Fonts: Cinzel, Cormorant Garamond and Manrope, SIL Open Font License 1.1
(assets/fonts/OFL-*.txt), self-hosted. index2.html loads its own fonts from
Google Fonts.
