# ⚙️ DHIS2 Smart Configurator

> **Configure DHIS2 without technical expertise** — A user-friendly application that transforms the complexity of DHIS2 metadata management into an intuitive interface designed for public health experts.

**Developed by [TBA_DigiLum](https://www.tba-digilum.com)**

[![DHIS2](https://img.shields.io/badge/DHIS2-2.38+-blue?logo=dhis2)](https://dhis2.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://reactjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🌍 Why DHIS2 Smart Configurator?

Setting up DHIS2 — creating data elements, indicators, tracker programs, or datasets — requires deep technical knowledge that most public health professionals don't have. This application bridges that gap by providing:

- **Guided wizards** instead of raw technical forms
- **Plain language** labels instead of DHIS2 jargon
- **Visual builders** for programs and formulas
- **Bulk import** via Excel/CSV templates
- A **complete DHIS2 function library** (50+ functions, categorized)

---

## ✨ Modules

### 🧩 1. Smart-Elements
Create and manage **data elements** without knowing valueType, aggregationType, or domainType.

- 5-step wizard: *What do you want to measure? → Name → Categories → Domain → Review*
- Auto-configuration of technical fields based on purpose (count, measure, text, yes/no)
- **Bulk import via Excel/CSV** with template download, row-by-row validation, and progress tracking
- Searchable list of existing data elements with pagination

### 🔢 2. Formula-Translator
Build **indicator formulas** by selecting data by name — no UID hunting required.

- Visual formula builder: `[Malaria Cases] ÷ [Population] × 100`
- Real-time translation to DHIS2 expressions: `#{abc123} / #{def456} * 100`
- **Complete DHIS2 function library** (50+ functions in 9 categories):
  - 📐 Mathematics (`abs`, `ceil`, `floor`, `sqrt`, `log`, `modulus`...)
  - 🔀 Logic & Conditions (`if`, `isNull`, `firstNonNull`, `greatest`, `least`...)
  - 📅 Dates & Durations (`d2:daysBetween`, `monthsBetween`, `yearsBetween`...)
  - 🔢 Event counting (`d2:count`, `countIfValue`, `countIfCondition`...)
  - 📊 Statistics & Z-Scores (`zScoreWFA`, `zScoreHFA`, `zScoreWFH`, `oizp`...)
  - 📝 Text manipulation (`d2:left`, `right`, `split`, `concatenate`...)
  - ⚙️ System variables (`V{event_count}`, `V{current_date}`, `V{enrollment_date}`...)
  - 📆 Periods & Offsets (`periodOffset(-1)`, `V{analytics_period_start}`...)
  - 🏥 Organisation units (`d2:inOrgUnitGroup`, `OUG{uid}`...)
- Formula validation (balanced parentheses, consecutive operators, missing UIDs)

### 🗺️ 3. Tracker Builder
Design **tracker programs** (individual patient follow-up) with a visual journey canvas.

- Linear vertical flow: *Enrollment → Stage 1 → Stage 2 → Exit*
- Add/remove/reorder stages with up/down arrows
- Stage editor: add data elements from library, mark as repeatable
- Auto-generated UIDs for all objects
- Submits Program + ProgramStages to DHIS2 API in one click

### 📋 4. DataSets
Create **data collection forms** with a section-based designer.

- Section canvas with Add/Remove/Rename
- Live element picker from the full data element library
- Period type selector (Daily → Yearly)
- Organisation unit assignment
- Submits DataSet + Sections to DHIS2 API

### ⚡ 5. Events
Create **event programs** (single-stage, no registration) ultra-fast.

- Single-form creator: name, date label, data elements
- Native **GPS capture** toggle (`featureType: POINT`)
- Organisation unit assignment
- Submits Program + ProgramStage to DHIS2 API

---

## 🖥️ Screenshots

> _Screenshots will be added in the next release._

---

## 🚀 Installation on DHIS2

### Option A — Install the pre-built ZIP (recommended)

1. Download the latest release: [`dhis2-smart-configurator-1.0.0.zip`](../../releases/latest)
2. Go to your DHIS2 instance → **App Management**
3. Click **Upload App** and select the ZIP file
4. The app appears in your DHIS2 menu immediately

**Minimum DHIS2 version:** 2.38

### Option B — Build from source

```bash
git clone https://github.com/YOUR_ORG/dhis2-smart-configurator.git
cd dhis2-smart-configurator
npm install
npm run build
# ZIP is generated in build/bundle/
```

> **Windows users:** Run this before `npm run build`:
> ```bash
> cp -r node_modules/@dhis2/app-shell/ .d2/shell/
> ```

---

## 🛠️ Development Setup

### Prerequisites

| Tool | Version |
|------|---------|
| Node.js | ≥ 18 |
| npm | ≥ 9 |
| DHIS2 instance | ≥ 2.38 (use [play.dhis2.org](https://play.dhis2.org) for testing) |

### Getting started

```bash
# Clone the repository
git clone https://github.com/YOUR_ORG/dhis2-smart-configurator.git
cd dhis2-smart-configurator

# Install dependencies
npm install

# Start the development server
npm start
# → App runs on http://localhost:3000
# → Enter your DHIS2 instance URL when prompted
```

### Project structure

```
src/
├── App.tsx                          # Root component (HashRouter + routes)
├── types/dhis2.types.ts             # TypeScript interfaces for all DHIS2 objects
├── hooks/                           # Data fetching hooks (useDataQuery)
│   ├── useDataElements.ts
│   ├── useIndicators.ts
│   ├── useOrgUnits.ts
│   ├── usePrograms.ts
│   ├── useDataSets.ts
│   └── useCategories.ts
├── services/dhis2Api.ts             # Mutation hooks (create/update/delete)
├── utils/
│   ├── dhis2Helpers.ts              # UID generator, formatters, CSV parser
│   └── formulaTranslator.ts        # Block → DHIS2 expression + full function library
├── components/
│   ├── Layout/                      # AppLayout, Sidebar
│   └── Shared/                      # OrgUnitPicker, SearchableSelect, WizardStep
└── modules/
    ├── Dashboard.tsx
    ├── smart-elements/              # Wizard, List, TemplateManager (bulk import)
    ├── formula-translator/          # Builder, FunctionPicker (9 categories)
    ├── tracker-builder/             # JourneyCanvas, StageEditor
    ├── datasets/                    # DataSetDesigner, SectionEditor, ElementPicker
    └── events/                      # EventFormCreator, GeoSettings
```

### Available scripts

```bash
npm start        # Start dev server
npm run build    # Production build → build/bundle/*.zip
npm test         # Run tests
npm run lint     # Lint source code
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Ways to contribute

- 🐛 **Report bugs** — [Open an issue](../../issues/new?template=bug_report.md)
- 💡 **Suggest features** — [Open a feature request](../../issues/new?template=feature_request.md)
- 🔧 **Submit a PR** — Fix bugs or implement features
- 🌐 **Add translations** — Help translate to more languages
- 📖 **Improve docs** — Clarify setup, add screenshots, write guides

### Development workflow

```bash
# 1. Fork the repository on GitHub
# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/dhis2-smart-configurator.git

# 3. Create a feature branch
git checkout -b feature/my-new-feature

# 4. Make your changes, then commit
git add .
git commit -m "feat: add my new feature"

# 5. Push and open a Pull Request
git push origin feature/my-new-feature
```

### Commit message convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Usage |
|--------|-------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `refactor:` | Code refactoring |
| `test:` | Tests |
| `chore:` | Build, CI, config |

### Ideas for contributions

- [ ] Add **Program Rules** builder (if/then rules in plain language)
- [ ] Add **Tracked Entity Attributes** management to Tracker Builder
- [ ] Add **PDF export** for DataSet collection guides
- [ ] Add **dark mode**
- [ ] Add **more languages** (Arabic, Portuguese, Swahili...)
- [ ] Add **duplicate detection** before creating data elements
- [ ] Add **import from FHIR** (HL7 profiles → DHIS2 metadata)
- [ ] Add **unit tests** for formula translator logic
- [ ] Add **offline support** (PWA)

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 + TypeScript 5 |
| DHIS2 Integration | `@dhis2/app-runtime` (useDataQuery, useDataMutation) |
| UI Components | `@dhis2/ui` + custom inline styles |
| Routing | `react-router-dom` v6 (HashRouter) |
| Drag & Drop | `@dnd-kit/core` |
| PDF Export | `jspdf` + `jspdf-autotable` |
| Build Tool | `@dhis2/cli-app-scripts` (Vite under the hood) |
| UID Generation | Client-side (11-char alphanumeric) |

---

## 🔌 DHIS2 API Endpoints Used

| Endpoint | Usage |
|----------|-------|
| `GET /api/dataElements` | List and search data elements |
| `POST /api/dataElements` | Create a data element |
| `GET /api/indicators` | List indicators |
| `POST /api/indicators` | Create an indicator |
| `GET /api/programs` | List Tracker/Event programs |
| `POST /api/programs` | Create a program |
| `POST /api/programStages` | Create a program stage |
| `GET /api/dataSets` | List datasets |
| `POST /api/dataSets` | Create a dataset |
| `GET /api/organisationUnits` | Organisation unit tree |
| `GET /api/categoryCombos` | Category combinations |
| `GET /api/indicatorTypes` | Indicator types |

---

## 📋 DHIS2 Compatibility

| DHIS2 Version | Status |
|---------------|--------|
| 2.42.x | ✅ Tested |
| 2.41.x | ✅ Should work |
| 2.40.x | ✅ Should work |
| 2.39.x | ⚠️ Not tested |
| < 2.38 | ❌ Not supported |

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, and distribute this application, including for commercial purposes, as long as you include the original copyright notice.

---

## 👥 Authors & Acknowledgments

**Developed by [TBA_DigiLum](https://www.tba-digilum.com)**

Special thanks to:
- The [DHIS2 community](https://community.dhis2.org) for the excellent documentation and open-source tools
- All public health professionals who inspired this project with their daily challenges

---

<div align="center">

**Made with ❤️ for the global public health community**

[Report a Bug](../../issues) · [Request a Feature](../../issues) · [DHIS2 Community](https://community.dhis2.org)

</div>
