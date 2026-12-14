# Engineering Strategy

A reliability concept for a consumer mobile platform, built as a conversation starter: watch the whole trip from unlock to return, ship app releases behind an unlock-success guardrail, and let AI draft incidents for a person to approve.

Live at **https://projects.tanmoybh.com/engineering-strategy/** (passphrase protected).

| Group | Tab | What it shows |
| --- | --- | --- |
| Direction | One number | One North Star (frictionless trips per 10,000 searches) as a funnel, with the driver each team owns (marketing and fleet bring the searches), the lever worth the most, and where DORA speed and stability metrics show up |
| Direction | Trade-offs and RICE | An impact–effort matrix, a RICE-ranked list tied to North Star drivers, and a speed, safety and cost canvas |
| Direction | How I'd measure | The numbers each change is tied to |
| Direction | Unified platform | Products on top of shared services (identity, booking, payments, unlock, fleet data, trip events) with a select-to-highlight map, a five-step flow showing a subscription car shared into carsharing, and what is configured per market versus shared everywhere |
| Customer | Trip health | Success vs target for each step of a trip, and failed unlocks by cause |
| Customer | What users report | Six friction points from public app reviews and press, each with a hypothesis, a metric and a first move |
| Customer | Review sentiment | Sentiment of the latest 500 public reviews from each of the App Store and Google Play, with Combined, iOS and Android views and a side-by-side comparison: star distribution, half-year trend, sentiment by theme and what recent reviews complain about |
| Customer | Growth with marketing | What a campaign is worth when the app holds or strains under load, a campaign readiness calendar (working days only), lifecycle messages triggered by trip events with guardrails, the referral loop, and real store ratings by platform |
| Delivery | Guarded release | A staged rollout that halts itself when unlock success drops past the guardrail |
| Delivery | Release playbook | A Monday-to-Friday release week for iOS, Android, shared KMP code and backend; store rollout curves; feature rings with promote and kill rules |
| Operations | Region outage drill | Service tiers with RTO and RPO, and a simulated primary AWS region outage failing over to a standby region |
| Operations | AI copilot | An incident draft scored by an LLM judge and approved by a person |
| People | Team and culture | My track record (real), teams mapped to North Star drivers, a two-track career ladder, a new engineer's first 90 days, team health targets with weekends kept free, and the company's values as engineering habits |
| People | Operating model | A small rhythm of meetings on working days, each with a clear output; a RACI for the key product, engineering, ops and marketing decisions; and the triggers that grow the org |

## What is real and what is sample

**Real:** the friction themes, taken from public App Store reviews and press coverage, and the Review sentiment tab, computed on 26 Nov 2026 from the latest 500 public reviews on each of the App Store and Google Play (only aggregates and paraphrased themes are stored); the store ratings and complaint themes reused in Growth with marketing; and the hiring, promotion and attrition figures in Team and culture, from my own record. **Sample:** every metric, version, incident and score. The page is not affiliated with or endorsed by any company.

## Layout

```
public/index.html         the page (HTML, CSS and JS, no build step)
functions/_middleware.js  passphrase gate (Cloudflare Pages Function)
tests/                    tests for the gate
```

## Passphrase

The site is gated on the server by `functions/_middleware.js`. The passphrase is never in the code or the page:

- GitHub repository secret `ENGINEERING_STRATEGY_PASSPHRASE` holds it.
- The deploy workflow copies it into the Pages secret `ACCESS_PASSPHRASE`.
- A correct passphrase sets an HttpOnly cookie for 14 days. Changing the passphrase signs everyone out.

## Run locally

```bash
printf 'ACCESS_PASSPHRASE=your-passphrase\n' > .dev.vars   # git-ignored
npm test        # tests for the passphrase gate
npm run dev     # wrangler pages dev public
```

## Deploy

Pushing to `main` runs `.github/workflows/deploy-cloudflare.yml`, which tests and deploys `public/` and `functions/` to the Cloudflare Pages project `tanmoybh-engineering-strategy`. It uses:

- `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` from the `tanmoy-bh` organization secrets
- `ENGINEERING_STRATEGY_PASSPHRASE`, a repository secret you add once

The [projects hub](https://github.com/tanmoy-bh/projects) serves it at `/engineering-strategy/` by proxying to `https://tanmoybh-engineering-strategy.pages.dev`.
