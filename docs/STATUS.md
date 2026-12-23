# Portfolio status

This local revision builds on `codex/portfolio-v1` at `194719288ce8fa0729d74d793d4d02e1bf5f2f05`, the original review commit. Run `git rev-parse HEAD` for the revision SHA. The existing GitHub draft is not updated by this handoff. Nothing from this revision has been pushed, merged, or deployed.

## What's in this version

- `index.html`: profile and supplied headshot, selected work, publications, and contact links. The hero's View Selected Work link jumps to the research and project entries.
- `research.html`: text-led doctoral research overview with the original LS2N RAPHy link and an official ANR link as a fallback.
- `projects/usv-rov-winch.html`: master's thesis project with an actual square-path pool frame. The case study distinguishes manual USV following from stationary USV runs and keeps the separate switch-based demonstration and winch-speed measurements in context.
- `assets/site.css`: the shared layout, Newsreader and Manrope typography, and color palette are preserved. No JavaScript or production build is needed.
- `assets/cv.pdf` and `cv.pdf`: both routes serve the same supplied CV byte for byte.

From the site directory, run `python3 -m http.server 4322 --bind 127.0.0.1`, then open `http://127.0.0.1:4322/`. The complete [claim notes](CLAIMS.md) and [image source list](IMAGES.md) are included. Raw research files are not included or linked by the site.

## Verification for this review

Playwright and Chromium checked all three pages at 1440 × 900, 360 × 732, and 320 × 640. Checks included local links and fragments, keyboard focus and skip navigation, Selected Work jump and focus, the image dimensions and aspect ratios, no horizontal overflow, and the CV filename and bytes. There were no console/page errors, failed requests, or automated axe WCAG 2.0/2.1 A/AA violations. Desktop and mobile screenshots were inspected. LS2N and its ANR fallback both opened during this revision; the fallback remains available for intermittent LS2N errors.

## Open items

- No matching PhD imagery was supplied. The research pages use text, not a marine or generic replacement image.
- The HMI code link is a public source snapshot, not an established hardware-ready release. The raw thesis, poster, archives, slides, and test logs are not included. The original portrait stays outside the checkout.
