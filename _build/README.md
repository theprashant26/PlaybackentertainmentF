# Playback Media & Events Hub — website build

The site is plain HTML, CSS and JavaScript. Pages are generated from the Python
files in this folder so that the header, mega menu, footer and design stay
identical on every page.

## Rebuild after editing

```
python _build/build.py
```

This rewrites every page folder (`about-us/index.html`, `corporate-photography/index.html`,
`portfolio/<project>/index.html`, `blog/<post>/index.html` …), plus `sitemap.xml`,
`robots.txt` and `404.html`. Do not edit the generated HTML by hand; edit the
source files below and rebuild. Requires Python 3.9+ with Pillow (`pip install pillow`),
which the build uses to write each image's width and height into the HTML.

### Fonts, icons and libraries (self-hosted)

GSAP, ScrollTrigger, Lenis, Swiper, the Google Fonts and a trimmed Bootstrap Icons
font are served from `assets/vendor/` and `assets/fonts/` (one origin = faster on
mobile). The icon font only contains the icons the site uses, so after using a new
`bi-…` icon run:

```
pip install fonttools brotli
python _build/vendor.py && python _build/build.py
```

## Where things live

| What to change | File |
| --- | --- |
| Phone numbers, email, socials, Google review link, team, clients, testimonials, videos, portfolio projects, gallery tabs & captions | `_build/data.py` |
| Service pages (photography, video, digital, events and their sub-pages) | `_build/services.py` |
| Blog articles | `_build/blog.py` |
| Homepage, About, Team, Portfolio, Showreel, Careers, Contact, Quote, legal pages | `_build/pages.py` |
| Header, mega menu, mobile menu, footer, shared components, forms | `_build/core.py` |
| All styles | `assets/css/style.css` |
| All interactions | `assets/js/main.js` |

## Common tasks

* **Order of the services:** Events first, then Photography, Videography, Digital Marketing
  (client feedback, Dec 2026). The order of `DIVISIONS` in `data.py` drives the menus and the
  Services page; the homepage lists follow the same order.
* **Careers:** there is no job-openings list (the client does not keep one up to date);
  applicants use the "Apply for a Job" form.
* **Google reviews:** put the Google Business Profile review link in `SITE['google_review_url']`
  and rebuild; a "Review Us on Google" button then appears on Clients & Testimonials.
  Review screenshots go in `GOOGLE_REVIEW_SHOTS` (images in `assets/img/reviews/`).
* **Address:** `SITE['address']` and its parts (`address_street`, `address_city`, …) feed the
  footer, the Contact page, the Privacy Policy and the LocalBusiness schema; `maps_url` is the
  "Get Directions" link.
* **Draft sections:** some designs are ready but wait for content from the admin panel
  (`core.draft_note()`):
  - packages / rate cards on every service page (`PACKAGES`)
  - Google review screenshots (`GOOGLE_REVIEW_SHOTS`)
  - event photos for projects that have none yet (e.g. IASRM, Pelvic Floor)
  - the Podcast gallery

  While `PREVIEW = True` they show with a "Draft preview" note so the client can approve the
  design. With `PREVIEW = False`, a section without content is left out.
* **Client logos per service page:** `SERVICE_CLIENTS` maps a service slug to the client slugs to
  show (in order). A service without an entry shows every logo; give the strip at least 6 logos.
* **Service galleries:** each photo is captioned with its project title and filed under a tab
  (`PROJECT_GALLERY_TAG` / `GALLERY_TAGS` in `data.py`; shorter captions in `GALLERY_CAPTION`).
* **Add a service page:** add `(slug, name)` to a division's `subs` in `data.py` (menus and the
  sitemap pick it up) and an `S['<slug>']` entry in `services.py`, e.g. `podcast-production`.
  Add the URL to `_build/SEO.md` §1.
* **Add a portfolio project:** add a `_p(...)` entry to `PROJECTS` in `data.py`.
  Photos go in `assets/img/work/<slug>/01.webp, 02.webp …` with matching
  `01-sm.webp …` thumbnails (about 760 px). A project can belong to several
  categories without being duplicated.
* **Add a video:** add `(youtube_id, title, [categories])` to `VIDEOS` in `data.py`.
* **Add a blog post:** add a dict to `POSTS` in `blog.py`.
* **Team order / hide a profile:** reorder or remove entries in `TEAM`.

## Forms (contact, quote, careers, freelancers, service enquiries)

Forms are validated in the browser, include a spam honeypot, prevent double
submission and capture the source page and UTM parameters.

To store submissions in the CRM, set the endpoint at the top of
`assets/js/main.js`:

```js
const FORM_ENDPOINT = 'https://your-crm.example.com/api/enquiries';
```

The endpoint receives a `multipart/form-data` POST (files included) and should
return a 2xx status. Every form sends `form_type`, `source_page` and `utm`.
Server-side validation, rate limiting, storage and admin notifications belong
on that endpoint.

Until an endpoint is set, a valid submission shows the visitor prefilled
"Send by email" (to mail@playbackmedia.in) and "Send on WhatsApp" buttons.

## Hosting

Upload or push the whole folder. Folders that start with `_` are not published
by GitHub Pages. The site works on the GitHub Pages project URL and on
www.playbackmedia.in without changes; canonical URLs and the sitemap point to
https://www.playbackmedia.in.
