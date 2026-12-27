---
id: clofine-nebula-survey-2-gd-246
name: 'Clofine Nebula Survey II: oxygen light around the white dwarf GD 246, and 21 more faint glows'
batch_count: 22
short_description: A white dwarf 245 light-years away lights up the gas around it, and 21 more faint glows
claim: 'Public DESI and SDSS spectra of other targets show the 5007 Å line of doubly ionised oxygen around the white dwarf GD 246, 75 parsecs away: 0.31 ± 0.03 rayleighs within 15 arcmin, fading over some 20 arcmin. A star that crosses resting gas of 0.7 hydrogen atoms per cm³ gives the same light. Four more hot stars show such light, and NSNS pictures gave 17 more glows that we found in no list. All 22 are candidates, and 15 rest on the pictures alone.'
claim_type: measurement
status: candidate
kind: emission-nebula
uat:
- Emission nebulae
- Photoionization
- White dwarf stars
- Subdwarf stars
- Warm ionized medium
moving: false
discoverer: Jason Peyton (@ogiebo-survey), with Claude (Anthropic)
discovered_date: '2026-12-27'
viewer: figure
images:
  cutout: null
  fov_arcsec: 2700
  survey: dss2
  figure: findings/assets/clofine-nebula-survey-2-gd-246/figure.webp
  figure_caption: Oxygen light around GD 246 in rings (a) and halves (b) with models, around four more stars (c), and the mean of 398 spectra (d).
coords:
  ra_deg: 348.0907
  dec_deg: 10.78443
  epoch_mjd: null
identifiers:
- GD 246
- Gaia DR3 2810585920868186240
- PHL 497
- Gaia DR3 2645718515969569792
- WDJ160236.09+381950.48
- Gaia DR3 1379348366521990144
- WDJ172003.54+112002.93
- Gaia DR3 4540271398175323776
- Gaia DR3 1034120995508390016
- GALEX J16546+0318
- Gaia DR3 4386108121227093888
- WDJ051304.75+114717.26
- Gaia DR3 3387989607472006912
- Gaia DR3 4244212086918832256
- SDSS J182242.83+432038.8
- Gaia DR3 2114626499648169984
- O11J195728+533203
- Gaia DR3 2089529322115136128
- Gaia DR3 3322017668559344768
- SDSS J185859.95+171811.5
- Gaia DR3 4514146422112014720
- Gaia DR3 211631214976867200
- Gaia DR3 354177541694231936
- Gaia DR3 1798407432240789376
summary_rows:
- label: GD 246, 5007 Å
  value: 0.31 ± 0.03 rayleighs within 15 arcmin
  dim: 398 spectra of other targets; 4959 Å 0.08 ± 0.03, expected 0.11; please double the errors
- label: model
  value: 0.7 hydrogen atoms per cm³, 13,000 K
  dim: a black body of 56,160 K that moves at 33 km/s; the light may lag behind the star, 1.5 times the doubled errors
- label: random places
  value: 98, highest 3.6 times the fit error
  dim: they scatter 1.9 times the errors of the fits
- label: all 22 glows
  value: 5 from spectra, 17 from pictures
  dim: 15 rest on the pictures alone
- label: other hot stars
  value: '785 without a known nebula: no light on average'
  dim: white dwarfs 0.007 ± 0.005 rayleighs, hot subdwarfs −0.007 ± 0.003
- label: listed first by Stefan Ziegenbalg
  value: 10 more glows, not among the 22
  dim: simg.de/catalog; our measures are in listed_by_ziegenbalg.csv
- label: paper
  value: 'alphaXiv: The Clofine Nebula Survey II'
  dim: alphaxiv.org/abs/2612.clofine-nebula-survey-ii-oxygen-light-gd-246
viewer_data:
  export_pill: Oxygen light around GD 246, from DESI and SDSS spectra
reproduce:
  command: python3 findings/code/clofine-nebula-survey-2-gd-246/check_numbers.py
  files:
  - path: findings/code/clofine-nebula-survey-2-gd-246/check_numbers.py
    label: Computes the quoted numbers from the tables here (standard library, seconds)
  - path: findings/code/clofine-nebula-survey-2-gd-246/glows.csv
    label: 'N20 to N41: place, size, brightness in the pictures and in the spectra, star, distance, motion'
  - path: findings/code/clofine-nebula-survey-2-gd-246/rings.csv
    label: Seven lines in rings around the stars of N20 to N25
  - path: findings/code/clofine-nebula-survey-2-gd-246/picture_rings.csv
    label: The same rings in the oxygen pictures
  - path: findings/code/clofine-nebula-survey-2-gd-246/halves_gd246.csv
    label: The halves ahead of and behind GD 246, with the model
  - path: findings/code/clofine-nebula-survey-2-gd-246/averages.csv
    label: Mean oxygen light around 785 hot stars by kind
  - path: findings/code/clofine-nebula-survey-2-gd-246/strongest_stars.csv
    label: The 13 strongest single stars of the first pass
  - path: findings/code/clofine-nebula-survey-2-gd-246/false_glows.csv
    label: 23 mirror images of bright stars in the pictures that look like nebulae
  - path: findings/code/clofine-nebula-survey-2-gd-246/listed_by_ziegenbalg.csv
    label: Ten glows that Stefan Ziegenbalg listed first, with our measures
  - path: findings/code/clofine-nebula-survey-2-gd-246/knots_behind_gd300.csv
    label: Two knots of light behind GD 300
  repo: https://github.com/ogienet/clofine-survey
  data_inputs: DESI DR1 and SDSS DR17 spectra through SPARCL (NSF NOIRLab); NSNS DR0.2 pictures (simg.de/nebulae3/dr0_2); Gaia DR3; GALEX; star lists of Culpan et al. 2022 and Gentile Fusillo et al. 2021
credit:
  observed_by: DESI; SDSS; Northern Sky Narrowband Survey (S. Ziegenbalg); Gaia; GALEX
  measured_by: Claude (Anthropic) for the Clofine Survey, from public data
  found_by: Clofine Survey (Jason Peyton, with Claude)
data:
  survey: DESI; SDSS; NSNS; Gaia; GALEX
  release: DESI DR1; SDSS DR17; NSNS DR0.2; Gaia DR3
  usage_rules: 'NSNS pictures are CC BY-NC-SA 4.0 (S. Ziegenbalg): linked, not copied. Only our own measurements are included, under CC BY 4.0. DESI and SDSS acknowledgements are in the paper'
known_check:
  date: '2026-12-27'
  sources:
  - Ziegenbalg’s list of uncatalogued objects (simg.de/catalog)
  - HASH (VizieR copy)
  - planetarynebulae.net
  - catalogues of emission regions, supernova remnants and galaxies
  - WHAM list of small Hα sources (Reynolds et al. 2005)
  - arXiv
  - web search
  - SkyDex up to 19:20 UT
  result: 'We found no earlier report of these 22 glows. HASH has GD 246 as a candidate (22496, from a list by David Frew), without a nebula. N22 lies 22 arcmin from PaGo 1, a nebula with another star. Ten more glows of our search were on Stefan Ziegenbalg’s list before us and are not counted here. PG 0906+597 has oxygen light, too, but Dana Patchick, David Elmore and M. J. Post had found that nebula before (PaElPos J0910.3+5930). Not reached: SIMBAD, which was out of service.'
reported_to: not yet
---

## Plain-language summary
GD 246 is the hot core of a dead star, 245 light-years away. Its ultraviolet light makes the thin gas around it glow, too faint for any eye. We also list 21 more faint glows, most of them from wide pictures of the sky.

## Introduction
Hot white dwarfs should ionise the gas that they pass. Dupree and Raymond described this in 1983, and Welsh et al. (2013) worked out zones for the white dwarfs near the Sun. We know of no earlier report that shows the light of the zone around GD 246.

## Methods
We averaged the light that is left over in DESI and SDSS spectra of other targets around 911 hot white dwarfs and hot subdwarfs, ring by ring, and at 98 random places. We also searched all pictures of the [Northern Sky Narrowband Survey](https://simg.de/nebulae3/dr0_2/) (Ziegenbalg 2025, RNAAS 9, 227) in three lines. Each glow was compared with Ziegenbalg’s own [list](https://simg.de/catalog/) first.

## Results
**GD 246 (N20).** The 5007 Å line has 0.37, 0.33, 0.28, 0.12, 0.06 and 0.04 rayleighs from the star out to 33 arcmin. The star crosses the gas at 33 km/s. A model of this gives the same rings with 0.7 hydrogen atoms per cm³ at 13,000 K. It puts 1.5 × 10¹⁷ He⁺ ions per cm² in front of the star, some 40 percent of what Vennes et al. (1993) found on the way.

**N24** is a small nebula at a probable triple star whose F star has far too much ultraviolet light. **N31** is an arc of hydrogen light half an arcminute ahead of a hot subdwarf that moves at 61 km/s, much like the one that Ortiz et al. (2026) found at TYC 3315-1807-1. **N32** is half a degree long, with oxygen light in its middle and no hot star that we could find.

| No. | In | Place (°) | Size (arcmin) | 5007 Å (rayleighs) | Hα (rayleighs) | Star |
|---|---|---|---|---|---|---|
| N20 | Pegasus | 348.09, +10.78 | 40 | 0.31 ± 0.03 (spectra) | – | GD 246 |
| N21 | Pisces | 350.99, +1.67 | 50 | 0.19 ± 0.02 (spectra) | – | PHL 497 |
| N22 | Corona Borealis | 240.65, +38.33 | 40 | 0.22 ± 0.02 (spectra) | – | WDJ160236.09+381950.48 |
| N23 | Ophiuchus | 260.01, +11.33 | 10 | 0.55 ± 0.06 (spectra) | – | WDJ172003.54+112002.93 |
| N24 | Lynx | 127.12, +57.16 | 4.6 × 3.6 | 1.27 ± 0.17 (spectra) | 0.66 ± 0.08 | probable triple star |
| N25 | Ophiuchus | 253.68, +3.33 | 40 × 36 | 0.29 ± 0.03 (spectra) | 0.47 ± 0.20 | GALEX J16546+0318 |
| N26 | Orion | 78.25, +11.81 | 16 | 0.43 ± 0.04 | 0.20 ± 0.75 | WDJ051304.75+114717.26 |
| N27 | Aquila | 303.75, +3.30 | 20 × 18 | 0.53 ± 0.07 | 1.73 ± 0.43 | Gaia DR3 4244212086918832256 |
| N28 | Lyra | 275.64, +43.22 | 28 × 18 | 0.15 ± 0.05 | 1.79 ± 0.12 | SDSS J182242.83+432038.8 |
| N29 | Cygnus | 299.33, +53.51 | 7 × 5.6 | 0.90 ± 0.08 | 1.17 ± 0.23 | O11J195728+533203 |
| N30 | Orion | 91.80, +6.61 | 2.4 | 0.58 ± 0.09 | 2.33 ± 0.55 | Gaia DR3 3322017668559344768 |
| N31 | Aquila | 284.76, +17.30 | 3.5 × 1.2 | 0.05 ± 0.20 | 8.27 ± 0.62 | SDSS J185859.95+171811.5 |
| N32 | Ophiuchus | 256.58, −14.40 | 34 × 24 | 1.12 ± 0.11 | 4.93 ± 0.67 | none found |
| N33 | Auriga | 88.82, +50.71 | 2 | 0.11 ± 0.07 | 10.63 ± 0.16 | Gaia DR3 211631214976867200 |
| N34 | Andromeda | 37.11, +47.31 | 20 × 14 | 0.70 ± 0.07 | 5.61 ± 0.38 | Gaia DR3 354177541694231936 |
| N35 | Perseus | 54.43, +39.42 | 6 × 3.4 | 0.58 ± 0.06 | 3.11 ± 0.41 | none found |
| N36 | Camelopardalis | 62.00, +67.91 | 20 × 16 | 0.29 ± 0.05 | 1.07 ± 0.24 | none found |
| N37 | Vulpecula | 316.05, +26.27 | 40 × 34 | 0.22 ± 0.07 | 4.00 ± 0.40 | none found |
| N38 | Vulpecula | 315.75, +27.03 | 17 × 5.2 | −0.03 ± 0.05 | 5.84 ± 0.39 | none found |
| N39 | Vulpecula | 321.88, +24.58 | 30 | 0.14 ± 0.03 | 2.29 ± 0.22 | Gaia DR3 1798407432240789376 |
| N40 | Aquila | 299.36, −7.50 | 12 | 0.30 ± 0.09 | 3.18 ± 0.20 | none found |
| N41 | Taurus | 70.21, +19.36 | 22 × 16 | 0.13 ± 0.06 | 6.20 ± 1.10 | none found |

Values without a note are from the pictures.

## Discussion
Every glow is a candidate, and no professional astronomer has reviewed the work. The errors of the spectra are those of the fits and should be doubled. For GD 246 the model predicts some hydrogen light that we don’t see, and a star at rest would give the same rings. Deep pictures of N24, N31 and N32 and spectra of their gas would help most. [Paper](https://www.alphaxiv.org/abs/2612.clofine-nebula-survey-ii-oxygen-light-gd-246), [data and programs](https://github.com/ogienet/clofine-survey/tree/main/data_release_3).
