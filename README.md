# The World in One Day — Friday, 4 December 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/emasinves0-commits/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/emasinves0-commits/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

One broadsheet front page summing up the world news of Friday,
4 December 2026: **40 dated stories across 11 regions**, drawn as a
single 1024×1024 PNG with 13 illustrated scenes.

## The day on the page

- **Lead:** Italy stops — a 24-hour general strike halts trains
  from Thursday 21:00 to Friday 21:00; 82 of Italo's 120 Friday
  trains run unguaranteed and only two protected flight windows
  stay in the air. Unions demand 20% pay rises and a €12 hourly
  floor, with about 70,000 air passengers hit.
- **Second lead:** Christine Lagarde is set to take the chair at
  Davos — the World Economic Forum board votes Friday on its sole
  candidate; trustees must first waive a tenure cap, and she
  leaves the ECB on 7 February with Hernández de Cos picked to
  succeed her.
- **Third lead:** India's central bank decides as inflation
  breaches 6% — the RBI announces at 10:00 IST with retail
  inflation at 6.09% and food at 8.94%; 31 of 40 economists
  expect a rise to 5.75%.
- Below the leads: a UTC timeline of the day, a numbers band
  (5.50% repo rate, ~90K expected US jobs, 2.77 million Spanish
  overseas votes, Sydney's 40°C peak after 38° by 11am, 5–3 in
  the chess final after Game 8's 41-move draw), ten more drawn
  stories, twenty-seven one-line briefs, a world map pinning
  stories 1–13, and a NOT FRIDAY box that keeps earlier wires —
  Thursday's Kyiv mall strike and Gaza force briefing, Tuesday's
  Papua clashes — off Friday's page.

Every figure on the page is attributed to its wire and carries a
confidence label: OFFICIAL, CONFIRMED, REPORTED, or SCHEDULED for
Friday events fixed before the hour. Consensus figures are marked
as expected, never as results. Figures first reported on Friday
(Game 8's draw, Sydney's observed 38°) replace the forecasts the
page was drafted with.

## How it is built

The poster is generated deterministically by a Python/PIL layout
engine from a structured stories file: navy masthead, day
timeline, region strip, three illustrated leads with WHY IT
MATTERS lines, a numbers band, ten drawn scene cards, one-line
briefs, a pin map, and the date-check box. Two renders of the
same input are byte-identical.

`main.ts` copies the committed `entry.png` to
`$MAKEFUN_OUTPUT_DIR`, so the graded program writes exactly the
image in this repository.

## License

MIT — see `LICENSE`.
