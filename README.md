# Spotify Product Teardown: Music Discovery

A product teardown of Spotify's Android app (v9.2.4), covering two friction points, a small survey on discovery habits, a Figma prototype of proposed fixes, and A/B test designs with success metrics.

**Status:** Work in progress. Fixes are proposed and prototyped. A/B tests have not been run.

## Contents

| Folder | What's inside |
|---|---|
| `docs/` | Teardown document: problem, evidence, proposed fixes, metrics, and open questions |
| `deck/` | 4-slide case study deck (PDF) |
| `research/` | Survey data (9 responses, participant IDs only) |
| `screenshots/` | 6 screenshots from the Android app, cropped to the relevant screens |
| `prototype/` | Links to the Figma prototype |

## Key findings

1. **Adding a song to a playlist also adds it to Liked Songs.** Users must deselect Liked Songs manually to keep it out. Observed on Android, and reported by one survey participant.
2. **Short clips are two taps deep, inside Search.** Users who don't search may never find them.
3. **Survey (n = 9):** 4 of 9 named free-tier ads or limits as a frustration; 6 of 9 said they would switch for a cheaper app or larger catalogue.

## Proposed fixes and metrics

| Friction | Proposed fix | Main metric | Guardrail |
|---|---|---|---|
| Playlist adds saving to Liked Songs | Separate the heart from "Add to playlist" | Accidental Liked Songs adds per session | Songs liked per active user |
| Clips hard to reach | Add a clips entry point to main navigation | Clip plays from non-Search entry points | Full song listens |

## Limitations

- Tested on Android only. iOS, Free-tier users, and other app versions are not yet checked.
- The survey is small (n = 9) and includes the researcher's own response. Treat it as a pattern check, not a finding.
- The persona is a draft, based on survey responses.
- A/B tests are designed but not run.

## Next steps

- Run 8 to 10 more interviews covering Free, Premium, YouTube Music, and Instagram users.
- Run a 5-person usability test on the Figma prototype.
- Test on iOS and a Free account.

## Tools

Figma (prototype), Canva (deck), Google Sheets / Excel (survey data), Word (teardown document).

## Contact

Rudraksh Gupta · https://www.linkedin.com/in/rudrakshhgupta/ · rudraksh27octin@gmail.com
