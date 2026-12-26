# LabReady — No Evidence, No Claim

Evidence-linked self-checks for lab reports. Check your report before your teacher does: every fix points back to your own words, or to the exact place where evidence is missing.

- Live: https://labready.amplify.app
- Category: Social Good · Built for AWS Amplify Your Ideas (`#AWSAmplifyCompetition`)

## What it checks

- **Structure** — required sections per template (IoT/Electronics, Physics, Chemistry, General), in English or Chinese
- **Traceability** — every number in the conclusion must be traceable to earlier data (`3` and `3.0` count as the same value)
- **Units** — voltage/current/resistance/temperature unit mismatches, numbers without units
- **Analysis** — error analysis / uncertainty presence
- **Data** — table or figure referenced, repeated measurements or averaging stated
- **Claims** — unsupported adjectives ("worked well", "perfect") without measured evidence
- **Safety** — hazards and protective equipment for chemistry labs

Each issue carries a level (must / should / polish), a category score, the exact evidence quote, and a concrete fix. Clicking an issue highlights the evidence in your text.

## Features

Four templates · four synthetic samples (good / mid / weak / 中文） · import or drag-and-drop `.txt` / `.md` · local autosave · issue filters · category score bars · export fix list as Markdown · copy fixes · print / PDF · fully responsive.

## Privacy & honesty

Deterministic rules, runs entirely in the browser, no API key, no upload, synthetic samples only. Readiness measures evidence completeness — it is **not** a predicted grade, and LabReady does not write your report for you.

## Run locally

Open `index.html`, or `python3 -m http.server` and visit localhost.

Tests: `node test.js` — 22/22 PASS (ordering, traceability, unit rules, templates, XSS escaping, determinism).

## Deploy on AWS Amplify

Static site, no build command, output root. `amplify.yml` included. Connect this repo in Amplify Hosting and deploy.

## License

MIT
