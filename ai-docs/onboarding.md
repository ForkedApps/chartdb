# ChartDB - Junior Developer Onboarding Guide

Welcome to ChartDB! This document will help you get up to speed with our technology stack, development workflow, and deployment process.

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Product Usage - AI Features](#product-usage---ai-features)
3. [Product Usage - Data Storage & Flow](#product-usage---data-storage--flow)
4. [Building the Application](#building-the-application)
5. [Running Locally](#running-locally)
6. [Hosting & Deployment](#hosting--deployment)
7. [Project Structure](#project-structure)
8. [Quick Reference](#quick-reference)

---

## Technology Stack

### Frontend Framework & Build Tools

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.3.1 | Primary UI framework |
| TypeScript | 5.2.2 | Static type checking (strict mode enabled) |
| Vite | 5.3.4 | Fast build tool and dev server with HMR |
| React Router DOM | 7.1.1 | Client-side routing |

### UI & Styling

| Technology | Purpose |
|------------|---------|
| Tailwind CSS | Utility-first CSS framework |
| shadcn/ui | Pre-built, accessible UI components |
| Radix UI | Accessible component primitives |
| Lucide React | Icon library |
| Motion | Animation library |

### Visualization & Graphics

| Technology | Purpose |
|------------|---------|
| @xyflow/react | Diagram/graph library for node visualization |
| HTML to Image | Converting diagrams to PNG/SVG |
| Monaco Editor | Code editor (VS Code's editor) |

### State Management & Data

| Technology | Purpose |
|------------|---------|
| React Context API | Global state management |
| Dexie | IndexedDB wrapper for local data persistence |
| Zod | Schema validation and TypeScript type inference |

### Database & SQL Support

| Technology | Purpose |
|------------|---------|
| @dbml/core | DBML (Database Markup Language) parsing |
| Node SQL Parser | SQL parsing and generation |

**Supported Databases:** PostgreSQL, MySQL, SQL Server, MariaDB, SQLite, CockroachDB, ClickHouse

### AI Integration

| Technology | Purpose |
|------------|---------|
| Vercel AI SDK | AI framework integration |
| @ai-sdk/openai | OpenAI API integration |

### Internationalization

| Technology | Purpose |
|------------|---------|
| i18next | Multi-language support (24+ languages) |
| react-i18next | React bindings for i18next |

### Testing & Quality

| Technology | Purpose |
|------------|---------|
| Vitest | Unit test framework |
| Testing Library | React component testing |
| ESLint | Code linting |
| Prettier | Code formatting |
| Husky | Git hooks for pre-commit checks |

---

## Product Usage - AI Features

### What is the AI/LLM Used For?

ChartDB integrates with OpenAI (or custom LLM servers) for a specific purpose: **SQL dialect conversion**. The AI acts as a translator that converts SQL scripts between different database formats.

### How It Works

1. **Design Your Diagram** - Create your database schema in ChartDB using any supported database type (e.g., PostgreSQL)
2. **Export to Same Type** - If you export to the same database type, ChartDB generates SQL directly using code - no AI involved
3. **Export to Different Type** - If you export to a *different* database type (e.g., PostgreSQL → MySQL), the AI transforms the SQL to use the correct syntax for the target database

### Why Use AI for This?

SQL dialects have many subtle differences that are difficult to handle with manual conversion rules:

| Feature | PostgreSQL | MySQL | SQL Server | SQLite |
|---------|------------|-------|------------|--------|
| Auto-increment | `SERIAL` | `AUTO_INCREMENT` | `IDENTITY(1,1)` | `AUTOINCREMENT` |
| Boolean type | `BOOLEAN` | `TINYINT(1)` | `BIT` | `INTEGER` |
| String concat | `\|\|` | `CONCAT()` | `+` | `\|\|` |
| If not exists | Supported | Partial | Not supported | Supported |

The LLM handles these nuances intelligently, including:
- Data type mappings between dialects
- Sequence vs auto-increment conversion
- Index creation syntax differences
- Reserved keyword escaping (different quote styles per database)
- Constraint syntax variations (e.g., SQLite's limited `ALTER TABLE`)

### Configuration Options

You need **one** of the following configurations:

**Option 1: OpenAI API Key**
```env
VITE_OPENAI_API_KEY=your-openai-api-key
```
Uses OpenAI's API with `gpt-4o-mini` as the default model.

**Option 2: Custom LLM Server**
```env
VITE_OPENAI_API_ENDPOINT=http://localhost:8000/v1
VITE_LLM_MODEL_NAME=Qwen/Qwen2.5-32B-Instruct-AWQ
```
Use with self-hosted models via vLLM, Ollama, or any OpenAI-compatible API.

### When AI is NOT Required

The AI feature is **completely optional**. You don't need an API key if:
- You only export to the same database type as your diagram
- You only use DBML or JSON export formats
- You only use the visual diagram editor without SQL export

### Code Reference

The AI integration is implemented in:
- `src/lib/data/sql-export/export-sql-script.ts` - Main export logic and LLM prompts
- `src/lib/env.ts` - Environment variable configuration

The `exportSQL` function (line 685) checks if the target database differs from the source. If they match, it returns the generated SQL directly. If they differ, it sends the SQL to the LLM for dialect conversion.

---

## Product Usage - Data Storage & Flow

### Where is Data Stored?

ChartDB is a **fully client-side application**. All diagram data is stored locally in your browser using **IndexedDB** (via the Dexie library). There is no backend server - everything runs in the browser.

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Your Browser                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Editor    │───▶│  IndexedDB  │◀───│  Open Diagram   │  │
│  │  (Canvas)   │    │   (Dexie)   │    │     Dialog      │  │
│  └─────────────┘    └──────┬──────┘    └─────────────────┘  │
│                            │                                 │
└────────────────────────────┼─────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                              ▼
      ┌──────────────┐              ┌──────────────┐
      │ Export JSON  │              │ Import JSON  │
      │  (download)  │              │  (upload)    │
      └──────────────┘              └──────────────┘
```

### How Each Action Works

| Action | What Happens |
|--------|--------------|
| **Edit diagram** | Changes auto-save to IndexedDB immediately |
| **Close browser** | Data persists in IndexedDB - still there when you return |
| **Export diagram** | Downloads a `.json` file to your computer |
| **Import diagram** | Reads `.json` file, creates NEW diagram in IndexedDB |
| **Open existing** | Lists all diagrams from IndexedDB, loads selected one |

### Key Behaviors

1. **Auto-persistence** - Every change (move table, add field, rename column, etc.) saves immediately to IndexedDB. There is no "Save" button - your work is always saved.

2. **Export creates a snapshot** - When you export, it downloads `ChartDB(name).json` to your downloads folder. This is a backup/sharing mechanism, not the primary storage.

3. **Import creates a copy** - Importing a JSON file creates a **new** diagram with a new ID. It does not overwrite existing diagrams.

4. **Browser-specific storage** - Since data lives in IndexedDB, your diagrams are tied to that specific browser. Different browser or device = different diagrams (unless you export/import).

5. **No file watching** - ChartDB does not monitor external files. If you edit an exported JSON file manually, you need to re-import it to see changes.

### What Gets Stored

The IndexedDB database (`ChartDB`) contains these tables:

| Table | Contents |
|-------|----------|
| `diagrams` | Diagram metadata (name, database type, timestamps) |
| `db_tables` | Table definitions (fields, indexes, positions) |
| `db_relationships` | Foreign key relationships between tables |
| `db_dependencies` | View dependencies |
| `db_custom_types` | Custom types (enums, composites) |
| `areas` | Visual grouping areas on the canvas |
| `notes` | Sticky notes on the canvas |
| `config` | App configuration (default diagram ID) |
| `diagram_filters` | Filter settings per diagram |

### Clearing Data

To reset all ChartDB data:
1. Open browser DevTools (F12)
2. Go to Application > Storage > IndexedDB
3. Delete the `ChartDB` database

Or clear all site data in browser settings.

### Code References

| Purpose | File |
|---------|------|
| Storage layer | `src/context/storage-context/storage-provider.tsx` |
| Storage hook | `src/hooks/use-storage.ts` |
| Export to file | `src/hooks/use-export-diagram.tsx` |
| Import from file | `src/dialogs/import-diagram-dialog/import-diagram-dialog.tsx` |
| JSON conversion | `src/lib/export-import-utils.ts` |
| Open diagram dialog | `src/dialogs/open-diagram-dialog/open-diagram-dialog.tsx` |

---

## Building the Application

### Available Commands

All commands are run from the project root:

```bash
# Development
npm run dev           # Start development server with hot reload
npm run preview       # Preview production build locally

# Building
npm run build         # Full build: lint + type check + bundle

# Code Quality
npm run lint          # Run ESLint (must pass with 0 warnings)
npm run lint:fix      # Auto-fix linting issues

# Testing
npm run test          # Run tests in watch mode
npm run test:ci       # CI test run (verbose, fails fast)
npm run test:ui       # Open interactive test UI
npm run test:coverage # Generate coverage reports
```

### Build Process Details

**Development Build (`npm run dev`):**
- Vite dev server with Hot Module Replacement (HMR)
- TypeScript checking disabled for faster iteration
- Access at http://localhost:5173

**Production Build (`npm run build`):**
1. **Lint Check** - ESLint must pass with 0 warnings
2. **Type Check** - Full TypeScript compilation verification
3. **Bundle** - Rollup-based bundling with optimizations

**Build Output:**
- Location: `/dist` directory
- Bundle analysis: `/stats/stats.html`

---

## Running Locally

### Prerequisites

- **Node.js**: v22.18.0 (check `.nvmrc`)
- **npm**: v10.x or compatible

If using nvm:
```bash
nvm use
```

### Setup Steps

```bash
# 1. Clone the repository
git clone https://github.com/chartdb/chartdb.git
cd chartdb

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# Navigate to http://localhost:5173
```

### Environment Variables (Optional)

Create a `.env` file in the project root for optional configuration:

```env
# OpenAI API key for AI features
VITE_OPENAI_API_KEY=your-api-key

# Custom LLM endpoint (e.g., for self-hosted models)
VITE_OPENAI_API_ENDPOINT=http://localhost:8000/v1

# Custom model name
VITE_LLM_MODEL_NAME=Qwen/Qwen2.5-32B-Instruct-AWQ

# Hide cloud product links (for self-hosted)
VITE_HIDE_CHARTDB_CLOUD=true

# Disable analytics
VITE_DISABLE_ANALYTICS=true
```

### Development Tips

1. **Install IDE Extensions:**
   - ESLint extension for real-time linting feedback
   - Tailwind CSS IntelliSense for class autocompletion
   - Prettier for consistent formatting

2. **Pre-commit Hooks:**
   - Husky runs ESLint before each commit
   - Fix issues with `npm run lint:fix`

3. **TypeScript:**
   - Strict mode is enabled - fix all type errors before building
   - Use Zod schemas in `src/lib/domain/` for runtime validation

4. **Local Storage:**
   - Diagrams are persisted in IndexedDB via Dexie
   - Clear browser storage to reset local data

5. **Component Library:**
   - Check `src/components/ui/` for available shadcn/ui components
   - Use existing components before creating new ones

---

## Hosting & Deployment

### Docker Deployment (Recommended)

ChartDB uses a multi-stage Docker build with Nginx for production serving.

**Basic Docker Build & Run:**

```bash
# Build the image
docker build -t chartdb .

# Run the container
docker run -p 8080:80 chartdb

# Access at http://localhost:8080
```

**With OpenAI API Key:**

```bash
docker run -e OPENAI_API_KEY=your-key -p 8080:80 chartdb
```

**With Custom LLM Server:**

```bash
# Build with custom endpoint
docker build \
  --build-arg VITE_OPENAI_API_ENDPOINT=http://localhost:8000/v1 \
  --build-arg VITE_LLM_MODEL_NAME=Qwen/Qwen2.5-32B-Instruct-AWQ \
  -t chartdb .

# Run with runtime configuration
docker run \
  -e OPENAI_API_ENDPOINT=http://localhost:8000/v1 \
  -e LLM_MODEL_NAME=Qwen/Qwen2.5-32B-Instruct-AWQ \
  -p 8080:80 chartdb
```

**Using Pre-built Image:**

```bash
docker run -e OPENAI_API_KEY=your-key -p 8080:80 ghcr.io/chartdb/chartdb:latest
```

### Docker Environment Variables

**Build-time (--build-arg):**
- `VITE_OPENAI_API_KEY` - OpenAI API key
- `VITE_OPENAI_API_ENDPOINT` - Custom LLM endpoint
- `VITE_LLM_MODEL_NAME` - Custom model name
- `VITE_HIDE_CHARTDB_CLOUD` - Hide cloud product links
- `VITE_DISABLE_ANALYTICS` - Disable analytics

**Runtime (-e):**
- `OPENAI_API_KEY` - OpenAI API key
- `OPENAI_API_ENDPOINT` - Custom LLM endpoint
- `LLM_MODEL_NAME` - Custom model name
- `HIDE_CHARTDB_CLOUD` - Hide cloud product links
- `DISABLE_ANALYTICS` - Disable analytics

### CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yaml` | Pull Requests | Lint, build, and test |
| `release.yaml` | Push to main | Create releases via release-please |
| `publish.yaml` | Version tags (v*) | Build and publish Docker images |
| `cla.yaml` | PRs | Contributor License Agreement check |

**CI Pipeline Steps:**
1. Checkout code
2. Setup Node.js 22.x
3. Install dependencies (`npm ci`)
4. Lint (`npm run lint`)
5. Build (`npm run build`)
6. Test (`npm run test:ci`)

### Alternative Hosting Options

**Static Hosting (Vercel, Netlify, etc.):**

Since ChartDB is a static SPA, you can deploy to any static hosting:

```bash
# Build the application
npm run build

# Upload contents of /dist to your hosting provider
```

Configure your hosting to:
- Serve `index.html` for all routes (SPA fallback)
- Set appropriate cache headers for hashed assets

---

## Project Structure

```
chartdb/
├── src/
│   ├── main.tsx              # App entry point
│   ├── app.tsx               # Root component with providers
│   ├── router.tsx            # Route definitions
│   │
│   ├── pages/                # Page components (route-level)
│   │   ├── editor-page/      # Main diagram editor
│   │   ├── examples-page/    # Example templates
│   │   └── ...
│   │
│   ├── components/           # Reusable UI components
│   │   ├── ui/               # shadcn/ui base components
│   │   └── ...               # Feature-specific components
│   │
│   ├── context/              # React Context providers
│   │   ├── chartdb-context/  # Main diagram state
│   │   ├── canvas-context/   # Canvas/viewport state
│   │   ├── history-context/  # Undo/redo
│   │   └── ...
│   │
│   ├── dialogs/              # Modal dialog components
│   │   ├── export-sql-dialog/
│   │   ├── import-database-dialog/
│   │   └── ...
│   │
│   ├── hooks/                # Custom React hooks
│   │   ├── use-chartdb.ts    # Access diagram state
│   │   ├── use-canvas.ts     # Access canvas state
│   │   └── ...
│   │
│   ├── lib/                  # Core logic and utilities
│   │   ├── domain/           # Data models (Zod schemas)
│   │   ├── dbml/             # DBML import/export
│   │   ├── data/             # Static data
│   │   └── utils/            # Utility functions
│   │
│   ├── i18n/                 # Internationalization
│   │   └── locales/          # Translation files
│   │
│   └── templates-data/       # Database schema templates
│
├── public/                   # Static assets
├── .github/workflows/        # CI/CD configuration
├── Dockerfile                # Docker image definition
├── default.conf.template     # Nginx configuration
└── [config files]            # Various configuration
```

### Key Architecture Patterns

1. **State Management:** React Context for global state, accessed via custom hooks
2. **Components:** shadcn/ui for base components, feature components in dedicated folders
3. **Data Models:** Zod schemas for validation, TypeScript types derived from schemas
4. **Testing:** Tests colocated with code in `__tests__` directories

---

## Quick Reference

### Common Tasks

| Task | File/Location |
|------|---------------|
| Add npm script | `package.json` |
| Add UI component | `src/components/` |
| Add page | `src/pages/` + update `src/router.tsx` |
| Add dialog | `src/dialogs/` |
| Create context | `src/context/` |
| Add hook | `src/hooks/` |
| Add data model | `src/lib/domain/` |
| Add translation | `src/i18n/locales/` |
| Configure linting | `eslint.config.mjs` |
| Configure styling | `tailwind.config.js` |

### Useful Links

- **Repository:** https://github.com/chartdb/chartdb
- **Discord:** https://discord.gg/QeFwyWSKwC
- **Contributing Guide:** `CONTRIBUTING.md`
- **Code of Conduct:** `CODE_OF_CONDUCT.md`

### Getting Help

1. Check existing components in `src/components/ui/` before building new ones
2. Review similar implementations in the codebase
3. Read the contributing guide for PR process
4. Ask questions in the Discord community

---

## Onboarding Checklist

- [ ] Install Node.js v22.18.0
- [ ] Clone repository and run `npm install`
- [ ] Run `npm run dev` and verify the app opens at http://localhost:5173
- [ ] Explore the project structure
- [ ] Read `README.md` and `CONTRIBUTING.md`
- [ ] Install recommended IDE extensions (ESLint, Tailwind CSS IntelliSense)
- [ ] Run tests with `npm run test`
- [ ] Review existing components in `src/components/ui/`
- [ ] Familiarize yourself with Tailwind CSS utilities
- [ ] Join the Discord community

Welcome to the team!
