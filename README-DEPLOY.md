# Deploy: shop.rockhoundmaps.com (decision confirmed 2026-12-20)

## Before upload
1. Back up the current shop folder/hosting files in full.
2. Keep a copy of the old catalog for reference; do not keep old
   /products/*.html pages live alongside the rebuilt guides.

## Upload
Upload the CONTENTS of this folder (index.html at the subdomain root),
not the folder itself, to the document root for shop.rockhoundmaps.com.
Includes: 9 guide/trust pages, 404.html, robots.txt, sitemap.xml,
favicon.ico, images/, plus _redirects (Netlify/Cloudflare Pages) and
.htaccess (Apache) — your host will use whichever applies and ignore
the other. Old /guide.html and /products/* redirect to the new guides.

## Immediately after deploy — verify
- https://shop.rockhoundmaps.com/ loads the gear hub over HTTPS
- Each guide page, logo and product illustration loads; no 404 assets
- Amazon buttons open amazon.com with your Associates tag; disclosure
  is visible above recommendations on every guide
- robots.txt and sitemap.xml are reachable and list only new pages

## Then, to get indexed and earning
1. Google Search Console: confirm the rockhoundmaps.com domain property,
   submit https://shop.rockhoundmaps.com/sitemap.xml, request indexing
   for the hub and pillar guides.
2. Amazon Associates Central: register shop.rockhoundmaps.com as a site.
3. Main site internal links (highest impact): add "Gear" navigation and
   contextual "What to bring for this trip" modules on top location/state
   guides linking to the relevant shop guide (hammer/kits/UV/tumbler/
   checklist), not generic banners.
4. Canada: separate Amazon.ca Associates tag/links before promoting to
   ca.rockhoundmaps.com traffic.
5. Monitor Search Console impressions/clicks and Amazon clicks/conversion
   by guide; expand with gap products (filtered 365nm UV light, specimen
   containers/labels, standalone loupe, safety glasses, collecting bag).

## Image note
Product images are the supplied AI illustrations, labelled as
illustrations. Replace core-pick images with Amazon Program Content
images (per Associates licence) or your own field photos when available.
