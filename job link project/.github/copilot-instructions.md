# Copilot Instructions for job link project

## Project Overview

- **Frontend:** React + TypeScript, built with Vite. Main source code in `src/`.
- **Backend:** Python (`backend/backend.py`).
- **UI Components:** Modularized in `src/components/` and `src/components/ui/`.
- **Assets:** Static files in `src/assets/` and `public/`.

## Architecture & Data Flow

- **Frontend** communicates with the backend via API calls (see `backend/backend.py`).
- **Component Structure:**
  - Wireframes for different user roles: `AdminWireframes.tsx`, `EmployerWireframes.tsx`, `JobSeekerWireframes.tsx`, `LandingWireframe.tsx`.
  - Auth flows: `Login.tsx`, `Register.tsx`.
  - Shared UI primitives in `src/components/ui/` (e.g., `button.tsx`, `dialog.tsx`).
- **TypeScript config:** Multiple `tsconfig` files for app, node, and base settings.
- **Build tool:** Vite (`vite.config.ts`).

## Developer Workflows

- **Install dependencies:**
  - Frontend: `npm install` (in project root)
  - Backend: `pip install -r requirements.txt` (if present)
- **Run frontend:** `npm run dev` (Vite dev server)
- **Run backend:** `python backend/backend.py`
- **Build frontend:** `npm run build`
- **Lint:** `npx eslint .` (uses custom ESLint config)
- **Type-check:** `npx tsc --noEmit`

## Conventions & Patterns

- **Component naming:** PascalCase for React components.
- **UI primitives:** Use and extend components from `src/components/ui/` for consistency.
- **Assets:** Import from `src/assets/` for images, PDFs, SVGs.
- **TypeScript:** Strict type-checking recommended (see `README.md` for ESLint/TS config).
- **API calls:** Place fetch/axios logic in component files or a dedicated service file (not present yet).

## Integration Points

- **Frontend/Backend:** API endpoints defined in `backend/backend.py`. Frontend should call these endpoints for data.
- **ESLint:** Custom config in `eslint.config.js` (see `README.md` for advanced setup).
- **Vite:** Configured in `vite.config.ts`.

## Key Files & Directories

- `src/` — Main React app code
- `src/components/` — Page and wireframe components
- `src/components/ui/` — Reusable UI primitives
- `src/assets/` — Images, PDFs, SVGs
- `backend/backend.py` — Python backend
- `vite.config.ts` — Vite build config
- `eslint.config.js` — ESLint rules
- `tsconfig*.json` — TypeScript configs

## Example Patterns

- **UI primitive usage:**
  ```tsx
  import { Button } from "./components/ui/button";
  <Button>Click me</Button>;
  ```
- **API call from frontend:**
  ```ts
  fetch("/api/some-endpoint").then((res) => res.json());
  ```

---

If any section is unclear or missing, please provide feedback to improve these instructions.
