# Portfolio status

The portfolio is ready for local review on `codex/portfolio-v1`, based on `main` at `4a4725e`. Nothing has been pushed or deployed. Run `git rev-parse HEAD` for the review commit; the handoff records the full SHA.

## What's in this version

- `index.html`: profile, portrait, current work, featured project, selected publications, and contact links.
- `research.html`: overview of doctoral work in parallel-robot mechanics and the related ICINCO paper.
- `projects/usv-rov-winch.html`: master's thesis case study with a system sketch, individual contributions, controlled tests, and limitations.
- `assets/site.css`: shared responsive styles, no JavaScript or production build. Fonts are bundled with their licenses.
- `assets/cv.pdf` and `cv.pdf`: both existing routes serve the same supplied updated CV. The portrait is a web-sized derivative; the original is kept outside the checkout.

## Preview and review

From the repository root, run `python3 -m http.server 4322 --bind 127.0.0.1`, then open `http://127.0.0.1:4322/`. Also open the two subpages using the home links. See [Claim Sources](CLAIMS.md) for locations in the evidence behind the copy.

## Open items

- Review the original schematics and project wording before publishing. No images from the thesis, symposium poster, or slides are included.
- The PhD code is not public, so there is no code link. The research page describes the ongoing question and the published benchmark, without describing unpublished results.
- The marine code link points to the public source snapshot, not an established hardware-ready release. The Arduino attachment is consistent with the controller in the thesis but was not matched byte-for-byte to the Appendix B.1 source.
- The author supplied the local HMI ZIP and thesis presentation as supplementary references; their contents were not needed to substantiate the page. Raw archives, test logs, the thesis, poster, slides, and review screenshots are not tracked.

## Verification for this review

Playwright checked all three routes at 1440 × 900, 360 × 732, and 320 × 640 in Chrome. Local links, anchor targets, image decoding, keyboard skip link and focus, reduced-motion behavior, contact URI targets, and both CV paths passed. The direct download matched the source PDF byte for byte. No horizontal overflow, failed requests, or console/page errors were observed. An axe scan found no automated WCAG A/AA violations in those checks. Desktop and mobile screenshots were inspected; the handoff provides the images separately from the site.
