# Portfolio publications review

This is a local review revision based on published `main` at `ddceb75f58655f221f4f85d4694219b7678e9c3e`. Nothing from this revision has been pushed, merged, or deployed.

- The homepage lists the ICINCO conference paper, the Ocean Engineering journal article, and the HAL winch preprint once each. Each entry links to the relevant research or case-study section.
- The research page distinguishes a published cantilever-benchmark study from ongoing parallel-robot assembly research. A separate Manuscripts Under Review section contains the author's exact title and status, with no specific venue, publication date, DOI, or preprint link.
- The marine case study puts the author's project-specific ROS 2 stack and PyQt5 work up front, credits existing hardware and upstream components, and has two Related Papers entries. It keeps the pool-test image, the Winch tab HMI example, and the experiment wording from the published site.
- The hardware photo leads the marine case study. ROS 2 System Architecture sits under What I Worked On, before the compact Winch tab crops; it credits thesis Fig. 7.1 and links to the full-size original and the public repository. The GitHub image matches the thesis figure pixel for pixel. The portfolio does not copy or embed it because republication permission was not established.
- The [claim notes](CLAIMS.md) record the publisher, DOI, and HAL sources and explain why the earlier cooperative-control preprint is not listed separately. The requested HAL record has a scanR metadata fallback because the direct record did not reliably load during verification.
- The site is static. The two CV routes still serve identical bytes. No original thesis, private manuscript, raw project files, or uncleared assets are included. Figure 2 in the ICINCO paper is linked but not embedded. The poster and experiment links are kept entirely outside this review commit pending clearance.

To preview from the site directory, run `python3 -m http.server 4322 --bind 127.0.0.1`, then open `http://127.0.0.1:4322/`.

Checks: Playwright Chromium at 1440, 360, and 320 px; no horizontal overflow; all local pages and anchor targets; skip-link focus; automated axe WCAG A/AA checks; actual CV download bytes and filename; responsive HMI image and full-size target; and the pool photo. The ICINCO PDF, publisher records, and DOI destinations were confirmed. The direct HAL record was identified through HAL's metadata but did not load reliably in the browser. The scanR fallback displayed the intended record. Desktop and mobile publication and architecture sections were visually checked. The full-size architecture link returned the exact GitHub source bytes.
