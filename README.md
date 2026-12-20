# Primitive Space

Open research in astronomical signal processing, exoplanet search, and reproducible observational analysis.

## Research programme

- **Exoplanets:** photometric transits, astrometric orbits, radial velocity, multi-planet systems.
- **Source localization:** distinguish true sources from instrumental artifacts, contaminating stars and eclipsing binaries.
- **Spectroscopy:** instrument-aware optical and infrared analysis, wavelength shifts and atmospheric model comparison.
- **Habitability and biosignature research:** target prioritisation, stellar contamination removal, atmospheric chemistry and abiotic alternatives, plus single-grain planetary mass spectrometry. Habitable conditions and molecular detections are not evidence of life on their own.
- **Radio astronomy:** recurring and transient signals, interference controls and cross-observatory verification.
- **Reproducible computation:** open benchmark protocols, independent controls, measured resource use, documented failures and versioned source data.

## Public research sources

| Source | Access |
| --- | --- |
| NASA Exoplanet Archive | [Catalogues and statistics](https://exoplanetarchive.ipac.caltech.edu/) |
| ESA Gaia DR4 | [Archive](https://gea.esac.esa.int/archive/) · [Data model](https://gea.esac.esa.int/archive/documentation/GDR4/) |
| Gaia DR4 planetary candidates | [Candidate table description](https://gea.esac.esa.int/archive/documentation/GDR4/Gaia_archive/chap_datamodel/sec_dm_performance_verification/ssec_dm_gaia_exoplanet_candidates.html) · [Catalogue paper](https://arxiv.org/abs/2612.15775) |
| TESS / MAST | [Light curves and images](https://archive.stsci.edu/missions-and-data/tess) |
| T16 | [Survey light curves](https://archive.stsci.edu/hlsp/t16) · [Planet search paper](https://arxiv.org/abs/2604.18579) |
| NASA ExoMiner++ | [NASA overview](https://science.nasa.gov/open-science/deep-learning-exoplanets-tess/) |
| CETRA | [GPU transit search documentation](https://cetra.readthedocs.io/en/stable/quickstart.html) |

## Habitability and life-search roadmap

These are proposed experiments using publicly described targets and archives, not discoveries or completed analyses.

| Lane | First benchmark and sources |
| --- | --- |
| Gaia DR4 nearby systems | Cross-match candidate **source IDs** with the [NASA/HWO target-star catalogue](https://science.nasa.gov/exoplanets/target-star-catalog/); use parallax uncertainties, orbital solutions and independent RV/photometry. Giant companions do not establish the presence or habitability of moons. |
| LHS 1140 b | Compare the [reported helium escape](https://doi.org/10.1126/science.aea9708) with [four JWST NIRISS non-detections](https://arxiv.org/abs/2608.13473) and [independent limits](https://arxiv.org/abs/2608.13470). Retrieve observations through [MAST](https://archive.stsci.edu/); evaluate visits separately before combining them. |
| TRAPPIST-1 e/b | [Close-transit programme](https://arxiv.org/abs/2512.07695), JWST GO 6456: compare raw e, b-corrected e and independently reduced spectra; flag stellar flares, wavelength coverage and covariance. |
| K2-18 b control | [Joint reanalysis](https://arxiv.org/abs/2505.13407) illustrates model and reduction sensitivity. Compare alternative molecules, abiotic models and null spectra. |
| Enceladus | [Cassini CDA single-grain study](https://doi.org/10.1126/sciadv.aee7256) and [PDS CDA archive](https://doi.org/10.26033/6esc-cn13). Select documented observation windows first; calibrate time-of-flight, impact speed, background and missing fields, then compare blind classifications against published grain families. The [laboratory geochemistry study](https://doi.org/10.1126/sciadv.aei0167) motivates abiotic/biotic chemistry controls, not a claim of organisms. |

Each study should retain independent visits or grain identities, calibrated units, observational selection functions, null cases and alternative explanations. Test sensitivity against conventional matched methods before evaluating any claim on new data.

## Evidence policy

A candidate is not a confirmed planet. Each released experiment should state input provenance, exact configuration, comparator, observed result, uncertainty, failure cases and a reproducible replay route. Distinguish independent observations from repeated reductions of the same instrument. Do not describe absence from one catalogue as proof of novelty.

This repository is the public release surface. Private development, credentials, unreleased observations, internal operational status, company IP and third-party data with redistribution restrictions are not copied automatically. No licence has been selected for released source code yet; check each source data provider's terms and acknowledgement requirements. No confirmed discoveries are claimed here.

## Status

Initial public repository and research index. Release candidates, results and code will be added following review.
