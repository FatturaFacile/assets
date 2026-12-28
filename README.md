# FatturaFacile Assets

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Overview

This repository is the central brand and media kit for the [FatturaFacile](https://github.com/FatturaFacile) open-source ERP. It provides the project's logos, favicons and app icons, approved fonts, brand color references, and presentation materials for use across FatturaFacile repositories and community content.

It contains static assets only; it has no application runtime, API, database, or software build.

## Key Features

- Provides FatturaFacile logos in SVG, PNG, PDF, Adobe Illustrator, Adobe Photoshop, and VectorCraft formats.
- Provides SVG, PNG, ICO, and PSD favicon and app-icon assets, including a ready-made web favicon set.
- Includes static and variable TTF versions of Inter and Merriweather, with SIL Open Font License 1.1 files.
- Documents the approved brand colors and font usage for presentations and web projects.
- Includes the `FatturaFacile - Il progetto e come contribuire` presentation in both PPTX and PDF formats.
- Supplies SonarQube and Qodana configuration for repository analysis.

## Architecture & Tech Stack

This is a file-based asset repository with no application framework or source-code dependency tree.

- **Content formats:** SVG, PNG, ICO, PSD, PDF, AI, VectorCraft, TTF, PPTX, and Markdown.
- **Fonts:** Inter and Merriweather, distributed as static TTF files and variable font files.
- **Static analysis:** SonarQube configured through `sonar-project.properties` and the GitHub Actions workflow.
- **IDE analysis configuration:** Qodana Starter profile in `qodana.yaml`.
- **Automation:** GitHub Actions for SonarQube scanning and Telegram repository notifications.
- **Branch model:** `dev` is the default branch. Pull requests target `dev`; `main` is used as the CI push branch.

## Prerequisites

- Git for cloning and contributing.
- No SDK, package manager, database, environment variables, or local runtime is required to use the assets.
- PowerPoint is only needed to edit or present `docs/FatturaFacile - Il progetto e come contribuire/FatturaFacile - Il progetto e come contribuire.pptx`. Install the static TTF files in `branding/fonts/` before opening it.
- SonarQube CI configuration requires the `SONAR_TOKEN` repository secret. This is needed only by the hosted SonarQube workflow.

## Getting Started

1. Clone the repository on the `dev` branch:

   ```bash
   git clone --branch dev https://github.com/FatturaFacile/assets.git
   cd assets
   ```

2. Browse the assets in `branding/` or the project presentation in `docs/`.

3. No dependency installation or environment configuration is required. The repository does not include `.env` files or configuration templates.

4. To use an asset from another FatturaFacile repository, link its raw `dev`-branch URL:

   ```markdown
   <img src="https://raw.githubusercontent.com/FatturaFacile/assets/dev/branding/logos/fattura_facile_logo_trasparente.svg" alt="FatturaFacile logo" width="220" />
   ```

   Prefer SVG for web use and keep the original proportions and colors. Do not use the brand marks to suggest an official endorsement of an unrelated product.

### Brand Colors

| Name | Hex | Use |
| :--- | :--- | :--- |
| Primary Navy | `#0F172A` | Backgrounds, primary text, contrast |
| Accent Emerald | `#10B981` | Buttons, highlights, badges |
| Surface Gray | `#F8FAFC` | Light backgrounds, cards |
| Slate Gray | `#64748B` | Secondary text, borders, placeholders |

### Fonts

The presentation uses **Inter** for body text and **Merriweather** for titles. Both are distributed under the [SIL Open Font License 1.1](https://openfontlicense.org/); the license text is in `branding/fonts/<font>/OFL.txt`.

The static TTF files should be installed for local presentation rendering. The variable TTF files are intended for web use and custom weight generation.

## Testing & CI

There is no test suite and no application build or lint command. Qodana static-analysis configuration is stored in `qodana.yaml`, and SonarQube properties are stored in `sonar-project.properties`.

Existing GitHub Actions workflows:

- `.github/workflows/build.yml` runs the SonarQube scan on pull requests and pushes to `main`, using `SONAR_TOKEN`.
- `.github/workflows/telegram.yml` sends repository activity notifications for pushes to `main`, pull requests, and issues.
- Dependabot checks GitHub Actions dependencies weekly and groups updates in a pull request.

Pull requests require approval from the code owners listed in `.github/CODEOWNERS`.

## Project Structure

```text
assets/
├── branding/
│   ├── logos/        # Logos and editable or exportable source formats
│   ├── icons/        # Favicons and app icons
│   └── fonts/        # Inter and Merriweather fonts and their licenses
├── docs/             # Project presentation in PPTX and PDF formats
├── .github/
│   ├── workflows/    # SonarQube and Telegram notification automation
│   ├── CODEOWNERS    # Required pull-request approvers
│   └── dependabot.yml
├── qodana.yaml       # Qodana Starter analysis profile
├── sonar-project.properties
└── LICENSE
```

## Related repositories

| Repository | Role |
| :--- | :--- |
| [`FatturaFacile`](https://github.com/FatturaFacile/FatturaFacile) | Organization overview and repository map |
| [`website`](https://github.com/FatturaFacile/website) | Public website, [fatturafacile.eu](https://fatturafacile.eu) |
| [`web-api`](https://github.com/FatturaFacile/web-api) | Backend API |
| [`web-frontend`](https://github.com/FatturaFacile/web-frontend) | Web ERP client |

## Documentation

The project wiki is at [FatturaFacile/FatturaFacile wiki](https://github.com/FatturaFacile/FatturaFacile/wiki).

## License & Contributing

This repository is released under the [MIT License](LICENSE). The bundled fonts retain their SIL Open Font License 1.1; see `branding/fonts/inter/OFL.txt` and `branding/fonts/merriweather/OFL.txt`.

No `CONTRIBUTING.md` file is currently present. Open pull requests against `dev`; the approved code owners must review changes, as defined in [.github/CODEOWNERS](.github/CODEOWNERS).
