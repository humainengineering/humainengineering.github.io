# Website review candidate

The preview covers Home, Services, Tools, Insights, Videos and Contact. It is not deployed.

## Open the preview
1. Download the branch as a ZIP and extract it.
2. From the extracted folder, run `python -m http.server 8000 --bind 127.0.0.1` (on Windows, `py -m http.server 8000 --bind 127.0.0.1` also works).
3. Open http://127.0.0.1:8000/. Do not submit the contact form during review: it still points to the existing live service.

## What to review
- The shared typography, colours, keyboard-friendly navigation and footer now cover all six public pages. Both fonts load from the site itself; their licenses are in `assets/fonts`.
- Home features the three existing calculator pages. Their URLs and executable code are unchanged; the three pages now share the calculator theme. ALARP is on hold because its existing script ends mid-statement; this review copy labels it unavailable and hides the stale verdict. No formula was repaired. Process Safety Time, Nelson Curve and Release Rate were removed from featured links because their pages were not confirmed reachable.
- Home features the existing HumAIn safeguards/independent protection layers video. Videos retain the original destinations with direct YouTube links and accessible player titles. The public pages do not incorporate KEBL material or a new course.
- Removed the Insights signup that displayed “Subscribed” without recording a subscription. The Contact form provider is unchanged. Nonworking Privacy and Terms links are not shown; confirm owner-approved policy URLs and privacy disclosure before release.

## Checked
Chromium at 375 and 1440 pixels: all six public pages and internal links; actual local fonts loaded; nav and keyboard skip link; no horizontal overflow; tool and Insights filters; required contact inputs; no page script errors. The first candidate checked original calculator file hashes; the calculator styling delta preserves all script bytes. Desktop smoke checks confirmed the shared navigation and type, COMAH search and pneumatic input validation. No live contact submission, YouTube playback/captions, mobile physical-device sign-off, legal approval or engineering validation was performed.

## Owner-only preview
The private review copy disables Contact submission. The GitHub draft retains the existing production wiring; do not send a live enquiry until the recipient, permitted origin and privacy disclosure are confirmed. Neither the draft nor the private preview changes GitHub Pages.
