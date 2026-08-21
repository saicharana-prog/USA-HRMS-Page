# Keka US HR Software landing page

`index.html` is the US HRMS landing page (`/lp/us/hr-software`) rebuilt on the
design system of the India payroll landing page (`/lp/payroll-software-india`),
so the two pages read as siblings.

Self-contained: one HTML file, inline CSS/JS, plus `assets/img/`.

## What changed

The previous HRMS page had its own visual language (Inter, `#8B5CF6`, gradient
fills, sticky-scroll module panels). It now uses the payroll page's:

| | Old HRMS page | Now (payroll design) |
|---|---|---|
| Display type | Inter 700/800 | PolySans Median |
| Body type | Inter | tt-commons-pro |
| Purple | `#8B5CF6` + `#C026D3` gradients | `#7c46f1` flat |
| Ink | `#111827` | `#090014` |
| Radii | 12–100px mixed | 4px controls / 12px cards |
| Hero | light, gradient wash | dark `#090014` with radial glows |
| Modules | sticky-scroll left-nav panels | tabbed auto-advancing carousel |
| Demo CTA | inline anchors | shared modal + HubSpot embed |

## Section order

Header · Hero · Logo strip · Stats · Bento (`#hr`) · Problem · Video ·
Modules (`#modules`) · Integrations · Stories · Closer · Demo modal

This mirrors the payroll page. Three sections the payroll page doesn't have —
Stats, Problem, Video — carry over HRMS content that would otherwise be lost;
each is built only from payroll components (`.bento`, `.video-frame`, the
payroll type scale) rather than new styling.

All US copy is preserved: multi-state payroll, all-50-state compliance,
I-9/W-4/W-2/1099, the 16 / 73% / 50 problem framing, the 5 stats, all 7
modules, and the Wingify / Joveo / Silq testimonials.

## Assets

`assets/img/` holds seven product screenshots and G2 badges that were
base64-inlined in the old page (~610KB of the old 920KB file). Everything else
loads from `keka.com`.

## Notes for whoever ships this

- **HubSpot form** — the modal embeds form `e0e54467-4147-4bda-b1bd-b2978a45dc2f`
  (the US HRMS form the old page used), via the payroll page's *developer*
  embed script so the `.hsfc-*` style overrides apply. Portal `3947363`.
- **`meta robots`** is `noindex, nofollow`, carried over from the payroll LP.
  Remove before going live if this page should be indexed.
- **Fonts** — the first `@font-face` for PolySans Median points at a relative
  `assets/fonts/` path that isn't in this repo; a later `@font-face` loads the
  same family over absolute `keka.com` URLs, so text renders correctly. Both
  rules are inherited verbatim from the payroll page.
- **`.pill` collision** — the payroll stylesheet declares `.pill` twice (modal
  badge, then integrations chip), and the second flattens the modal badge into
  a full-width bar. Fixed here with a `.modal-pane .pill` scope. The payroll
  page still has the bug.
- **Screenshot ratios** — the source screenshots vary in aspect ratio, which
  stretched cards in a row to the tallest image. Pinned to `16/9` (bento),
  `16/8` (wide bento) and `16/10` (module rail) with `object-fit:cover`.
