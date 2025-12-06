# TalentArena — AI Athlete Hub

<p align="center">
	<img src="https://img.shields.io/badge/React-18.3.1-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React" />
	<img src="https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
	<img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" />
	<img src="https://img.shields.io/badge/Vite-5.0-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
</p>

Modern frontend for TalentArena's Athlete Hub — a UI playground and starter built with React, TypeScript, Tailwind CSS and shadcn/Radix UI primitives.

---

## 📋 Table of Contents

- Overview
- Tech Stack
- Features
- Site Architecture
- Pages
- Getting Started
- Project Structure
- Development Notes
- Troubleshooting
- License & Maintainers

---

## 🎯 Overview

This repository contains the Athlete Hub frontend for TalentArena — a component-driven UI for browsing athletes, coaches, leaderboards and networking features. It is intended as a front-end seed for building the product UI and for demos.

Key goals:
- Provide reusable UI primitives (shadcn-style + Radix)
- Demonstrate routing and page layouts
- Ship a responsive, accessible design system using Tailwind CSS

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| React | UI library (React 18) |
| TypeScript | Type safety |
| Vite | Dev server & build |
| Tailwind CSS | Utility-first styling |
| shadcn / Radix UI | Component primitives |
| react-router-dom | Client-side routing |
| @tanstack/react-query | Data fetching (present) |

---

## ✨ Features

- Pages for Athletes, Coaches, Officials, Leaderboard and Networking
- Reusable UI primitives under `src/components/ui`
- Auth modal and context (`AuthModal.tsx`, `AuthContext.tsx`)
- Toast and notification support (`ToastContext`, `use-toast`)
- Responsive layouts and accessible components

---

## 🗺 Site Architecture (high level)

```mermaid
graph TD
	A[Home / Index] --> B[Athletes]
	A --> C[Coaches]
	A --> D[Leaderboard]
	A --> E[Networking]
	A --> F[Contact / NotFound]
	B --> B1[Athlete Profile]
	C --> C1[Coach Profile]
```

---

## 📄 Pages (in this codebase)

Files in `src/pages/`:
- `Index.tsx` — Landing / index page
- `Athletes.tsx` — Athlete listing and filters
- `Coaches.tsx` — Coaches listing
- `Leaderboard.tsx` — Leaderboard and stats
- `Networking.tsx` — Networking / connections
- `Officials.tsx` — Officials listing
- `Contact.tsx` — Contact page
- `NotFound.tsx` — 404 route

Use `react-router-dom` to add routes and connect pages in `App.tsx`.

---

## 🚀 Getting Started (PowerShell)

Clone, install and run the development server:

```powershell
# Clone
git clone <YOUR_GIT_URL>
cd "d:\athelete oriented\talentarena-ai-athlete-hub"

# Install dependencies
npm install

# Start dev server
npm run dev
```

Available scripts (from `package.json`):

- `npm run dev` — start Vite dev server
- `npm run build` — build production bundle
- `npm run build:dev` — build in development mode
- `npm run preview` — preview production build
- `npm run lint` — run ESLint

If you use Bun:

```powershell
bun install
bun run dev
```

---

## 📁 Project Structure (important files)

```
src/
├── assets/              # static assets
├── components/          # UI components and shadcn-style primitives
│   ├── ui/              # reusable primitives
│   ├── AuthModal.tsx
│   ├── Header.tsx
│   └── Footer.tsx
├── contexts/            # React contexts (Auth, Toast)
├── hooks/               # custom hooks
├── lib/                 # utilities
├── pages/               # route pages
└── main.tsx / App.tsx    # app entry and routing
```

---

## 🧭 Development Notes

- UI primitives are in `src/components/ui/` — prefer reusing them for consistency.
- Auth flows use `src/contexts/AuthContext.tsx` and `AuthModal.tsx`.
- Global toasts use `src/contexts/ToastContext.tsx` and `use-toast`.
- Add pages to `src/pages/` and register routes in `App.tsx`.

---

## 🐞 Troubleshooting

- If dependencies cause issues, remove `node_modules` and reinstall:

```powershell
rm -r node_modules
npm install
```

- Check Node version (recommended Node 18+):

```powershell
node -v
```

---

## 📄 License & Maintainers

No license file is included. Add a `LICENSE` (for example MIT) if you plan to open-source this.

Maintainer: `Yashwanth11222006`

---

If you want, I can next do one of the following:
- run the dev server and confirm it starts locally, or
- add a `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`, or
- add a GitHub Actions workflow to run `npm run lint` and `npm run build` on push.

Tell me which you'd like next.

**URL**: https://lovable.dev/projects/1c4b9252-5d91-47a9-9af6-5093c1d17f5b

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/1c4b9252-5d91-47a9-9af6-5093c1d17f5b) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/1c4b9252-5d91-47a9-9af6-5093c1d17f5b) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
