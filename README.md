# TVA Labs: coherence where sync is denied or impossible

NEXTSEMI Hackathon (SEMICON Europa × TUM Venture Labs), Munich, 10 to 12 Nov 2026.
imec.ventures challenge: "Build the next timing unicorn".

## What we built
We started from a chip-scale atomic clock with an assumed short-term stability of 1e-15 at 1 s (all other specs as the Microchip SA65). We asked where that one number is mission-critical. To answer it we built an auditable simulation that converts clock noise into application metrics: radar image blur, coherent gain under sync outage, positioning error, relay detection and Doppler error. We talked to ten organisations across seven stakeholder types on the trade show floor. A major German terahertz sensing research institute confirmed the pain and signed a letter of intent with us.

The venture in three phases:
1. **Prove (2027–28):** a wire-free coherence module for sub-THz radar and 6G measurement labs, the only place the spec is mission-critical today.
2. **Deploy (2028–31):** sync-denied coherent sensing: multistatic radar that keeps coherence when its sync link is jammed.
3. **Platform (2031+):** coherent wireless infrastructure: nodes without a wire become one instrument.

One law organises everything: the stability a coherent system needs is φ / (2π · f · T). Our clock matters at high carrier frequency × long window, or whenever a sync link is denied. We say where it does not matter, too.

## Run it in 3 commands
```bash
cd 03_sim
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
PYTHON=.venv/bin/python ./run_all.sh
```
This regenerates every number and figure and runs 18 self-checks (expect `18/18 checks passed`). About 30 s. Results and figures are in `03_sim/out/`. Method, inputs (sourced / interview / assumed), validation, limits and the bug log: `03_sim/README.md`.

## What is in here
- `03_sim/`: the model and its outputs.
- `02_tech/technology_explained.md`: the technology from the ground up, for non-specialists.
- `04_validation/`: anonymised interview record, how the concept changed, and the Market Opportunity Navigator scores.

## Headline results (corrected model, 12 Nov 2026)
| Metric | This clock | Best quartz (6e-14) | Rubidium |
|---|---|---|---|
| Free-running coherence at 300 GHz, 10° | 32 s | ~1 s | < 0.1 s |
| Radar image, 300 GHz, 60 s aperture, no cable | −0.01 dB | −4.3 dB (blurred) | −18 dB |
| 16-node X-band radar, sync link cut, ≥ 90 % gain | 100 s (300 s at 99.9 % thermal) | 30 s | < 0.1 s |
| Anchor resync interval for 100 ps | 2 h | 30 min | — |
| Worst spec-consistent noise above 1 s | 22 s at 300 GHz | — | — |

Validation: generated noise matches target ADEV within ±7 % across record lengths. The model reproduces JPL's measured one-way Doppler error with a CSAC (11.5 vs 11 mm/s). Headline numbers carry P10–P90 bands. A flicker-calibration bug found on 12 Nov at 04:20 is documented and corrected.

## Team and credits
This was a team effort. TVA Labs is:
- **Emanuele Chiamulera**
- **Aleksandra Ovchinnikova**
- **Sagar Katariya**
- **Claus Schöning**

The questions the model answers, the market pivots and the interview findings came out of the whole team's work over three days on the trade show floor. Claus wrote the simulation code, working with Claude (Anthropic) as an AI coding assistant. Emanuele reviewed the model and published the team's simulation repository: https://github.com/emachiamu/simulation-nextsemi-2026. Sagar built the pitch deck. Aleksandra and Claus pitched and ran the customer conversations on the floor.

## Licence and privacy
MIT (`LICENSE`). Raw interview notes and third-party PDFs are not part of this repository. Interviewees are described by role only.
