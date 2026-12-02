# Any Given Sunday — Website v2.0

Static website for GitHub Pages. No build step or API key required.

## Publish
1. Extract the ZIP. Visit https://github.com/new and create a repository named `ags` (public for standard free GitHub Pages).
2. Open the repository and choose Add file > Upload files (or the upload link in an empty repository).
3. Drag the **contents** of the extracted folder, including `data` and `avatars`, into the upload area. Do not upload the ZIP itself. `index.html` must be at the repository root. Commit to `main`.
4. Open Settings > Pages. Under Build and deployment choose Deploy from a branch, `main`, `/ (root)`, then Save.
5. Wait for deployment and open the URL shown in Pages, normally `https://YOUR-USERNAME.github.io/ags/`. Password: `AGS`.

## Privacy warning
The password is a client-side convenience gate, not authentication. Anyone can download the JSON and portraits from a public repository or deployed site. Do not publish if members require confidentiality. Use an authenticated hosting service instead. A private repository alone does not guarantee a private Pages site.

## Data and limitations
Source: AGS_Master_v1_2.sqlite. Exported 252 team-seasons, 1,960 matchup rows (1,936 completed), 54,743 roster rows, 3,540 draft picks, 12,289 transaction action rows and 457 trade assets. 2026 is a snapshot through week 11, not a live feed. Thirteen manager-season identities are unresolved; their temporary identities are separate. Final finishes are from standardized_finishes. Matchup analytics use archived core scores; unresolved original-vs-Yahoo score discrepancies are not adjudicated in this release. The 2024 kicker-only third-place game is excluded from team scoring statistics but retains its result. Player archive shows raw records including that game. Shotguns use available weekly scores, including consolation; missing nonparticipating teams are not imputed. TMR uses top six with fractional credit for ties at the boundary; net LAW is actual wins minus TMR. Power Lines rank uses cumulative record and points, not the unverified original editorial formula. Historical eligibility is incomplete, so optimal lineup efficiency is not published. Career streaks cross seasons; season-only streak leaderboards and era-adjusted scoring are not yet implemented. Transaction and player views are searchable by season and manager, with up to 500 matching rows shown; refine search for additional records. Draft and transaction value analytics are not yet implemented. No live updates. Browser execution testing was blocked by the environment; JavaScript syntax and unchanged exported data were checked.

## Updates
Replace the affected JSON files under `data/` and commit changes. Manager identities are linked by manager_id in teams.json; preserve team IDs and seasons. For a full refresh regenerate exports from the revised master database. Keep a local backup of the original database.

## Version 2.0
Replace the existing repository contents with this ZIP contents (including upgrade.js and startup.js). The archive JSON and portraits are unchanged from v1.0. New clubhouse homepage, profile cards, interactive rivalries, curved Power Lines with playback and synchronized weekly standings, and trophy cabinets. Personalized memorabilia is deferred. Power Lines shows record/points ranking and division labels, not reconstructed playoff seeds. Achievement badges use available archive counts.
