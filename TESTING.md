# Marketly v1.4 verification

## Passed in Chromium with HTML loaded into the document

- All 20 routes render in Indonesian and English without observed JavaScript exceptions.
- All 20 routes at 360 and 390 px, both languages: no document-level horizontal overflow observed.
- Unit economics example: IDR 100,000 price, 40,000 HPP, 17% platform fee, 5,000 packaging, 15,000 ads = IDR 23,000 contribution. Live input updates tested.
- Two-proportion sample-size example: 3% vs 4%, 95% confidence and 80% power = 5,301 estimated observations per arm. Wilson 40/1000 interval ~2.95–5.40%.
- Bounded allocation: a 100-unit budget, minimums 20/0, caps 50/100 gives 50/50 under the tested weights; infeasible minima rejected.
- Plan creation, campaign linking, plan persistence in current state, historical target preservation on a new daily record, mixed-target status, snapshot recovery after record deletion.
- Dashboard reorder, visibility toggle, and cancel preservation. Common Meta, Google and TikTok headers tested using synthetic daily CSV fixtures, not live platform exports.
- XLSX report downloaded and opened programmatically (Summary, Campaign data, Plans). Input template opened and both sheets visually rendered; no formulas in template.
- PDF print content generated in Chromium as A4; both pages visually inspected. Report is generated through browser printing, not direct server PDF creation.
- v1.3-format backup normalization and v1.4 backup schema support checked. Stale revision test simulated a competing saved revision; overwrite was refused.
- Desktop and mobile overview visually inspected. JS source and service worker syntax checks pass.

## Simulated / not verified end-to-end

- Browser policy blocked localhost navigation and real IndexedDB. localStorage was simulated. The stale-revision test is not proof of actual simultaneous IndexedDB transaction behavior.
- Service-worker lifecycle, scoped cache cleanup, offline navigation and asset fallback tested in a simulated JS environment. Real install, browser cache and offline behavior on HTTPS remain to be validated after deployment.
- No formal security audit, full accessibility conformance review, stress test with maximum-size data, cross-browser QA, external ad API integration or real-user evaluation.

## Recommended deployment smoke test

1. Export a v1.3 JSON backup, load v1.4 on the same hosted origin, and verify counts, workspaces, historical targets and saved content.
2. In two browser tabs, edit in the first; verify the second cannot overwrite the first without reloading. Download a backup of unsaved changes if necessary.
3. On HTTPS, open online, wait for service-worker activation, reload, enable offline, and open Overview and a tool. Test install from browser UI.
4. Import a real daily advertising CSV only after verifying header mappings, attribution, currency and campaign ID/date uniqueness.
5. Verify printed PDF and XLSX on the target computer, including larger workspaces.

## Brand refresh QA
- Chromium rendered embedded HTML with mocked localStorage (direct localhost/file navigation blocked). Approved logo assets loaded successfully; desktop 1440px, onboarding, dark theme, compact sidebar, and mobile drawer 390px reviewed. No horizontal overflow at 390px or page errors during this smoke test.
- Favicon and PWA manifest updated; service worker cache revision changed. Actual installation/offline hosting not tested. Business logic and storage schema unchanged.
