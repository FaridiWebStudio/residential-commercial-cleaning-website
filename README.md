# Fitzgerald Cleaning Services
Open index.html or run `python -m http.server 8000` in this directory. Upload the entire folder to a static web host. HTML, custom CSS, Bootstrap 5.3.3, GSAP and ScrollTrigger via CDN. Google Fonts also uses CDN; fallback fonts and local CSS work without network. All illustrations and the supplied logo are local.

## Before production
- Edit assets/js/config.js with verified email, phone, Facebook and Instagram URLs and direct Google Business review link. Until then the Google and Facebook links are searches and Instagram goes to its home page. No invented contact information or testimonials are included.
- Confirm deep cleaning and all suggested service inclusions with client; other three service categories are client supplied.
- Quote form prepares a local message and can open a mail client after email configuration. It does not send directly. Connect a form backend if required, and update privacy page accordingly.
- Add real domain to canonical tags, sitemap.xml and robots.txt after domain is known. Submit sitemap in Search Console; claim/verify Google Business Profile and add site URL. SEO metadata and LocalBusiness JSON-LD are included but indexing/ranking is not guaranteed.
- Replace the original SVG illustration with approved business photography if preferred. Review service copy and privacy text before publication.

Modern redesign: stock photos load from Unsplash online; local SVG fallback if unavailable. Original logo only in header/footer.

## Inner-page photography update
All eight photo-bearing inner pages now have distinct banner photographs, and the four service detail photos are different from their banners. Related-service cards retain shared category photos. Privacy page remains text-only. New photography is illustrative stock from Pexels, not actual company staff. URLs require internet; existing local SVG fallback remains. CDN delivery not verified in this environment.
- about: https://www.pexels.com/photo/6223032/ (Illustrative stock photo of a cleaner caring for a home)
- services: https://www.pexels.com/photo/28576636/ (Cleaning supplies, sponge and protective gloves)
- reviews: https://www.pexels.com/photo/5591461/ (A smiling cleaner polishing a bathroom mirror)
- contact: https://www.pexels.com/photo/7641010/ (Cleaner carefully washing a window)
- residential-cleaning: https://www.pexels.com/photo/5591854/ (Cleaning a residential kitchen countertop)
- residential-cleaning: https://www.pexels.com/photo/9462142/ (Vacuuming a wooden floor at home)
- commercial-cleaning: https://www.pexels.com/photo/8273517/ (Commercial cleaner operating a vacuum in an auditorium)
- commercial-cleaning: https://www.pexels.com/photo/10567498/ (Clean and orderly office desk area)
- move-in-out-cleaning: https://www.pexels.com/photo/4246119/ (Bright apartment with packed moving boxes)
- move-in-out-cleaning: https://www.pexels.com/photo/9462148/ (Vacuuming a wooden floor before a move)
- deep-cleaning: https://www.pexels.com/photo/9462635/ (Deep cleaning bathroom tiles with a spray bottle)
- deep-cleaning: https://www.pexels.com/photo/4440540/ (Detailed cleaning of glass with protective gloves)

R11: Hero uses responsive Pexels image URLs with local fallback. Internet required for new photos. Cover mode fills the hero with some cropping depending on viewport.
