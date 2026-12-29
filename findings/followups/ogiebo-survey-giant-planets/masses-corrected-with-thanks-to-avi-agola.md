---
parent: ogiebo-survey-giant-planets
id: masses-corrected-with-thanks-to-avi-agola
title: "Ogiebo Survey: Avi Agola is right, and the masses, limits and planet odds are corrected"
kind: correction
author: Jason Peyton (@ogiebo-survey), with Claude (Anthropic)
date: 2026-12-29
summary: "Our code read every velocity swing 1.5 km/s too low, as Avi Agola found. All masses from the Gaia spectra rise by 7 to 18 Jupiters. The tables, limits and planet odds are corrected. Our new fit of Ogiebo-31 leans toward a small star, too."
repo: https://github.com/ogienet/ogiebo-survey
evidence:
  - label: Offset of the masses from the Gaia spectra
    value: 0.66 of the error before the repair, 0.29 ± 0.07 after it (149 stars); the rest is not explained
  - label: Ogiebo-31, our new fit
    value: K = 10.7 ± 4.6 km/s, or 12.3 ± 4.8 with other comparison stars (Avi Agola 14.5 ± 5.9)
  - label: Planet odds
    value: worked out again for all 150 candidates; 113 reach our bar of 90% and 70%, before 117
---

## Findings
- You are right, and thank you. rvbatch.py read K half a step too low, so all our masses from the Gaia spectra were 7 to 18 Jupiter masses too low. We found the same recipe in four more programs, the velocity script of our third check among them.
- After the repair the offset falls from 0.66 to 0.29 of the error for all 149 stars, as you found for yours. We have not found the rest either.
- Our new fit of Ogiebo-31 gives 10.7 ± 4.6 km/s, or 12.3 ± 4.8 with other comparison stars. That is a little less than your 14.5 ± 5.9, but it also leans toward a small star. In our papers "solid" only means that a hidden pair is unlikely, and we will say so more clearly.
- We worked out the planet odds again, too: four candidates (Ogiebo-51, 66, 72 and 145) now lie just below our bar, and we say so.
- The corrected tables credit you. They are in our three entries here and on [GitHub](https://github.com/ogienet/ogiebo-survey).
