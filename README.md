
# Zakat — Explainable Zakat Calculation Engine

![Status](https://img.shields.io/badge/Status-Hackathon_Prototype-orange)
![Tests](https://img.shields.io/badge/Tests-192_Passed-brightgreen)
![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-Backend-red)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue)

Developed during the **Foothill Sidequest Hackathon 2026** at An-Najah National University, Palestine, on December 4–5, 2026.

## Overview

Zakat is an explainable Zakat calculation module integrated into Sure, an open-source personal finance management platform.

The project connects financial data with Zakat eligibility rules, focusing on accuracy, transparency, historical financial analysis, and the Shafi'i school of Islamic jurisprudence.


## Project Screenshots

### Zakat Dashboard
![Zakat Dashboard](docs/zakat/zakat-dashboard.png)

### Asset Classification & Ownership
![Asset Classification](docs/zakat/asset-classification.png)

### Explainable Calculation Breakdown
![Calculation Breakdown](docs/zakat/zakat-breakdown.png)

### Nisab, Hawl & Final Calculation
![Nisab and Hawl](docs/zakat/nisab-hawl-calculation.png)

### Incomplete Assessment Detection
![Incomplete Assessment](docs/zakat/incomplete-assessment.png)


## Key Features

- **Zakat Calculation Engine:** Rule-based calculation of eligible wealth and estimated Zakat.
- **Dynamic Nisab:** Official reference source integration with a gold-price fallback.
- **Hijri Hawl Tracking:** Historical wealth tracking and detection of Hawl interruptions.
- **Asset Classification:** Identification of eligible, exempt, and unclassified assets.
- **Multi-Currency Support:** Currency conversion across ILS, USD, and JOD.
- **Ownership Management:** Ownership percentages and family-level data isolation.
- **Transaction Analysis:** Differentiation between internal transfers and newly acquired wealth.
- **Explainable Results:** Transparent calculation breakdowns and rule-based explanations.
- **Data Validation:** Detection of missing or unverified financial information.
- **Zakat Dashboard:** Financial summaries, assessment history, and Hawl timeline.

## Engineering Approach

Development was divided into three stages:

1. Research, requirements, architecture, database design, and security.
2. Zakat rules, calculation engine, Nisab, and Hawl services.
3. User interface, integration, and quality assurance.

## Tech Stack

- Ruby
- Ruby on Rails
- PostgreSQL
- Redis
- Docker
- HTML, CSS & JavaScript
- Git & GitHub
- Minitest

## Testing & Quality Assurance

Final targeted Zakat test suite results:

| Metric | Result |
| --- | ---: |
| Test runs | 192 |
| Assertions | 1,965 |
| Failures | 0 |
| Errors | 0 |
| Skipped tests | 0 |

Testing covered calculation accuracy, currency invariance, ownership isolation, historical balances, asset classification, and incomplete financial data.

## Demo Scenario

The following example uses synthetic test data:

| Parameter | Value |
| --- | ---: |
| Eligible wealth | 61,160 ILS |
| Synthetic Nisab | 30,600 ILS |
| Hawl duration | 355 days |
| Zakat rate | 2.5% |
| Calculated Zakat | 1,529 ILS |

## Documentation

- [Project Specification](docs/zakat/spec.md)
- [System Architecture](docs/zakat/architecture.md)
- [Database Design](docs/zakat/database_design.md)
- [Security](docs/zakat/security.md)
- [Threat Model](docs/zakat/threat_model.md)

## Development Team

- **Carmel** — Zakat Calculation Engine, business logic, testing, and dashboard integration.
- **Dana** — Backend integration, financial data extraction, and Hawl tracking.
- **Hala** — Frontend development, UI/UX, timeline, and explainable results.

## Project Status

This project is a hackathon prototype intended for research and demonstration purposes.

Production use requires further validation of religious rules, financial data sources, and calculation policies. It is not a substitute for professional financial advice or an official religious ruling.

## Attribution & License

This project extends the open-source [Sure](https://github.com/we-promise/sure) personal finance platform, which originated from [Maybe Finance](https://github.com/maybe-finance/maybe).

The Zakat module was developed as an independent team contribution during the Foothill Sidequest Hackathon.

This project is not affiliated with or endorsed by Maybe Finance, Inc.

Distributed under the [GNU Affero General Public License v3.0](LICENSE).

---

## Upstream Project — Sure

The original Sure documentation is preserved below.




[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/we-promise/sure)
[![View performance data on Skylight](https://badges.skylight.io/typical/s6PEZSKwcklL.svg)](https://oss.skylight.io/app/applications/s6PEZSKwcklL)
[![Dosu](https://raw.githubusercontent.com/dosu-ai/assets/main/dosu-badge.svg)](https://app.dosu.dev/a72bdcfd-15f5-4edc-bd85-ea0daa6c3adc/ask)
[![Pipelock Security Scan](https://github.com/we-promise/sure/actions/workflows/pipelock.yml/badge.svg)](https://github.com/we-promise/sure/actions/workflows/pipelock.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/we-promise/sure/main/docs/screenshots/dashboard-dark.webp">
  <img alt="The Sure dashboard in two columns (cashflow, net worth, spending and outflows) beside the AI assistant answering a question about savings" src="https://raw.githubusercontent.com/we-promise/sure/main/docs/screenshots/dashboard-light.webp">
</picture>

<p align="center">
  <!-- Keep these links. Translations will automatically update with the README. -->
  <a href="https://readme-i18n.com/de/we-promise/sure">Deutsch</a> | 
  <a href="https://readme-i18n.com/es/we-promise/sure">Español</a> | 
  <a href="https://readme-i18n.com/fr/we-promise/sure">Français</a> | 
  <a href="https://readme-i18n.com/ja/we-promise/sure">日本語</a> | 
  <a href="https://readme-i18n.com/ko/we-promise/sure">한국어</a> | 
  <a href="https://readme-i18n.com/pt/we-promise/sure">Português</a> | 
  <a href="https://readme-i18n.com/ru/we-promise/sure">Русский</a> | 
  <a href="https://readme-i18n.com/zh/we-promise/sure">中文</a>
</p>

# Sure: The personal finance app for everyone

<b>Get
involved: [Discord](https://discord.gg/36ZGBsxYEK) • [Website](https://sure.am) • [Issues](https://github.com/we-promise/sure/issues)</b>

> [!IMPORTANT]
> This repository is a community fork of the now-abandoned Maybe Finance project. <br />
> Learn more in their [final release](https://github.com/maybe-finance/maybe/releases/tag/v0.6.0) doc.

## Backstory

The [Maybe Finance](https://github.com/maybe-finance/maybe) (archived/abandoned repo) team spent most of 2021–2022 building a full-featured personal finance and wealth management app. It even included an “Ask an Advisor” feature that connected users with a real CFP/CFA — all included with your subscription.

The business end of things didn't work out, and so they stopped developing the app in mid-2023.

After spending nearly $1 million on development (employees, contractors, data providers, infra, etc.), the team open-sourced the app. Their goal was to let users self-host it for free — and eventually launch a hosted version for a small fee.

They actually did launch that hosted version … briefly.

That also didn’t work out — at least not as a sustainable B2C business — so now here we are: hosting a community-maintained fork to keep the codebase alive and see where this can go next.

Join us!

## Hosting Sure

Sure is a fully working personal finance app that can be [self hosted with Docker](docs/hosting/docker.md).
Sure can be accessed from a browser, the macOS desktop app, the mobile app, API
clients, and LLM agents. See [Sure Clients](docs/clients.md) for an overview.

## Forking and Attribution

This repo is a community fork of the archived Maybe Finance repo.
You’re free to fork it under the AGPLv3 license — but we’d love it if you stuck around and contributed here instead.

To stay compliant and avoid trademark issues:

- Be sure to include the original [AGPLv3 license](https://github.com/maybe-finance/maybe/blob/main/LICENSE) and clearly state in your README that your fork is based on Maybe Finance but is **not affiliated with or endorsed by** Maybe Finance Inc.
- "Maybe" is a trademark of Maybe Finance Inc. and therefore, use of it is NOT allowed in forked repositories (or the logo)

## Performance Issues

With data-heavy apps, inevitably, there are performance issues. We've set up a public dashboard showing the problematic requests seen on the demo site, along with the stacktraces to help debug them.

[https://www.skylight.io/app/applications/s6PEZSKwcklL/recent/6h/endpoints](https://oss.skylight.io/app/applications/s6PEZSKwcklL/recent/6h/endpoints)

Any contributions that help improve performance are very much welcome.

## Local Development Setup

**If you are trying to _self-host_ the app, [read this guide to get started](docs/hosting/docker.md).**

The instructions below are for developers to get started with contributing to the app.

### Requirements

- See `.ruby-version` file for required Ruby version
- PostgreSQL >9.3 (latest stable version recommended)
- Redis > 5.4 (latest stable version recommended)

### Getting Started
```sh
cd sure
cp .env.local.example .env.local
bin/setup
bin/dev

# Optionally, load demo data
rake demo_data:default
```

Visit http://localhost:3000 to view the app.

If you loaded the optional demo data, log in with these credentials:

- Email: `user@example.com`
- Password: `Password1!`

For further instructions, see guides below.

### Setup Guides

- [Mac dev setup](https://github.com/we-promise/sure/wiki/Mac-Dev-Setup-Guide)
- [Linux dev setup](https://github.com/we-promise/sure/wiki/Linux-Dev-Setup-Guide)
- [Windows dev setup](https://github.com/we-promise/sure/wiki/Windows-Dev-Setup-Guide)
- Dev containers - visit [this guide](https://code.visualstudio.com/docs/devcontainers/containers)

### One-click Install

Render expects each button target branch to have a `render.yaml` at the repository root. The branch-ready Blueprint files live in `branches/<branch-name>/render.yaml` in a separate repo and can be copied to each corresponding branch root.

| Option | What it deploys | `latest` | `stable` |
| --- | --- | --- | --- |
| **Sure - No AI** | Sure web, Sidekiq worker, Render Postgres, and Render Key Value. AI tokens are intentionally blank. | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-no-ai-latest) | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-no-ai) |
| **Sure - Simple AI** | Sure with OpenAI-backed AI settings, pgvector-ready Postgres, Sidekiq, and Render Key Value. Render prompts for the OpenAI token. | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-simple-ai-latest) | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-simple-ai) |
| **Sure - External AI** | Sure with external assistant settings plus AlphaClaw, which manages the OpenClaw gateway on Render. | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-external-ai-latest) | [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/we-promise/sure-render-templates/tree/sure-external-ai) |

[![Run on PikaPods](https://www.pikapods.com/static/run-button.svg)](https://www.pikapods.com/pods?run=sure)

[![Deploy on Hostim](https://hostim.dev/img/deploy-button.svg)](https://console.hostim.dev/dashboard?preview=1&modal=1&template=sure)

## License and Trademarks

Maybe and Sure are both distributed under
an [AGPLv3 license](https://github.com/we-promise/sure/blob/main/LICENSE).
- "Maybe" is a trademark of Maybe Finance, Inc.
- "Sure" is not, and refers to this community fork.
