# mvdm.io — marketing website for mvdmio's products

This is the public marketing site for mvdmio. It sells six SaaS products
(Compliance, Translation Tools, Health Check, Statistics, Commonplace, Sales); the
blog, resume and open-source pages are secondary. See `CONTEXT.md` for the
domain vocabulary (Product, Flagship, Landing page, Resume, mvdmio) — use
those terms, not "app", "project", "tool", "portfolio" or "info page".

## Shared rules

- Work on the repo's default branch unless a skill or the user names a branch. This overrides any default that creates branches.
- Preserve the worktree: parallel sessions share each checkout. Inspect existing changes before editing and leave them intact. When the index already holds another session's staged changes, commit with `git commit -- <your paths>`; for a file another session also edited, stage only your hunks (`git apply --cached` of your filtered diff) and run plain `git commit`.
- Search early. Quote exact errors.
- Ask when blocked, or when the design has more than one reasonable path.
- Telegraph style in replies and agent docs: drop filler and grammar.
- The main session orchestrates: unless the task is trivial, delegate exploring, implementing, testing and reviewing to subagents, at a model and effort that fit the task.
- [judgement] Prefer small diffs over broad refactors. Keep files under ~500 lines; tests may exceed it. Add an abstraction only once a second use exists. Ship no backward-compat shim unless real consumers or persisted data need one.

## Tech stack

Plain static HTML, hand-written CSS, and one small hand-written JS file
(`assets/js/site.js`, the Page view script, the currency sign and VAT/tax switch (see **Prices**) and the mobile nav toggle — every page references it with
`<script src="/assets/js/site.js" defer></script>` at the end of `<body>`).
No generator, no Node, no Ruby, no Bundler, and no build step for the pages
themselves — GitHub Pages serves the repository root directly, exactly as
committed. The only outside requests the site makes are Statistics' script
(`https://statistics.mvdm.io/visits.js`, which `site.js` adds to every page)
and, on pages that carry a Sales Form, Sales' script
(`https://sales.mvdm.io/form.js`, a `<script defer src>` tag next to the Form).
Statistics and Sales
are mvdm.io's own services. The site serves its own fonts
(Source Serif 4, Inter, IBM Plex Mono) from `assets/fonts/` through the
`@font-face` rules at the top of `site.css`, and no page may request
`fonts.googleapis.com` or `fonts.gstatic.com` (see "How to add a page"
step 2 for the check). Don't
add inline `<script>` blocks to pages; if the site ever needs more
behavior, extend `site.js`. The one exception is a
`<script type="application/ld+json">` block: it is inert data, not
behavior, and the homepage, the About page, the six Landing pages, the ten Compliance
Framework pages, the four comparison guides (ISO 27001 vs SOC 2, ISO 42001 vs EU AI Act, ISO 27001 vs GDPR and SOC 2 vs GDPR), the ISO 27001 Statement of Applicability template page, the questionnaire page, the Dutch page, the Partners page, the consultant partner page and the ten posts each carry one (see
**Prices** and "How to add a page" below; the Compliance page's, the
Framework pages', the comparison guides', the template page's, the questionnaire page's and the Dutch page's blocks also hold a `FAQPage`). Executable inline scripts stay
forbidden.

The one exception is the Pages deploy workflow
(`.github/workflows/pages-deploy.yml`), which does run build steps
of its own: the legal pack (see **Legal documents** below), the Share cards
(see **Share cards** below), and the sitemap's `<lastmod>` dates (see **Page
/ URL structure** and "How to add a page" step 4). Its first two steps build
nothing: the first checks that every page's own-address copies equal the
address `sitemap.xml` lists for it (see **Page / URL structure**), and the
second checks that no page or script carries a code comment (see **Code
carries no comments**).

## Page / URL structure

Every URL is a directory containing an `index.html`, so links never carry a
`.html` suffix:

```
index.html                         /            (homepage)
pricing/index.html                 /pricing/    (yearly prices for all six Products)
404.html                           served for unmatched paths
products/<name>/index.html         /products/<name>/   (6 Product Landing pages)
products/compliance/iso-27001/index.html   /products/compliance/iso-27001/   (Framework page)
products/compliance/iso-42001/index.html   /products/compliance/iso-42001/   (Framework page)
products/compliance/eu-ai-act/index.html   /products/compliance/eu-ai-act/   (Framework page)
products/compliance/soc-2/index.html       /products/compliance/soc-2/   (Framework page)
products/compliance/gdpr/index.html        /products/compliance/gdpr/   (Framework page)
products/compliance/iso-9001/index.html    /products/compliance/iso-9001/   (Framework page)
products/compliance/iso-14001/index.html   /products/compliance/iso-14001/   (Framework page)
products/compliance/cyber-essentials/index.html   /products/compliance/cyber-essentials/   (Framework page)
products/compliance/nen-7510/index.html    /products/compliance/nen-7510/   (Framework page)
products/compliance/nis2/index.html        /products/compliance/nis2/   (Framework page)
products/compliance/iso-27001-vs-soc-2/index.html   /products/compliance/iso-27001-vs-soc-2/   (comparison guide, not a Framework page)
products/compliance/iso-42001-vs-eu-ai-act/index.html   /products/compliance/iso-42001-vs-eu-ai-act/   (comparison guide, not a Framework page)
products/compliance/iso-27001-vs-gdpr/index.html   /products/compliance/iso-27001-vs-gdpr/   (comparison guide, not a Framework page)
products/compliance/soc-2-vs-gdpr/index.html   /products/compliance/soc-2-vs-gdpr/   (comparison guide, not a Framework page)
products/compliance/iso-27001-statement-of-applicability-template/index.html   /products/compliance/iso-27001-statement-of-applicability-template/   (template page, not a Framework page)
products/compliance/iso-27001-statement-of-applicability-template/iso-27001-soa-template.xlsx   template page's download
products/compliance/iso-27001-statement-of-applicability-template/iso-27001-soa-template.csv    template page's download
products/compliance/security-questionnaires/index.html   /products/compliance/security-questionnaires/   (questionnaire page, not a Framework page or Landing page)
products/compliance/for-consultants/index.html   /products/compliance/for-consultants/   (consultant partner page, not a Framework page or Landing page)
nl/gemeenten/index.html            /nl/gemeenten/   (Dutch page, for gemeenten)
blog/index.html                    /blog/       (post index)
posts/<slug>/index.html            /posts/<slug>/       (10 posts)
projects/index.html                /projects/   (Resume index)
projects/<slug>/index.html         /projects/<slug>/    (8 Resume entries)
legal/index.html                   /legal/      (lists the 6 legal pages, links the pack)
legal/<doc>/index.html             /legal/<doc>/        (6 Legal pages: terms,
                                   privacy, dpa, subprocessors, company,
                                   partners)
legal/terms/terms-of-service.pdf   deploy-generated PDF beside each legal page
legal/privacy/privacy-notice.pdf
legal/dpa/data-processing-agreement.pdf
legal/subprocessors/subprocessor-list.pdf
legal/company/company-details.pdf
legal/partners/partner-terms.pdf
legal/mvdmio-legal-pack.zip        deploy-generated pack of all 6 (see
                                   Legal documents section below)
about/index.html                   /about/
open-source/index.html             /open-source/
partners/index.html                /partners/   (Partners page, not the Legal page /legal/partners/)
feed.xml                           /feed.xml    (hand-maintained RSS)
sitemap.xml, robots.txt            search-engine files, served at root
llms.txt                           /llms.txt    (plain markdown summary for
                                   language models; only its Compliance
                                   bullet holds prices and the trial, and
                                   it is not in sitemap.xml)
assets/css/site.css                the one shared stylesheet
assets/js/site.js                  the one shared script (Page view + currency sign + nav toggle)
assets/images/, assets/img/        images and favicons
```

`/consultancy/` is gone with no redirect — do not recreate it. There is no
`_tabs/`, `_posts/`, `_projects/`, `_config.yml`, `Gemfile`, or any other
Jekyll/Chirpy machinery; do not reintroduce any of it.

The committed `sitemap.xml` lists addresses only. The deploy adds
`<lastmod>` to every entry from git history (the date each page's own
`index.html` was last committed); nobody writes it by hand. The deploy fails if an
address in `sitemap.xml` has no page file, so removing or renaming a page
includes updating its sitemap entry.

The deploy also fails when any copy of a page's own address differs from the
address `sitemap.xml` lists for it, before it builds or publishes anything,
and it lists every mismatch in the one run. The copies compared are the
canonical link, `og:url`, `og:image` (the share card path mirroring the URL),
the `url`, `mainEntityOfPage` and `@id` of each top-level node of the page's
structured data, a `BlogPosting`'s `image`, and the last item of a
`BreadcrumbList`. It also fails on a missing or duplicated canonical link,
`og:url` or `og:image`, and on a structured-data block that is not valid JSON.
Addresses that point at other pages (the publisher, the author, offers, the
earlier breadcrumb items) are not compared.

## Shared stylesheet and design tokens

`assets/css/site.css` is the single stylesheet for the whole site — every
page links it, nothing else. It carries the "Boardroom" design system:

- **Tokens** (custom properties near the top of the file): paper background
  `--paper`, ink `--ink`, pine `--pine` (buttons), hairline `--hairline`,
  plus one accent variable per product — `--acc-compliance`,
  `--acc-translation-tools`, `--acc-health-check`, `--acc-statistics`,
  `--acc-commonplace`, `--acc-sales`. A Landing page sets its accent by putting
  `data-product="<name>"` on its `<html>` tag; the registry in `site.css`
  (right under the tokens) maps that attribute to `--acc`, and the page
  reads `var(--acc)` everywhere. Don't hardcode a product's hex color
  inline, and don't set `--acc` from a page-level `<style>` block.
- **Reusable classes**: `.wrap` (page-width container), `.eyebrow`/`.mono`
  (small caps/mono labels), `.clause` (hairline-ruled, mono-numbered
  section — "01", "02"…), `.duo` (two-column text-beside-illustration
  section) with `.duo.rev` to flip which side the text sits on (alternates
  per feature section on a Landing page), `.ledger` (pricing table with
  dotted leader lines; other Products keep a `.total` row, Compliance's
  ledger does not), `.tiles`/`.tile` (card grid, used
  by the Resume index and Open source page), `.page-head` (generic page
  header), `.post-head`/`.post-image`/`.prose` (post and Resume entry
  layout), `.btn` (pine primary button) and `.btn.sm` (quieter secondary
  button), `.site-util` / `.site-util-inner` (header upper row: Open
  source, Blog, About, Resume), `.foot-inner` / `.foot-id` / `.foot-legal`
  / `.foot-sep` (two-line footer; spaced dashes are `.foot-sep::before`
  on a wrapper that is not a link — do not put `.foot-sep` on a link),
  `.table-scroll` (keyboard-focusable wrapper that scrolls a wide
  `.legal-table` sideways), `.subhead` (subheading inside a clause
  section), `.storage-table` (beside `.legal-table`, Privacy Notice section 4
  tables only; 700px and below, screen only, each row stacks and `site.css`
  writes the headings of columns 2–4. New name in column 1: `<wbr>` after each
  `.` and `:` with text after it, not after a leading dot. Renamed section 4
  column heading: rename in `site.css` too).
- The site is light-only: no dark mode, no theme toggle, and no
  `prefers-color-scheme: dark` overrides — don't add any.
- Reduced motion: any animation/transition must be guarded so
  `prefers-reduced-motion: reduce` disables it.
- Focus states must stay visible on every interactive element — don't
  suppress `:focus`/`:focus-visible` outlines.

Adding new shared UI: put the class in `site.css`, not in a `<style>` block
on one page. Page-specific one-offs (e.g. an inline SVG illustration) can
live in the page itself.

## Code carries no comments

HTML and script carry no comments: no `<!-- -->` in any HTML file, and no `//`
or `/* */` in `assets/js/site.js` or in an inline `<script>`. Explain the code
through names and structure, or record the reason in an ADR. There are no
exceptions. CSS (`assets/css/site.css` and `<style>` blocks), the deploy
workflow and `.agents/` are out of reach. The deploy step "Check that no page
or script carries a code comment" enforces it, before anything is built or
published, and lists every comment it finds in one run. See
[ADR-0003](docs/adr/0003-code-carries-no-comments.md).

## How to add a page

1. Create `<path>/index.html` (a new directory with an `index.html` inside,
   so the URL has no file extension).
2. Copy the `<head>` block from a page of the same kind (a Landing page
   from another Landing page, a post from another post, etc.) — same
   Inter preload link (`<link rel="preload" as="font" type="font/woff2"
   crossorigin href="/assets/fonts/inter-latin.woff2">`, directly before
   the stylesheet link, and no other font preload), same favicon links,
   same `assets/css/site.css` link. A page never links Google Fonts; the
   check is `grep -rlE "googleapis|gstatic" --include=*.html
   --exclude-dir=.agents .`, which must list nothing. Give it its own `<title>` and `<meta name="description">`, both
   distinct from every other page's, and its own `<link rel="canonical">`.
   Copy the Share card block too (`og:title`, `og:description`, `og:url`,
   `og:image` and the rest) from that same sibling page, directly after the
   canonical link — `og:title`/`og:description` carry the share-preview
   wording, and `og:title` may differ from `<title>` (a Landing page's
   `<title>` carries the search keywords, its `og:title` stays brand-first
   "Product | mvdmio", and a Framework page's `og:title` reads
   "Compliance for <Framework> | mvdmio"). Site-wide, every
   page `<title>` and `og:title` separates the page name from the brand with
   " | " ("Blog | mvdmio", "Terms of Service | mvdm.io"), never an em dash,
   and `og:image:alt` uses ": " in place of a dash, because screen readers say
   "vertical bar" for "|". `og:image:alt` is built from the hero `.eyebrow`
   text with " · " replaced by a single space, then ": ", then the `<h1>` text
   with any markup such as `<em>` removed. Three exceptions. The homepage:
   its `og:image:alt` is its `og:title` with " | " replaced by ": ", because
   the deploy draws the homepage card from `og:title`. Questionnaire page
   (`products/compliance/security-questionnaires/`): eyebrow as above, ": ",
   then page name in `<title>`, not `<h1>`; change to eyebrow or `<title>`
   updates it. Compliance Landing page (`products/compliance/`):
   "mvdmio Compliance: " then eyebrow text, not `<h1>`. Change to eyebrow updates
   it, change to `<h1>` does not. A change to a page's
   `<h1>` or `.eyebrow` updates its `og:image:alt` in the same change.
   The `og:description` mirrors this page's meta
   description, `og:url` its canonical, and its `og:image` path
   mirrors the new URL (see **Share cards** below). `og:type` is `article`
   for a post, `website` for everything else. A Landing page also copies
   the `<script type="application/ld+json">` block from a sibling Landing
   page, directly after the Share card block, and adapts it: one
   `SoftwareApplication` with the Product's `name`, canonical `url`, the
   page's own meta description, an `applicationCategory`, and its price
   as `offers` (see **Prices** below). The Compliance page's block also
   holds a `FAQPage` whose answers equal the visible answers of its
   `#faq` section, and so does the block of each Compliance Framework page
   (`products/compliance/iso-27001/`, `products/compliance/iso-42001/`,
   `products/compliance/eu-ai-act/`, `products/compliance/soc-2/`,
   `products/compliance/gdpr/`, `products/compliance/iso-9001/`,
   `products/compliance/iso-14001/`, `products/compliance/cyber-essentials/`,
   `products/compliance/nen-7510/`, `products/compliance/nis2/`),
   which holds one EUR `Offer` for its Framework (the GDPR page holds two, one
   each for the EU GDPR and the UK GDPR), each with its USD `Offer` beside it. So does the block of the Dutch page
   (`nl/gemeenten/`), which holds one EUR `Offer` each for BIO2 and the AVG, with a USD `Offer` beside each,
   and has `inLanguage` `nl`. Each `SoftwareApplication` carries a
   `publisher` naming the homepage's `Organization` by `@id`. The block of
   each Framework page also holds a `BreadcrumbList` of three `ListItem`s at
   positions 1 to 3: mvdmio at `https://mvdm.io/`, Compliance at
   `https://mvdm.io/products/compliance/`, and the Framework, named as the
   page shows it ("SOC 2", "GDPR"), at the page's own canonical address.
   Only the Framework pages, the four comparison guides (ISO 27001 vs
   SOC 2, ISO 42001 vs EU AI Act, ISO 27001 vs GDPR and SOC 2 vs GDPR), the
   ISO 27001 Statement of Applicability template page, the questionnaire page (the guides,
   the template page and the questionnaire page each hold a `FAQPage` and a
   `BreadcrumbList`, no `Offer`), the Partners page and the consultant partner
   page carry a `BreadcrumbList`; the Compliance
   Landing page, the Dutch page and every other page have none. A
   Framework page writes its canonical address four times: in the canonical
   link, in `og:url`, in the `url` of its `SoftwareApplication` and in item 3
   of the `BreadcrumbList`, and the four are equal. The homepage
   carries its own block (an `Organization` and a `WebSite`, no price), and
   the About page one (a `ProfilePage` with a `Person`, no price). Partners
   page (`partners/index.html`) block: one `@graph`, two nodes. A `WebPage`:
   `url` = canonical address, `name` = `<h1>`, `description` = meta
   description, `publisher` = homepage's `Organization`, named by `@id`;
   `publisher` object also carries that organization's own `name` and `url`. A
   `BreadcrumbList` of two `ListItem`s: mvdmio at `https://mvdm.io/`, then
   Partners at page's canonical address. No `FAQPage`, `SoftwareApplication`
   or `Offer`. Consultant partner page
   (`products/compliance/for-consultants/`) block: same shape as Partners
   page's, but `BreadcrumbList` of three `ListItem`s: mvdmio at
   `https://mvdm.io/`, Compliance at `https://mvdm.io/products/compliance/`,
   then "For ISO 27001 consultants" at page's canonical address. A post
   copies the block from a sibling post, directly after the Share card block,
   and adapts it: one `BlogPosting` whose `@id` is its canonical address plus
   `#article`, `headline` equal to its `<h1>`, `description` equal to its
   meta description, `datePublished` equal to its `<time datetime>`, `url` and
   `mainEntityOfPage` equal to its canonical address, `image` equal to its
   `og:image`, `author` referencing `https://mvdm.io/about/#michiel` (the
   `Person` of the About page), `publisher` referencing
   `https://mvdm.io/#organization`, and `inLanguage` `en`; no price and no
   `dateModified`, because the site tracks no modified date on posts. No
   other kind of page has a block. Five kinds of block restate visible text: the
   homepage `Organization` repeats the Company details (legal name, address,
   VAT number, Chamber of Commerce number) of `legal/company/`, the About
   `Person` repeats the email and LinkedIn link of the About page's contact
   line, a post's `BlogPosting` repeats the post's title, date and
   description, and the Partners page's and the consultant partner page's
   `WebPage` each repeat their page's `<h1>` (as `name`) and meta description.
   Edit each block together with the text it copies.
3. Reuse the shared skip link (`<a class="skip-link" href="#main">`, first
   element in `<body>`, pointing at `<main id="main">`), the two-row
   header, the two-line footer, and the `site.js` script tag from a
   sibling page exactly — don't invent a second nav. The one exception
   is a page whose language is not English: it keeps the frame in
   English, puts `lang="en"` on the skip link, on `<header>` and on
   `<footer>` as the one change to the copied frame (so a screen reader
   reads the English frame with English pronunciation), and sets its own
   language on `<html>` (the Dutch page uses `lang="nl"`). A page in
   English carries no `lang` on those three elements, so a frame copied
   from the Dutch page loses them. The header's upper row is `.site-util` (Open source, Blog, About, Resume); the lower row
   is `.site-nav-inner` / `#nav-links` (the six Product names, then Get
   started). Get started in that header always opens
   `https://compliance.mvdm.io`, including on a new Landing page — do not
   point it at that Product's own application. Hero and other in-page Get
   started buttons stay pointed where they belong. The footer is
   `.foot-inner`: identity on `.foot-id`, which ends with a **Partners** link
   to `/partners/`, after the email link, that every copy must keep; Legal pages on
   `.foot-legal`, which starts with a link to the `/legal/` hub that every
   copy must keep. Copy that footer wrap from a sibling page exactly —
   dashes are `.foot-sep::before` on a wrapper that is not a link. Do
   not put `.foot-sep` on a link. Every `<img>` carries `width` and
   `height` equal to the pixel size of the file its `src` serves (not the
   size it displays at), and `loading="lazy"` only when it starts below
   the first screen.
4. Add the new URL to `sitemap.xml` — this is also what gets the new page a
   Share card at the next deploy (see **Share cards** below). List the
   address only: the deploy adds `<lastmod>` from git history, and nobody
   writes it by hand.
5. If it's a new post: add it to `blog/index.html`'s list (and to
   `feed.xml`'s items, most-recent-first) and its own `posts/<slug>/`
   directory, whose `<head>` carries the `BlogPosting` block from step 2.
6. If it's a new Resume entry: add it to `projects/index.html`'s tile grid
   in the same order.
7. If the new page is a Framework page, or another page built around one
   Framework like the Dutch page, link that Framework's name in the
   homepage's framework strip (the `.strip` section under the hero) in the
   same change. A link to a page in Dutch carries `hreflang="nl"`.
8. A new Framework page also edits this file in the same change: the
   Page / URL structure list, the Framework page count under **Tech stack**,
   both Compliance lists under **Prices** (price change, AI credit
   change), and the Framework order below, where it goes last. It also keeps
   the numbered "Other frameworks in Compliance" section complete. The new
   page carries that section, copied from a sibling Framework page, numbered
   next in the new page's own sequence after its Pricing and trial section,
   linking every other Framework page and not itself. The Framework pages
   share one order: ISO 27001, SOC 2, GDPR, ISO 9001, ISO 14001, ISO 42001,
   EU AI Act, Cyber Essentials, NEN 7510, NIS2. The sibling's list lacks the sibling's own
   entry, so add it back in its place in that order, and leave out the new
   page's own entry, which would sit last. Every existing Framework page
   gains a link to the new page in that section, at the end of its list,
   which keeps the order. After copying the JSON-LD block from a sibling
   Framework page, replace the name and address of the `BreadcrumbList`'s
   item 3 so the trail does not name the sibling; its address equals the new
   page's canonical link.

## Prices

Compliance is billed per Framework. Its Landing page hero holds the
Flagship band as a headline — one literal string in `<p class="fee"
id="price">…`. The Compliance ledger lists every distinct Framework fee
and may repeat the Flagship figure; it has no organisation-total row. The
homepage Flagship fee line names the Flagship-band Frameworks that paragraph A
(below) does not, as "also" at that fee, and may
add one sentence giving a "from" price for the other Frameworks. That
"from" price equals the lowest Framework fee on the Compliance Landing
page ledger (€199 today), so a fee change keeps the two in step. The line
lists no cheaper band individually and names no AI credit amount.

Homepage and Compliance Landing page heroes both carry paragraph A directly
under `<h1>`: ISO 27001 and SOC 2 at €999, unlimited users, 30 days with no
card.

Every other Product states a single price in its hero price line (`<p
class="fee" id="price">…`; business Products: "€999 / year, excl. VAT";
Commonplace: "€99 / year, incl. VAT"). The ledger's totals row on those
pages repeats the number as it stands. Beyond that, the only other place
a price may appear is the page's JSON-LD block (see below) — do not
introduce it anywhere else on those pages (meta description, prose, etc.
must paraphrase around it or link to `#price` instead of repeating the
figure).

A price amount in the page body marks its currency sign: it is written
`<span data-currency>€</span>999`, so the number appears once. `site.js`
fetches `/cdn-cgi/trace` from the same origin and, when its `loc=` line says
`US`, sets every marked sign to `$`; the number stays the same, because a US
visitor is billed the euro number in dollars. The word VAT beside a marked
price in the body ("excl. VAT", "excluding VAT", "incl. VAT") is written
`<span data-tax>VAT</span>`, and `site.js` sets it to `tax` together with the
signs. A failed fetch, another country and a browser that runs no script leave
the € and the VAT. Meta, `og:`, JSON-LD, `llms.txt` and the Dutch page ("excl.
btw") keep their wording. Marked: the hero price line, the
ledger and band rows, totals, the visible FAQ answers and any other body prose
that quotes a price, on every page that has one. Not marked, and still €: meta
descriptions, `og:` and `twitter:` descriptions, the JSON-LD `description` and
FAQ answer text (the answers mirror the visible FAQ but are structured data),
`llms.txt`, and any other text that is not page body. A new price amount in the
body gets its sign marked in the same change. The `$10` and `$5` AI credit
amounts are dollars on every page and are not marked.

Each Landing page's JSON-LD block (`<script type="application/ld+json">`
in the `<head>`, after the Share card block) restates the price as
machine-readable data: `price` as a number, `priceCurrency` `EUR`, and a
`PriceSpecification` with `valueAddedTaxIncluded` (false for the
business Products and Compliance, true for Commonplace) and a one-year
`billingDuration`. The type is `PriceSpecification`, not
`UnitPriceSpecification`, because Google's Rich Results Test rejects
`UnitPriceSpecification` on a `SoftwareApplication` Offer; `billingDuration`,
`unitCode` and `referenceQuantity` stay on it on purpose. Every
EUR `Offer` has a USD `Offer` directly after it, equal in every field but
`priceCurrency` (`USD`, in the `Offer` and in its `PriceSpecification`): the
price, `valueAddedTaxIncluded`, `billingDuration`, name and `url` are the
same. Wherever this section says an `Offer` is edited, the EUR `Offer` and its
USD `Offer` are edited together. Compliance's block holds one EUR `Offer` per band row of
the table, named by that row's Frameworks, each per Framework. Two band rows,
and so two `Offer` pairs, share the €999 fee: NIS2 stands apart because its AI
credit amount differs. A €999 change edits both. The block
repeats only what the page shows: no ratings, no reviews, and the `Offer`
(price) entries carry no AI credit amounts. A `FAQPage` answer may name an
AI credit amount when it equals the visible answer. The homepage block
holds no price. The
Compliance page's block holds one `SoftwareApplication` and one `FAQPage`
(in a `@graph`); the `FAQPage`'s answers are the same strings as the
visible answers in the page's `#faq` section, with no markup in them, so
they carry whatever the visible answer says, including the cost answer's AI
credit sentences (which Frameworks include $10 and which $5). The FAQ's cost
answer repeats the Compliance fees and names the frameworks of each fee, grouped
by fee, not by band row, so NIS2 stands with the other €999 Frameworks there and
in `llms.txt`'s Compliance bullet; its billing answer states no fee.

The homepage mentions each Product's price **at most once** (Compliance in
the hero, split over paragraph A and the fee line with each Framework named
once, Translation Tools in its clause tail, the other four on
their cards). Prices are hand-written against what's actually configured
in Stripe; there is no page-load fetch and no sync. A later Compliance
price change edits the hero, paragraph A on both pages, the band table, the matching `Offer` in the
page's JSON-LD block, the FAQ's cost answer (in the visible FAQ and in the
JSON-LD), the three fee tiers in `llms.txt`'s Compliance bullet, the fee rows on `pricing/index.html`, and at most the homepage Flagship line. A change to
the FAQ's trial answer edits that bullet's trial sentences too. Trial change:
also edit trial sentence (30 days, no card) under "What you sell", Partners
page `partners/index.html`. Trial change also edits paragraph A on both pages
(`index.html`, `products/compliance/index.html`). Trial change also edits questionnaire page
`products/compliance/security-questionnaires/`: section 04 trial sentences,
trial FAQ answer (visible and JSON-LD). Trial change also edits `How to use`
sheet of published workbook
`products/compliance/iso-27001-statement-of-applicability-template/iso-27001-soa-template.xlsx`
(states "30 day trial"). Compliance price change
also edits the Framework page `products/compliance/iso-27001/`: its meta
description and `og:description` (which state the €999 fee and equal the
JSON-LD `description`), its Pricing and trial section (which states the €999 fee), its FAQ cost
answer (visible and in the JSON-LD) and its
`Offer`. It also edits the Framework page `products/compliance/iso-42001/`:
its meta description and `og:description` (which state the €749 fee and equal
the JSON-LD `description`), its Pricing and trial section (which states the €749 fee), its FAQ cost answer
(visible and in the JSON-LD) and its `Offer`. It also edits the Framework page `products/compliance/eu-ai-act/`:
its meta description and `og:description` (which state the €199 fee and equal
the JSON-LD `description`), its Pricing and trial section (which states the €199 fee), its FAQ cost answer (visible and in the JSON-LD) and its `Offer`.
It also edits the Framework page `products/compliance/soc-2/`: its meta description
and `og:description` (which state the €999 fee and equal the JSON-LD
`description`), its Pricing and trial section, its FAQ cost answer
(visible and in the JSON-LD), its US-price FAQ answer (visible and in the JSON-LD; the amount in it is a literal `$999`, the euro number written in dollars, which `site.js` does not swap) and its `Offer`.
It also edits the Framework page `products/compliance/gdpr/`: its meta description
and `og:description` (which state the €199 fee and equal the JSON-LD
`description`), its Pricing and trial section (the €199 fee for each of the EU GDPR
and the UK GDPR, and the ISO 27001 sentence, which a €999 change edits too), its FAQ cost
answer (visible and in the JSON-LD) and its two `Offer`s.
It also edits the Framework page `products/compliance/iso-9001/`: its meta description
and `og:description` (which state the €999 fee and equal the JSON-LD
`description`), its Pricing and trial section (which states the €999 fee, and the ISO 27001 sentence, which a €999 change edits too), its FAQ cost
answer (visible and in the JSON-LD) and its `Offer`.
It also edits the Framework page `products/compliance/iso-14001/`: its meta description
and `og:description` (which state the €749 fee and equal the JSON-LD
`description`), its Pricing and trial section (which states the €749 fee), its FAQ cost
answer (visible and in the JSON-LD) and its `Offer`.
It also edits the Framework page `products/compliance/cyber-essentials/`: its meta description
and `og:description` (which state the €199 fee and equal the JSON-LD
`description`), its Pricing and trial section (which states the €199 fee), its FAQ cost
answer (visible and in the JSON-LD) and its `Offer`.
It also edits the Framework page `products/compliance/nen-7510/`: its meta description
and `og:description` (which state the €749 fee and equal the JSON-LD
`description`), its Pricing and trial section (which states the €749 fee, and a literal `$749` in its US sentence, which `site.js` does not swap), its FAQ cost
answer (visible and in the JSON-LD), its US-price FAQ answer (visible and in the JSON-LD; the amount in it is the same literal `$749`) and its `Offer`.
It also edits the Framework page `products/compliance/nis2/`: its meta description
and `og:description` (which state the €999 fee and equal the JSON-LD
`description`), its Pricing and trial section (which states the €999 fee, and a literal `$999` in its US sentence, which `site.js` does not swap), its FAQ cost
answer (visible and in the JSON-LD), its US-price FAQ answer (visible and in the JSON-LD; the amount in it is the same literal `$999`) and its `Offer`.
It also edits the comparison guide `products/compliance/iso-27001-vs-soc-2/`
when the €999 fee changes: its Pricing and trial section states it.
It also edits the comparison guide `products/compliance/iso-42001-vs-eu-ai-act/`
when the €749 or €199 fee changes: its Pricing and trial section states both.
It also edits the comparison guide `products/compliance/iso-27001-vs-gdpr/`
when the €999 or €199 fee changes: its Pricing and trial section states both, and its last FAQ answer states the €199 fee (visible and in the JSON-LD).
It also edits the comparison guide `products/compliance/soc-2-vs-gdpr/`
when the €999 or €199 fee changes: its Pricing and trial section states both, its FAQ answer on whether the EU GDPR and the UK GDPR are the same framework states the €199 fee (visible and in the JSON-LD), and a €999 change also edits its US-price FAQ answer (visible and in the JSON-LD; the amount in it is a literal `$999`, the euro number written in dollars, which `site.js` does not swap).
It also edits the Dutch page `nl/gemeenten/`: its meta description
and `og:description` (which state the BIO2 and AVG fees and equal the
JSON-LD `description`), its "Wat het kost" section, its FAQ cost answer
(visible and in the JSON-LD) and its two `Offer`s. A Framework page or the Dutch page states each fee on its own and adds no
total. A later change to an AI
credit amount edits the `$10` and `$5` row labels of the band table and the
FAQ cost answer on
`products/compliance/index.html` (the cost answer exists twice: as visible
text and as the `FAQPage` answer in the page's JSON-LD block, whose last two
sentences name which Frameworks include $10 and which $5, as `llms.txt`'s
Compliance bullet does; a Framework added or moved between fees or credit
amounts edits them). On `products/compliance/iso-27001/` it edits the
Pricing and trial section's sentence about included credit and the FAQ cost
answer, visible and in the JSON-LD. On `products/compliance/iso-42001/` it
edits the Pricing and trial section's sentence about included credit and the
FAQ cost answer, visible and in the JSON-LD. On `products/compliance/eu-ai-act/`
it edits the Pricing and trial section's sentence about included credit and the
FAQ cost answer, visible and in the JSON-LD. On `products/compliance/soc-2/` it edits the
Pricing and trial section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/gdpr/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/iso-9001/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/iso-14001/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/cyber-essentials/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/nen-7510/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/nis2/` it edits the Pricing and trial
section's sentence about included credit and the FAQ cost answer, visible and in
the JSON-LD. On `products/compliance/iso-27001-vs-gdpr/` it edits the Pricing and trial
section's sentence about included credit and the last FAQ answer, visible and in
the JSON-LD. On `products/compliance/soc-2-vs-gdpr/` it edits the Pricing and trial
section's sentences about included credit and the FAQ answer on whether the EU GDPR and the UK GDPR are the same framework, visible and in
the JSON-LD. On `nl/gemeenten/` it edits the "Wat het
kost" section's credit sentence and the FAQ assistant answer, visible and in
the JSON-LD. It also edits the `$10` and `$5` amounts in `llms.txt`'s Compliance bullet. The `Offer` entries need no edit for it
(the JSON-LD paragraph says they carry no AI credit amounts). A later change to another Product edits its hero price line (and the ledger total
row), that page's JSON-LD block, that Product's row on `pricing/index.html`, and at most one line on the homepage.

€999, €749 or €199 fee change also edits Partners page price list under "What
you sell" and the matching fee row on `pricing/index.html`. List names each tier's Frameworks, so Framework added, removed or
moved between tiers edits both. €999 change also edits worked example under
"What you earn" (€999 fee, €199.80 Commission) and same two amounts in page's
"Short Dutch note" section (Commission written `€199,80` there). €749 or €199
change: price list only. €199.80 = Commission rate times €999 fee; change to
either means recalculating. Example of a Commission, not total of fees.

Commission rate change (20% today) edits, on Partners page: meta description,
`og:description`, JSON-LD `description`, introduction, "What you earn" (both
mentions, worked example amount), "This is also for consultancies", "Short
Dutch note" section (rate, amount). Also Partners bullet in `llms.txt`.

Consultant partner page `products/compliance/for-consultants/` repeats fees,
trial and Commission rate. €999, €749 or €199 fee change edits its section 03
fee list; list names each tier's Frameworks, so Framework added, removed or
moved between tiers edits it too. List leaves out NIS2 and NEN 7510 on purpose.
€999 change also edits the three amounts in section 04 earnings table (each =
clients × Commission rate × €999 fee). Trial change edits section 03 trial
sentences and section 02 sentence on AI assistant in the trial. Commission rate
change edits meta description, `og:description`, JSON-LD `description`, section
04 text and table amounts.

## Legal documents

`/legal/` is where the deploy's build step renders PDFs. The six legal
pages (`legal/terms/`, `legal/privacy/`, `legal/dpa/`, `legal/subprocessors/`,
`legal/company/`, `legal/partners/`) are ordinary hand-written pages like any other, but the
Pages deploy workflow (`.github/workflows/pages-deploy.yml`) additionally
renders each one to a PDF beside its `index.html` with headless Chromium,
then zips the six flat (no folder, no cover sheet, no manifest) into
`legal/mvdmio-legal-pack.zip` — before the artifact upload step, so the
published site carries them. That zip URL is a constant the six mvdmio
apps link at; don't rename it without checking `LegalPageUrls` in the
`mvdmio-suite` repo first.

A Legal page PDF is the printed document body — the heading (small label,
title, effective date) and the prose — not a print of the live page's
website controls. Print media in `assets/css/site.css` hides the skip
link, site navigation, website footer, and the Download PDF control
(`.print-hide`). The wording in the PDF remains the wording on the page.

**Never commit a PDF or the zip by hand.** They are build output, gitignored
(`legal/*/*.pdf`, `legal/mvdmio-legal-pack.zip`), and only ever correct as of
the last deploy — that's the point: a page and its PDF are always made
together, so they can't disagree. If you edit a legal page's content, the
next deploy regenerates its PDF and the pack automatically; there is
nothing else to do.

`legal/index.html` lists the six documents and links the pack; add a new
legal document to it (and to `sitemap.xml`) the same way you'd add any other
page — see "How to add a page" above. A new legal document also needs one
entry in the `legalDocs` array of the workflow's "Render legal PDFs, build the
legal pack, and render share cards" step: the page's directory under `legal/`
paired with its PDF file name, like `["terms", "terms-of-service.pdf"]`. Don't
confuse it with that step's Share card page list, which is read from
`sitemap.xml` and is not hand-kept. The pack takes every PDF `legalDocs`
renders, so there is no second list to keep.

The Privacy Notice's section 7 table restates the transfer safeguard of Stripe, Cloudflare, Sentry and xAI from the Data Processing Agreement's section 9 table. A change to one of those safeguards in the Data Processing Agreement edits the same row of the Privacy Notice table in the same change.

A Landing page that names the providers its Product uses restates the Subprocessor list: the providers every Product uses, plus that Product's own subheading. A provider added to, removed from, or moved on the Subprocessor list edits every Landing page sentence, figure label and `llms.txt` bullet that names that Product's providers, in the same change. No Landing page claims a Product adds no vendor.

Questionnaire page `products/compliance/security-questionnaires/` names Hetzner and xAI (section 04; FAQ answer on where questionnaire and records go, visible and JSON-LD). Change to either provider edits it in same change.

Partners page `partners/index.html` and consultant partner page
`products/compliance/for-consultants/` (sections 04 and 06) repeat these Partner terms
(`legal/partners/`) rules: Commission rate and what it is calculated on; rate
applies to every paid invoice from when Referral is set, renewals included, as
long as Referral stands; trials and AI credit packs earn none; 30-day hold;
monthly payout through Stripe; how customer becomes Referral; how person becomes
Partner. List = what pages repeat today. Partner terms change to any rule a page
repeats edits that page in same change. Same for Partners bullet in `llms.txt`
(repeats rate, what it is calculated on, Commission lasts as long as Referral
stands). Rate change: **Prices** lists every place.

## Share cards

Every page carries Open Graph/Twitter Card markup in its `<head>` pointing at
a 1200x630 picture of that page's own eyebrow and headline. The same deploy
step that renders the Legal PDFs (above) grows a second half that renders one
PNG per page — reading each page's `<h1>`, `.eyebrow` text and `data-product`
attribute, then screenshotting `assets/share-card.html` with those values —
into `assets/share-cards/<path>.png`, mirroring the URL
(`assets/share-cards/index.png` for the homepage,
`assets/share-cards/products/compliance.png` for the Compliance Landing
page). **Never commit a share card PNG by hand** — like the Legal PDFs, they
are gitignored (`assets/share-cards/`) build output, only ever correct as of
the last deploy.

A page missing an `<h1>` or a `.eyebrow` fails the deploy rather than
publishing a card that points at nothing — `404.html` is the one named
exception: it has no `.eyebrow` element, so the render step substitutes
`mvdmio · 404` for it alone. The homepage is also handled on its own: its
card reads its own `og:title` instead of its hero's Product-led `<h1>`/
`.eyebrow`, so the card speaks for mvdmio rather than for one Product.

`assets/share-card.html` is the template, not a page: it carries no header,
footer or Share card of its own, and it is not in `sitemap.xml`. **Tech
stack**'s "don't add inline `<script>` blocks to pages" governs pages a
reader visits, so it does not reach this file — it carries an inline
`<script>` that reads its three values (`eyebrow`, `headline`, `product`)
from its own URL's query string rather than from server-rendered content,
which also means it opens on its own, with no deploy and no Puppeteer, when
you want to see what a card looks like: serve the repo root and visit
`/assets/share-card.html?eyebrow=...&headline=...&product=...`. See
[ADR-0001](docs/adr/0001-share-card-pictures-are-rendered-at-deploy-time.md)
for why the pictures are deploy-time output rather than committed files.

The card's elements use their own `share-card-*` class names and never one of
`site.css`'s: a class such as `.card` or `.eyebrow` brings a whole page
component's styles with it. The template is published with the site, so anyone
can open it with a query string of their own: the inline script writes the
headline as text, and `<em>` is the only markup it draws. The deploy passes an
`<h1>`'s `<em>` through and reduces any other markup in it to its text. Never
write a query string value into the page as HTML.

## Sales Form consent text

This is the text marketing pastes into every mvdm.io Form, so every
lead-magnet page uses the same words:

> Email me now and then about compliance from mvdmio. I can ask you to stop at any time.

## How to verify a change

There is no test framework, and no build step for the pages themselves (the
one exception is the Pages deploy workflow's own steps — see **Legal
documents** and **Share cards** above — and note the legal PDFs, zip, Share
cards and sitemap `<lastmod>` dates are deploy-time output you won't have
locally). Verification
means serving the tree and looking at it:

1. Serve the repository root with any static file server, e.g.
   `python3 -m http.server` from the repo root, then visit
   `http://localhost:8000/`.
2. Click through the pages you touched and their neighbors (nav, footer,
   in-body links) and confirm nothing 404s.
3. Check the page at both a desktop width and a narrow (~375px) width.
4. Tab through interactive elements and confirm the focus ring is visible.
5. If you touched `feed.xml`, confirm it still parses as RSS (e.g. open it
   in a browser or feed reader, or run it through an XML parser).
6. If you added or removed a page, update `sitemap.xml` to match.
7. If you added or moved a page, run the deploy's address check: copy the
   Python between `python3 - <<'PY'` and `PY` in the workflow step "Check
   every page's address copies against sitemap.xml"
   (`.github/workflows/pages-deploy.yml`), remove the step's 10-space
   indentation, and run it with `python3` from the repo root. It prints one
   `::error::` line per mismatch and exits 1, or prints nothing and exits 0.
8. Before pushing a change to an HTML or `.js` file, run the deploy's comment
   check: copy the Python between `python3 - <<'PY'` and `PY` in the workflow
   step "Check that no page or script carries a code comment"
   (`.github/workflows/pages-deploy.yml`), remove the step's 10-space
   indentation, and run it with `python3` from the repo root. It prints one
   `::error` line per comment and exits 1, or prints nothing and exits 0.
9. If you touched a price amount in a page body, check that its sign is marked
   (`grep -rn "€" --include=*.html --exclude-dir=.agents --exclude-dir=.git .`
   lists, outside `<meta>` tags and JSON-LD text, no `€` that is not inside
   `<span data-currency>`). The local server has no `/cdn-cgi/trace`: answer it
   with `loc=US` through the browser's own request interception to see the `$`,
   and never commit a file for it.

A throwaway link-crawl script is fine for a one-off check but should not be
committed — there is no CI test suite for this repo.
