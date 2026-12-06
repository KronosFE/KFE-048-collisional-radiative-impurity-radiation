# KFE-048: Collisional-Radiative Impurity-Radiation Modeling for a Compact Spherical-Tokamak Breeder: Closing the Core and Edge Radiated-Power Budget

- **Paper:** [10.5281/zenodo.24546857](https://doi.org/10.5281/zenodo.24546857)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The radiated-power budget of a tungsten-walled compact negative-triangularity spherical-tokamak breeder, solved as a collisional-radiative problem at the frozen Hyperion operating point (Q = 3.076, fusion power 85.04 MW, plasma current 9.66 MA, core 15 keV, density 4.0e20 per cubic metre at Greenwald fraction 0.30, plasma volume 10.9 cubic metres). Under a coronal charge-state balance evaluated from OpenADAS ADF11 radiated-power coefficients, tungsten radiates at 5.70e-32 W m3 in the 15 keV core with a mean charge of 61.9, peaking at 2.05e-31 near 1 keV, while argon is two orders of magnitude weaker in the core (1.45e-33) but about 13 times harder at the 100 eV edge, the signature of a benign edge radiator. An independent ADAS hydrogenic route recovers the register bremsstrahlung to within 10 to 20 percent, confirming the 4.670 MW hydrogenic budget (bremsstrahlung 3.117, synchrotron 1.553, Z_eff 1.158). Profile-integrating the collisional-radiative emissivity gives a tungsten tolerance of about 0.19 MW per ppm and a core-purity specification of 3 ppm or below, below which the impurity add-on stays under 0.6 MW; the same effective-charge excursion carried by argon adds a tolerable, edge-weighted 1.8 MW. Public baseline only; no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`collisional-radiative-impurity-radiation-modeling-for-a-compact.pdf`](collisional-radiative-impurity-radiation-modeling-for-a-compact.pdf) | The paper, print-clean PDF |
| [`collisional-radiative-impurity-radiation-modeling-for-a-compact.html`](collisional-radiative-impurity-radiation-modeling-for-a-compact.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-048%20%E2%80%94%20collisional-radiative-impurity-radiation-modeling/collisional-radiative-impurity-radiation-modeling-for-a-compact.html)) |
| [`KFE-048_package/`](KFE-048_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-048_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-048_LICENSE-DATA`](KFE-048_package/KFE-048_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-048_package
sh KFE-048_verify.sh       # check every file against its SHA-256 checksum
sh KFE-048_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-048_REPRODUCE.md`](KFE-048_package/KFE-048_REPRODUCE.md).
Provenance and validation: [`KFE-048_PROVENANCE.md`](KFE-048_package/KFE-048_PROVENANCE.md).
Field definitions: [`KFE-048_DATA_DICTIONARY.md`](KFE-048_package/KFE-048_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Collisional-Radiative Impurity-Radiation Modeling for a Compact Spherical-Tokamak Breeder: Closing the Core and Edge Radiated-Power Budget*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546857

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
