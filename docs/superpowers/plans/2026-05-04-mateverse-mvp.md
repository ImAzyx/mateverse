# Mateverse MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Mateverse platform from scratch: a hub page + Matedle (daily Wordle-style player guessing game for Gentle Mates esport club).

**Architecture:** Feature-folder Next.js 15 App Router project — shared UI in `components/ui/`, hub in `components/hub/`, game in `components/matedle/`, pure logic in `lib/matedle/`. All data is local TypeScript. State persisted in localStorage per day.

**Tech Stack:** Next.js 15 (App Router), TypeScript strict, Tailwind v4 (CSS-first @theme inline), Framer Motion 12, Syne + DM Sans (next/font), Vitest (logic unit tests), no DB.

---

## File Map

```
# Created from scratch (all starter files were deleted)
package.json
tsconfig.json
next.config.ts
postcss.config.mjs
vitest.config.ts
.gitignore                              ← add .superpowers/

app/
  globals.css                           ← @theme tokens, dot-grid bg, font vars
  layout.tsx                            ← Syne + DM Sans fonts, metadata
  page.tsx                              ← hub (MATE/VERSE title + GameCards)
  (games)/
    matedle/
      page.tsx                          ← Matedle route

components/
  ui/
    Button.tsx                          ← primary / secondary / danger variants
    Badge.tsx                           ← JOUER pill + SOON pill
    Avatar.tsx                          ← player image with initials fallback
  hub/
    GameCard.tsx                        ← numbered card, JOUER/SOON badge, accent top stripe on hover
  matedle/
    BackButton.tsx                      ← SVG arrow + "Hub" label, positioned top-left
    AttemptDots.tsx                     ← 8 dots, 4 states (empty/used/active/correct)
    GuessCard.tsx                       ← single cell with Framer Motion pop, 3 color states
    GuessRow.tsx                        ← 7 GuessCards for one attempt
    GuessInput.tsx                      ← autocomplete input + dropdown (client)
    ResultModal.tsx                     ← victory / defeat modal with countdown + share
    MatedleGame.tsx                     ← main game assembly (client)

lib/
  types.ts                              ← Player, Game, ColumnResult, GuessResult, GameState
  players.ts                            ← full ~55 entry roster
  matedle/
    game-logic.ts                       ← compareGuess(), region map
    daily.ts                            ← getDailyPlayer(), getTodayString(), getDayNumber(), formatCountdown()
    share.ts                            ← buildShareText()
    __tests__/
      game-logic.test.ts
      daily.test.ts
      share.test.ts

hooks/
  useMatedleGame.ts                     ← orchestrates state, localStorage, submitGuess, share
```

---

## Task 1: Project scaffold

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `next.config.ts`
- Create: `postcss.config.mjs`
- Create: `vitest.config.ts`
- Modify: `.gitignore`

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "mateverse",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  "dependencies": {
    "framer-motion": "^12.9.4",
    "next": "15.3.1",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "jsdom": "^26",
    "tailwindcss": "^4",
    "typescript": "^5",
    "vitest": "^3"
  }
}
```

- [ ] **Step 2: Create `tsconfig.json`**

```json
{
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

- [ ] **Step 3: Create `next.config.ts`**

```ts
import type { NextConfig } from 'next'
const nextConfig: NextConfig = {}
export default nextConfig
```

- [ ] **Step 4: Create `postcss.config.mjs`**

```js
export default { plugins: { '@tailwindcss/postcss': {} } }
```

- [ ] **Step 5: Create `vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config'
import path from 'path'

export default defineConfig({
  test: {
    environment: 'node',
    include: ['lib/**/__tests__/**/*.test.ts'],
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, '.') },
  },
})
```

- [ ] **Step 6: Add `.superpowers/` to `.gitignore`**

Append to the existing `.gitignore` (or create it):

```
# dependencies
/node_modules
/.pnp
.pnp.js
.yarn/install-state.gz

# testing
/coverage

# next.js
/.next/
/out/

# production
/build

# misc
.DS_Store
*.pem
.env*.local

# vercel
.vercel

# typescript
*.tsbuildinfo
next-env.d.ts

# brainstorm artifacts
.superpowers/
```

- [ ] **Step 7: Install dependencies**

```bash
npm install
```

Expected: `node_modules/` created, no errors.

- [ ] **Step 8: Commit**

```bash
git add package.json tsconfig.json next.config.ts postcss.config.mjs vitest.config.ts .gitignore
git commit -m "chore: scaffold project dependencies and config"
```

---

## Task 2: Design system foundation

**Files:**
- Create: `app/globals.css`
- Create: `app/layout.tsx`

- [ ] **Step 1: Create `app/globals.css`**

```css
@import "tailwindcss";

@theme inline {
  /* Brand colors */
  --color-accent:   #FF005C;
  --color-accent2:  #00C8FF;

  /* Background layers */
  --color-bg:       #070A12;
  --color-surface:  #0D1220;
  --color-elevated: #141B2A;
  --color-outline:  #1C2540;

  /* Text hierarchy */
  --color-primary:  #E8ECF4;
  --color-soft:     #7A8499;
  --color-muted:    #3E4A60;

  /* Game cell states */
  --color-correct:  #22c55e;
  --color-close:    #f59e0b;

  /* Font families (populated by next/font CSS vars) */
  --font-heading: var(--font-syne);
  --font-body:    var(--font-dm-sans);

  /* Custom text sizes */
  --text-xs: 0.625rem;    /* 10px — labels, micro-badges */
  --text-md: 0.9375rem;   /* 15px — input, suggestions */
  --text-xl: 1.375rem;    /* 22px — GameCard title */
  --text-3xl: 2rem;       /* 32px — MATEDLE heading */
  --text-4xl: 2.75rem;    /* 44px — MATE/VERSE hub title */

  /* Transitions */
  --duration-fast:   100ms;
  --duration-base:   150ms;
  --duration-medium: 200ms;
}

body {
  background-color: var(--color-bg);
  color: var(--color-primary);
  font-family: var(--font-body);
  background-image: radial-gradient(circle at 1px 1px, var(--color-outline) 1px, transparent 0);
  background-size: 24px 24px;
}
```

- [ ] **Step 2: Create `app/layout.tsx`**

```tsx
import type { Metadata } from 'next'
import { Syne, DM_Sans } from 'next/font/google'
import './globals.css'

const syne = Syne({
  subsets: ['latin'],
  variable: '--font-syne',
  display: 'swap',
})

const dmSans = DM_Sans({
  subsets: ['latin'],
  variable: '--font-dm-sans',
  display: 'swap',
})

export const metadata: Metadata = {
  title: 'Mateverse',
  description: 'La plateforme de mini-jeux Gentle Mates',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="fr" className={`${syne.variable} ${dmSans.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

- [ ] **Step 3: Verify dev server starts**

```bash
npm run dev
```

Open `http://localhost:3000` — expect a blank dark page with the dot-grid background. No errors in terminal.

- [ ] **Step 4: Commit**

```bash
git add app/globals.css app/layout.tsx
git commit -m "feat: design system tokens and layout with Syne + DM Sans fonts"
```

---

## Task 3: Types

**Files:**
- Create: `lib/types.ts`

- [ ] **Step 1: Create `lib/types.ts`**

```ts
export type Game =
  | 'valorant'
  | 'valorant-gc'
  | 'cs2'
  | 'lol'
  | 'fortnite'
  | 'rocket-league'
  | 'age-of-empires'
  | 'tft'
  | 'fighting-games'
  | 'call-of-duty'

export type Player = {
  id: string
  pseudo: string
  fullName?: string
  game: Game
  role: string
  isStaff: boolean
  nationality: string
  flag: string
  age?: number
  yearJoined?: number
  isActive: boolean
  isIGL: boolean
  avatarUrl?: string
  jerseyNumber?: number
}

export type ColumnResult = 'correct' | 'close' | 'wrong'

export type GuessColumns = {
  game: ColumnResult
  role: ColumnResult
  nationality: ColumnResult
  age: ColumnResult
  yearJoined: ColumnResult
  isActive: ColumnResult
  isIGL: ColumnResult
}

export type GuessResult = {
  player: Player
  columns: GuessColumns
}

export type GameStatus = 'playing' | 'won' | 'lost'

export type GameState = {
  guesses: GuessResult[]
  status: GameStatus
  targetId: string
}
```

- [ ] **Step 2: Commit**

```bash
git add lib/types.ts
git commit -m "feat: add TypeScript types for Player, GuessResult, GameState"
```

---

## Task 4: Player roster

**Files:**
- Create: `lib/players.ts`

- [ ] **Step 1: Create `lib/players.ts`**

```ts
import type { Player } from '@/lib/types'

export const players: Player[] = [
  // ── VALORANT VCT EMEA ─────────────────────────────────────────
  {
    id: 'starxo', pseudo: 'starxo', fullName: 'Patryk Kopczyński',
    game: 'valorant', role: 'IGL', isStaff: false,
    nationality: 'Poland', flag: '🇵🇱',
    age: 24, yearJoined: 2025, isActive: true, isIGL: true,
    avatarUrl: 'https://owcdn.net/img/697767895bac5.png',
  },
  {
    id: 'bipo', pseudo: 'bipo', fullName: 'Taranvir Singh',
    game: 'valorant', role: 'Duelist', isStaff: false,
    nationality: 'Italy', flag: '🇮🇹',
    age: 22, yearJoined: 2025, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/697767f365fc0.png',
  },
  {
    id: 'glyph', pseudo: 'GLYPH', fullName: 'Conner Garcia',
    game: 'valorant', role: 'Flex', isStaff: false,
    nationality: 'Philippines', flag: '🇵🇭',
    age: 22, yearJoined: 2025, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/697768b42430b.png',
  },
  {
    id: 'marteen', pseudo: 'marteen', fullName: 'Martin Pátek',
    game: 'valorant', role: 'Flex', isStaff: false,
    nationality: 'Czechia', flag: '🇨🇿',
    age: 21, yearJoined: 2025, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/6977651551705.png',
  },
  {
    id: 'minny', pseudo: 'Minny', fullName: 'Patrik Hušek',
    game: 'valorant', role: 'Flex', isStaff: false,
    nationality: 'Czechia', flag: '🇨🇿',
    age: 20, yearJoined: 2024, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/697765bb6904c.png',
  },
  // Valorant staff
  {
    id: 'pakko-val', pseudo: 'pakko', fullName: 'Pavle Kostić',
    game: 'valorant', role: 'Head Coach', isStaff: true,
    nationality: 'Serbia', flag: '🇷🇸',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'kundikundi', pseudo: 'KUNDIKUNDI', fullName: 'Jiri Honkala',
    game: 'valorant', role: 'Assistant Coach', isStaff: true,
    nationality: 'Finland', flag: '🇫🇮',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'mavera', pseudo: 'Mavera', fullName: 'Erim Sasal',
    game: 'valorant', role: 'Assistant Coach', isStaff: true,
    nationality: 'Turkey', flag: '🇹🇷',
    yearJoined: 2026, isActive: true, isIGL: false,
  },
  {
    id: 'manyfender', pseudo: 'ManyFender', fullName: 'Marc Kowolik',
    game: 'valorant', role: 'Manager', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'luinwes', pseudo: 'Luinwes', fullName: 'Sinan Koyuncu',
    game: 'valorant', role: 'Head of Division', isStaff: true,
    nationality: 'Turkey', flag: '🇹🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },

  // ── VALORANT GAME CHANGERS ─────────────────────────────────────
  {
    id: 'nami-gc', pseudo: 'Nami', fullName: 'Iman Nagaaoui',
    game: 'valorant-gc', role: 'IGL', isStaff: false,
    nationality: 'Algeria', flag: '🇩🇿',
    yearJoined: 2026, isActive: true, isIGL: true,
    avatarUrl: 'https://owcdn.net/img/69794cf31dc03.png',
  },
  {
    id: 'berryx', pseudo: 'berryx', fullName: 'Emine Çoban',
    game: 'valorant-gc', role: 'Flex', isStaff: false,
    nationality: 'Turkey', flag: '🇹🇷',
    yearJoined: 2026, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/69794b60043d9.png',
  },
  {
    id: 'marti-gc', pseudo: 'Marti', fullName: 'Martyna Pabian',
    game: 'valorant-gc', role: 'Flex', isStaff: false,
    nationality: 'Poland', flag: '🇵🇱',
    yearJoined: 2026, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/69794caae4b3a.png',
  },
  {
    id: 'tokameite', pseudo: 'tokameite', fullName: 'Anastasia Pozharskaya',
    game: 'valorant-gc', role: 'Flex', isStaff: false,
    nationality: 'Russia', flag: '🇷🇺',
    yearJoined: 2026, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/69794a1e5023f.png',
  },
  {
    id: 'wens', pseudo: 'wens', fullName: 'Gülce Eda Sürmeli',
    game: 'valorant-gc', role: 'Flex', isStaff: false,
    nationality: 'Turkey', flag: '🇹🇷',
    yearJoined: 2026, isActive: true, isIGL: false,
    avatarUrl: 'https://owcdn.net/img/69794af195e9e.png',
  },
  // GC staff
  {
    id: 'ex6tenz', pseudo: 'Ex6TenZ', fullName: 'Kévin Droolans',
    game: 'valorant-gc', role: 'Head Coach', isStaff: true,
    nationality: 'Belgium', flag: '🇧🇪',
    yearJoined: 2026, isActive: true, isIGL: false,
  },
  {
    id: 'idex', pseudo: 'iDex', fullName: 'Sammy Van de Weghe',
    game: 'valorant-gc', role: 'Assistant Coach', isStaff: true,
    nationality: 'Belgium', flag: '🇧🇪',
    yearJoined: 2026, isActive: true, isIGL: false,
  },
  {
    id: 'mel-gc', pseudo: 'Mel', fullName: 'Mélina Houssein',
    game: 'valorant-gc', role: 'Content Creator', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2026, isActive: true, isIGL: false,
  },

  // ── CS2 ────────────────────────────────────────────────────────
  {
    id: 'alex-cs2', pseudo: 'alex', fullName: 'Alejandro Masanet Candela',
    game: 'cs2', role: 'IGL', isStaff: false,
    nationality: 'Spain', flag: '🇪🇸',
    age: 30, yearJoined: 2025, isActive: true, isIGL: true,
  },
  {
    id: 'dav1g', pseudo: 'dav1g', fullName: 'David Granado Bermudo',
    game: 'cs2', role: 'Rifler', isStaff: false,
    nationality: 'Spain', flag: '🇪🇸',
    age: 24, yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'martinezsa', pseudo: 'MartinezSa', fullName: 'Antonio Martinez Sanchez',
    game: 'cs2', role: 'AWPer', isStaff: false,
    nationality: 'Spain', flag: '🇪🇸',
    age: 25, yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'mopoz', pseudo: 'mopoz', fullName: 'Alejandro Fernandez-Quejo Cano',
    game: 'cs2', role: 'Entry Fragger', isStaff: false,
    nationality: 'Spain', flag: '🇪🇸',
    age: 29, yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'sausol', pseudo: 'sausoL', fullName: 'Pere Solsona Saumell',
    game: 'cs2', role: 'Support', isStaff: false,
    nationality: 'Spain', flag: '🇪🇸',
    age: 25, yearJoined: 2025, isActive: true, isIGL: false,
  },
  // CS2 staff
  {
    id: 'repk3ys', pseudo: 'repk3ys', fullName: 'Angel Navarro',
    game: 'cs2', role: 'Assistant Coach', isStaff: true,
    nationality: 'Spain', flag: '🇪🇸',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'delonge', pseudo: 'deLonge', fullName: 'Eloy Suárez',
    game: 'cs2', role: 'Head Coach', isStaff: true,
    nationality: 'Spain', flag: '🇪🇸',
    yearJoined: 2025, isActive: false, isIGL: false,
  },

  // ── FORTNITE ───────────────────────────────────────────────────
  {
    id: 'vanyak3kk', pseudo: 'Vanyak3kk', fullName: 'Vanya Sakach',
    game: 'fortnite', role: 'Player', isStaff: false,
    nationality: 'Ukraine', flag: '🇺🇦',
    yearJoined: 2024, isActive: true, isIGL: false,
  },
  {
    id: 'akiira', pseudo: 'Akiira', fullName: 'Kenzo Leroux',
    game: 'fortnite', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2024, isActive: true, isIGL: false,
  },
  {
    id: 'merstach', pseudo: 'Merstach', fullName: 'Andrejs Piratovs',
    game: 'fortnite', role: 'Player', isStaff: false,
    nationality: 'Latvia', flag: '🇱🇻',
    yearJoined: 2024, isActive: true, isIGL: false,
  },
  {
    id: 'mariuscow', pseudo: 'MariusCOW', fullName: 'Marius Wendt',
    game: 'fortnite', role: 'Player', isStaff: false,
    nationality: 'Denmark', flag: '🇩🇰',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'kurama-fn', pseudo: 'Kurama', fullName: 'Stéphane Poret',
    game: 'fortnite', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2026, isActive: true, isIGL: false,
  },

  // ── ROCKET LEAGUE ──────────────────────────────────────────────
  {
    id: 'archie-rl', pseudo: 'Archie', fullName: 'Archie Pickthall',
    game: 'rocket-league', role: 'Player', isStaff: false,
    nationality: 'England', flag: '🏴󠁧󠁢󠁥󠁮󠁧󠁿',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'nass-rl', pseudo: 'nass', fullName: 'Nassim Bali',
    game: 'rocket-league', role: 'Player', isStaff: false,
    nationality: 'Morocco', flag: '🇲🇦',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'oski-rl', pseudo: 'Oski', fullName: 'Oskar Gozdowski',
    game: 'rocket-league', role: 'Player', isStaff: false,
    nationality: 'Poland', flag: '🇵🇱',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  // RL staff
  {
    id: 'snaski', pseudo: 'Snaski', fullName: 'Nicolai Vistesen Andersen',
    game: 'rocket-league', role: 'Coach', isStaff: true,
    nationality: 'Denmark', flag: '🇩🇰',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'azox-rl', pseudo: 'AzoX', fullName: 'Thomas Albanese',
    game: 'rocket-league', role: 'Manager', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2024, isActive: true, isIGL: false,
  },
  {
    id: 'itachi-rl', pseudo: 'itachi', fullName: 'Amine Benayachi',
    game: 'rocket-league', role: 'Content Creator', isStaff: true,
    nationality: 'Morocco', flag: '🇲🇦',
    yearJoined: 2025, isActive: true, isIGL: false,
  },

  // ── AGE OF EMPIRES ─────────────────────────────────────────────
  {
    id: 'marinelord', pseudo: 'MarineLorD', fullName: 'Alexis Eusebio',
    game: 'age-of-empires', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2024, isActive: true, isIGL: false,
  },
  {
    id: 'elyona-aoe', pseudo: 'Elyona',
    game: 'age-of-empires', role: 'Manager', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },

  // ── TFT ────────────────────────────────────────────────────────
  {
    id: 'l3scoco', pseudo: 'L3SCoco', fullName: 'Mathieu Nencioni',
    game: 'tft', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: true, isIGL: false,
  },
  {
    id: 'jedusor', pseudo: 'Jedusor', fullName: 'Valentin Villarubla',
    game: 'tft', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },

  // ── FIGHTING GAMES ─────────────────────────────────────────────
  {
    id: 'wawa-fg', pseudo: 'Wawa', fullName: 'Marwan Berthe',
    game: 'fighting-games', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },
  {
    id: 'rza-fg', pseudo: 'RZA', fullName: 'Elfrid Sandre',
    game: 'fighting-games', role: 'Content Creator', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2025, isActive: true, isIGL: false,
  },

  // ── LOL (disbanded 07/11/2025) ─────────────────────────────────
  {
    id: 'empyros-lol', pseudo: 'Empyros', fullName: 'Panagiotis Tantis',
    game: 'lol', role: 'Top', isStaff: false,
    nationality: 'Greece', flag: '🇬🇷',
    age: 22, yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'zicssi-lol', pseudo: 'Zicssi', fullName: 'Lanzo Ciajolo',
    game: 'lol', role: 'Jungle', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    age: 23, yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'eika-lol', pseudo: 'Eika', fullName: 'Jérémy Valdenaire',
    game: 'lol', role: 'Mid', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    age: 29, yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'comp-lol', pseudo: 'Comp', fullName: 'Markos Stamkopoulos',
    game: 'lol', role: 'ADC', isStaff: false,
    nationality: 'Greece', flag: '🇬🇷',
    age: 24, yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'erdote-lol', pseudo: 'Erdote', fullName: 'Robert Nowak',
    game: 'lol', role: 'Support', isStaff: false,
    nationality: 'Poland', flag: '🇵🇱',
    age: 26, yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'gotoone-lol', pseudo: 'GotoOne', fullName: 'Adrien Picard',
    game: 'lol', role: 'Head Coach', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'nalkya-lol', pseudo: 'Nalkya', fullName: 'Clement Guillemard',
    game: 'lol', role: 'Assistant Coach', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'lounet-lol', pseudo: 'Lounet', fullName: 'Léo Maurice',
    game: 'lol', role: 'Manager', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'krakmo-lol', pseudo: 'Krakmo', fullName: 'Mathias Laborde',
    game: 'lol', role: 'Analyst', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'doigby-lol', pseudo: 'Doigby', fullName: 'Arif Selim Akin',
    game: 'lol', role: 'Content Creator', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },
  {
    id: 'skyyart-lol', pseudo: 'Skyyart', fullName: 'Willy Dias',
    game: 'lol', role: 'Content Creator', isStaff: true,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2023, isActive: false, isIGL: false,
  },

  // ── CALL OF DUTY (disbanded 16/08/2024) ────────────────────────
  {
    id: 'harry-cod', pseudo: 'Harry', fullName: 'Harry Payne',
    game: 'call-of-duty', role: 'Player', isStaff: false,
    nationality: 'United Kingdom', flag: '🇬🇧',
    yearJoined: 2024, isActive: false, isIGL: false,
  },
  {
    id: 'bance-cod', pseudo: 'Bance', fullName: 'Benjamin Bance',
    game: 'call-of-duty', role: 'Player', isStaff: false,
    nationality: 'United Kingdom', flag: '🇬🇧',
    yearJoined: 2024, isActive: false, isIGL: false,
  },
  {
    id: 'cobra-cod', pseudo: 'Cobra', fullName: 'Enzo Mekentichi',
    game: 'call-of-duty', role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    yearJoined: 2024, isActive: false, isIGL: false,
  },
  {
    id: 'denza-cod', pseudo: 'Denza', fullName: 'Bjarne Sleebus',
    game: 'call-of-duty', role: 'Player', isStaff: false,
    nationality: 'Belgium', flag: '🇧🇪',
    yearJoined: 2024, isActive: false, isIGL: false,
  },
  {
    id: 'markyb-cod', pseudo: 'MarkyB', fullName: 'Mark Bryceland',
    game: 'call-of-duty', role: 'Coach', isStaff: true,
    nationality: 'Scotland', flag: '🏴󠁧󠁢󠁳󠁣󠁴󠁿',
    yearJoined: 2024, isActive: false, isIGL: false,
  },
]
```

- [ ] **Step 2: Verify TypeScript compiles**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add lib/players.ts
git commit -m "feat: add full Gentle Mates roster (55 entries, all sections)"
```

---

## Task 5: Game logic (TDD)

**Files:**
- Create: `lib/matedle/game-logic.ts`
- Create: `lib/matedle/__tests__/game-logic.test.ts`

- [ ] **Step 1: Write the failing tests**

Create `lib/matedle/__tests__/game-logic.test.ts`:

```ts
import { describe, it, expect } from 'vitest'
import { compareGuess } from '../game-logic'
import type { Player } from '@/lib/types'

const base: Player = {
  id: 'test-a', pseudo: 'Alpha',
  game: 'valorant', role: 'IGL', isStaff: false,
  nationality: 'France', flag: '🇫🇷',
  age: 24, yearJoined: 2024,
  isActive: true, isIGL: true,
}

const target: Player = { ...base, id: 'test-b', pseudo: 'Beta' }

describe('compareGuess — all correct', () => {
  it('returns correct for every column when guess matches target', () => {
    const r = compareGuess(base, target)
    expect(r.columns.game).toBe('correct')
    expect(r.columns.role).toBe('correct')
    expect(r.columns.nationality).toBe('correct')
    expect(r.columns.age).toBe('correct')
    expect(r.columns.yearJoined).toBe('correct')
    expect(r.columns.isActive).toBe('correct')
    expect(r.columns.isIGL).toBe('correct')
    expect(r.player).toBe(base)
  })
})

describe('compareGuess — age', () => {
  it('returns close when age differs by exactly 2', () => {
    expect(compareGuess({ ...base, age: 26 }, target).columns.age).toBe('close')
    expect(compareGuess({ ...base, age: 22 }, target).columns.age).toBe('close')
  })
  it('returns wrong when age differs by more than 2', () => {
    expect(compareGuess({ ...base, age: 27 }, target).columns.age).toBe('wrong')
    expect(compareGuess({ ...base, age: 21 }, target).columns.age).toBe('wrong')
  })
  it('returns wrong when age is undefined', () => {
    expect(compareGuess({ ...base, age: undefined }, target).columns.age).toBe('wrong')
  })
})

describe('compareGuess — yearJoined', () => {
  it('returns close when year differs by exactly 1', () => {
    expect(compareGuess({ ...base, yearJoined: 2025 }, target).columns.yearJoined).toBe('close')
    expect(compareGuess({ ...base, yearJoined: 2023 }, target).columns.yearJoined).toBe('close')
  })
  it('returns wrong when year differs by more than 1', () => {
    expect(compareGuess({ ...base, yearJoined: 2026 }, target).columns.yearJoined).toBe('wrong')
  })
})

describe('compareGuess — nationality', () => {
  it('returns correct for same nationality', () => {
    expect(compareGuess(base, target).columns.nationality).toBe('correct')
  })
  it('returns close for same region (Spain = West Europe = France)', () => {
    expect(compareGuess({ ...base, nationality: 'Spain' }, target).columns.nationality).toBe('close')
  })
  it('returns wrong for different region', () => {
    expect(compareGuess({ ...base, nationality: 'Philippines' }, target).columns.nationality).toBe('wrong')
  })
})

describe('compareGuess — boolean columns', () => {
  it('returns wrong for different isActive', () => {
    expect(compareGuess({ ...base, isActive: false }, target).columns.isActive).toBe('wrong')
  })
  it('returns wrong for different isIGL', () => {
    expect(compareGuess({ ...base, isIGL: false }, target).columns.isIGL).toBe('wrong')
  })
  it('returns wrong for different game', () => {
    expect(compareGuess({ ...base, game: 'cs2' }, target).columns.game).toBe('wrong')
  })
})
```

- [ ] **Step 2: Run tests — expect FAIL**

```bash
npm test
```

Expected: fails with `Cannot find module '../game-logic'`.

- [ ] **Step 3: Implement `lib/matedle/game-logic.ts`**

```ts
import type { Player, GuessResult, ColumnResult } from '@/lib/types'

const REGIONS: Record<string, string> = {
  // West Europe
  France: 'west-eu', Spain: 'west-eu', Belgium: 'west-eu', Italy: 'west-eu',
  Finland: 'west-eu', Denmark: 'west-eu', England: 'west-eu', Scotland: 'west-eu',
  Netherlands: 'west-eu', Germany: 'west-eu', 'United Kingdom': 'west-eu',
  // Central/East Europe
  Poland: 'central-eu', Czechia: 'central-eu', Serbia: 'central-eu',
  Latvia: 'east-eu', Ukraine: 'east-eu', Russia: 'east-eu',
  // South Europe / Near East
  Greece: 'south-eu', Turkey: 'south-eu',
  // Africa
  Algeria: 'africa', Morocco: 'africa',
  // Americas
  'United States': 'north-am', Canada: 'north-am',
  Brazil: 'latam', Argentina: 'latam',
  // Asia / Oceania
  Philippines: 'asia', 'South Korea': 'asia', Japan: 'asia',
  Australia: 'oceania',
}

function region(nationality: string): string {
  return REGIONS[nationality] ?? 'other'
}

function compareOptionalNumber(
  a: number | undefined,
  b: number | undefined,
  closeThreshold: number,
): ColumnResult {
  if (a === undefined || b === undefined) return 'wrong'
  if (a === b) return 'correct'
  return Math.abs(a - b) <= closeThreshold ? 'close' : 'wrong'
}

export function compareGuess(guess: Player, target: Player): GuessResult {
  const natResult: ColumnResult =
    guess.nationality === target.nationality ? 'correct'
    : region(guess.nationality) === region(target.nationality) ? 'close'
    : 'wrong'

  return {
    player: guess,
    columns: {
      game:       guess.game === target.game ? 'correct' : 'wrong',
      role:       guess.role === target.role ? 'correct' : 'wrong',
      nationality: natResult,
      age:        compareOptionalNumber(guess.age, target.age, 2),
      yearJoined: compareOptionalNumber(guess.yearJoined, target.yearJoined, 1),
      isActive:   guess.isActive === target.isActive ? 'correct' : 'wrong',
      isIGL:      guess.isIGL === target.isIGL ? 'correct' : 'wrong',
    },
  }
}
```

- [ ] **Step 4: Run tests — expect PASS**

```bash
npm test
```

Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/matedle/game-logic.ts lib/matedle/__tests__/game-logic.test.ts
git commit -m "feat: game-logic compareGuess with region-based nationality comparison"
```

---

## Task 6: Daily + share logic (TDD)

**Files:**
- Create: `lib/matedle/daily.ts`
- Create: `lib/matedle/share.ts`
- Create: `lib/matedle/__tests__/daily.test.ts`
- Create: `lib/matedle/__tests__/share.test.ts`

- [ ] **Step 1: Write failing tests for daily**

Create `lib/matedle/__tests__/daily.test.ts`:

```ts
import { describe, it, expect } from 'vitest'
import { getDailyPlayer, getDayNumber, formatCountdown } from '../daily'
import type { Player } from '@/lib/types'

const makePlayers = (n: number): Player[] =>
  Array.from({ length: n }, (_, i) => ({
    id: `p${i}`, pseudo: `Player${i}`,
    game: 'valorant' as const, role: 'Player', isStaff: false,
    nationality: 'France', flag: '🇫🇷',
    isActive: true, isIGL: false,
  }))

describe('getDailyPlayer', () => {
  it('returns a player from the non-staff pool', () => {
    const pool = makePlayers(10)
    const result = getDailyPlayer(pool, '2026-05-04')
    expect(pool).toContain(result)
  })

  it('returns the same player for the same date', () => {
    const pool = makePlayers(20)
    expect(getDailyPlayer(pool, '2026-05-04')).toBe(getDailyPlayer(pool, '2026-05-04'))
  })

  it('returns different players across different dates', () => {
    const pool = makePlayers(30)
    const results = new Set(['2026-05-04', '2026-05-05', '2026-05-06', '2026-05-07'].map(d => getDailyPlayer(pool, d).id))
    expect(results.size).toBeGreaterThan(1)
  })

  it('excludes staff players', () => {
    const pool = makePlayers(5)
    pool[0].isStaff = true
    pool[1].isStaff = true
    for (let i = 0; i < 50; i++) {
      const date = `2026-05-${String(i + 1).padStart(2, '0')}`
      expect(getDailyPlayer(pool, date).isStaff).toBe(false)
    }
  })
})

describe('getDayNumber', () => {
  it('returns 1 for the launch date', () => {
    expect(getDayNumber('2026-05-04')).toBe(1)
  })
  it('returns 2 for the day after launch', () => {
    expect(getDayNumber('2026-05-05')).toBe(2)
  })
})

describe('formatCountdown', () => {
  it('formats milliseconds as HH:MM:SS', () => {
    expect(formatCountdown(3661000)).toBe('01:01:01')
    expect(formatCountdown(0)).toBe('00:00:00')
    expect(formatCountdown(86399000)).toBe('23:59:59')
  })
})
```

- [ ] **Step 2: Write failing tests for share**

Create `lib/matedle/__tests__/share.test.ts`:

```ts
import { describe, it, expect } from 'vitest'
import { buildShareText } from '../share'
import type { GameState, GuessResult, Player } from '@/lib/types'

const makeGuess = (cols: Record<string, 'correct' | 'close' | 'wrong'>): GuessResult => ({
  player: { id: 'x', pseudo: 'X', game: 'cs2', role: 'IGL', isStaff: false, nationality: 'France', flag: '🇫🇷', isActive: true, isIGL: true },
  columns: {
    game: cols.game ?? 'wrong',
    role: cols.role ?? 'wrong',
    nationality: cols.nationality ?? 'wrong',
    age: cols.age ?? 'wrong',
    yearJoined: cols.yearJoined ?? 'wrong',
    isActive: cols.isActive ?? 'wrong',
    isIGL: cols.isIGL ?? 'wrong',
  } as GuessResult['columns'],
})

describe('buildShareText', () => {
  it('includes MATEDLE day number and score on first line', () => {
    const state: GameState = {
      guesses: [makeGuess({ game: 'correct', role: 'correct', nationality: 'correct', age: 'correct', yearJoined: 'correct', isActive: 'correct', isIGL: 'correct' })],
      status: 'won',
      targetId: 'x',
    }
    const text = buildShareText(state, 42)
    expect(text).toContain('MATEDLE #42')
    expect(text).toContain('1/8')
  })

  it('uses X/8 for a lost game', () => {
    const state: GameState = { guesses: [makeGuess({})], status: 'lost', targetId: 'x' }
    expect(buildShareText(state, 1)).toContain('X/8')
  })

  it('maps correct→🟩 close→🟨 wrong→⬛', () => {
    const state: GameState = {
      guesses: [makeGuess({ game: 'correct', role: 'close', nationality: 'wrong', age: 'correct', yearJoined: 'close', isActive: 'wrong', isIGL: 'correct' })],
      status: 'won',
      targetId: 'x',
    }
    const text = buildShareText(state, 1)
    expect(text).toContain('🟩🟨⬛🟩🟨⬛🟩')
  })

  it('includes the site URL', () => {
    const state: GameState = { guesses: [], status: 'lost', targetId: 'x' }
    expect(buildShareText(state, 1)).toContain('mateverse.gg/matedle')
  })
})
```

- [ ] **Step 3: Run tests — expect FAIL**

```bash
npm test
```

Expected: fails with module not found errors for `../daily` and `../share`.

- [ ] **Step 4: Implement `lib/matedle/daily.ts`**

```ts
import type { Player } from '@/lib/types'

const START_DATE = new Date('2026-05-04T00:00:00.000Z')

export function getTodayString(): string {
  const now = new Date()
  const y = now.getFullYear()
  const m = String(now.getMonth() + 1).padStart(2, '0')
  const d = String(now.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

function hashDate(dateStr: string): number {
  let h = 5381
  for (let i = 0; i < dateStr.length; i++) {
    h = (h * 33 ^ dateStr.charCodeAt(i)) >>> 0
  }
  return h
}

export function getDayNumber(dateStr: string): number {
  const date = new Date(`${dateStr}T00:00:00.000Z`)
  const diff = Math.floor((date.getTime() - START_DATE.getTime()) / 86_400_000)
  return Math.max(1, diff + 1)
}

export function getDailyPlayer(players: Player[], dateStr?: string): Player {
  const date = dateStr ?? getTodayString()
  const eligible = players.filter(p => !p.isStaff)
  return eligible[hashDate(date) % eligible.length]
}

export function getTimeUntilMidnight(): number {
  const now = new Date()
  const midnight = new Date(now)
  midnight.setHours(24, 0, 0, 0)
  return midnight.getTime() - now.getTime()
}

export function formatCountdown(ms: number): string {
  const total = Math.floor(ms / 1000)
  const h = Math.floor(total / 3600)
  const m = Math.floor((total % 3600) / 60)
  const s = total % 60
  return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
}
```

- [ ] **Step 5: Implement `lib/matedle/share.ts`**

```ts
import type { GameState, GuessResult, ColumnResult } from '@/lib/types'

const SITE_URL = 'https://mateverse.gg/matedle'

const CELL: Record<ColumnResult, string> = {
  correct: '🟩',
  close:   '🟨',
  wrong:   '⬛',
}

function guessToEmoji(g: GuessResult): string {
  const { game, role, nationality, age, yearJoined, isActive, isIGL } = g.columns
  return [game, role, nationality, age, yearJoined, isActive, isIGL].map(c => CELL[c]).join('')
}

export function buildShareText(state: GameState, dayNumber: number): string {
  const score = state.status === 'won' ? `${state.guesses.length}/8` : 'X/8'
  const rows = state.guesses.map(guessToEmoji).join('\n')
  return `MATEDLE #${dayNumber} — ${score}\n${rows}\n${SITE_URL}`
}
```

- [ ] **Step 6: Run tests — expect PASS**

```bash
npm test
```

Expected: all tests pass.

- [ ] **Step 7: Commit**

```bash
git add lib/matedle/daily.ts lib/matedle/share.ts lib/matedle/__tests__/daily.test.ts lib/matedle/__tests__/share.test.ts
git commit -m "feat: daily seed, countdown formatting, share text builder"
```

---

## Task 7: Shared UI primitives

**Files:**
- Create: `components/ui/Avatar.tsx`
- Create: `components/ui/Button.tsx`
- Create: `components/ui/Badge.tsx`

- [ ] **Step 1: Create `components/ui/Avatar.tsx`**

```tsx
'use client'
import { useState } from 'react'

function getHue(id: string): number {
  let h = 0
  for (const c of id) h = (h * 31 + c.charCodeAt(0)) & 0xffffffff
  return Math.abs(h) % 360
}

type AvatarProps = {
  id: string
  pseudo: string
  avatarUrl?: string
  size?: number
  className?: string
}

export function Avatar({ id, pseudo, avatarUrl, size = 40, className = '' }: AvatarProps) {
  const [failed, setFailed] = useState(false)
  const hue = getHue(id)
  const initials = pseudo.slice(0, 2).toUpperCase()
  const s = { width: size, height: size, minWidth: size, minHeight: size }

  if (avatarUrl && !failed) {
    return (
      <img
        src={avatarUrl}
        alt={pseudo}
        width={size}
        height={size}
        className={`rounded-xl object-cover flex-shrink-0 ${className}`}
        style={s}
        onError={() => setFailed(true)}
      />
    )
  }

  return (
    <div
      className={`rounded-xl flex items-center justify-center font-heading font-bold text-white flex-shrink-0 ${className}`}
      style={{
        ...s,
        backgroundColor: `hsl(${hue} 45% 22%)`,
        border: `1px solid hsl(${hue} 45% 32%)`,
        fontSize: size * 0.35,
      }}
    >
      {initials}
    </div>
  )
}
```

- [ ] **Step 2: Create `components/ui/Button.tsx`**

```tsx
import type { ButtonHTMLAttributes } from 'react'

type Variant = 'primary' | 'secondary' | 'danger'

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: Variant
}

const styles: Record<Variant, string> = {
  primary:
    'bg-accent text-primary border-0 hover:bg-[#D4004D] active:bg-[#B3003F] active:scale-[0.98] disabled:opacity-35',
  secondary:
    'bg-transparent text-primary border border-outline hover:border-soft hover:bg-elevated active:bg-outline active:scale-[0.98] disabled:opacity-40',
  danger:
    'bg-transparent text-accent border border-accent opacity-70 hover:opacity-100 hover:bg-[rgba(255,0,92,0.08)] active:bg-[rgba(255,0,92,0.15)] active:scale-[0.98] disabled:opacity-25',
}

export function Button({ variant = 'secondary', className = '', children, ...props }: ButtonProps) {
  return (
    <button
      className={`inline-flex items-center gap-2 px-5 py-2.5 rounded-lg font-heading font-semibold text-sm uppercase tracking-wider transition-all duration-[100ms] cursor-pointer disabled:cursor-not-allowed ${styles[variant]} ${className}`}
      {...props}
    >
      {children}
    </button>
  )
}
```

- [ ] **Step 3: Create `components/ui/Badge.tsx`**

```tsx
type BadgeVariant = 'play' | 'soon'

export function Badge({ variant }: { variant: BadgeVariant }) {
  return (
    <span
      className={`inline-flex items-center px-3.5 py-1.5 rounded-full font-heading font-bold uppercase tracking-widest ${
        variant === 'play'
          ? 'bg-accent text-primary text-[11px]'
          : 'bg-transparent text-muted border border-outline text-[11px]'
      }`}
    >
      {variant === 'play' ? 'Jouer' : 'Soon'}
    </span>
  )
}
```

- [ ] **Step 4: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 5: Commit**

```bash
git add components/ui/Avatar.tsx components/ui/Button.tsx components/ui/Badge.tsx
git commit -m "feat: shared UI primitives — Avatar, Button, Badge"
```

---

## Task 8: Hub page

**Files:**
- Create: `components/hub/GameCard.tsx`
- Create: `app/page.tsx`

- [ ] **Step 1: Create `components/hub/GameCard.tsx`**

```tsx
import Link from 'next/link'
import { Badge } from '@/components/ui/Badge'

type GameCardProps = {
  number: string
  title: string
  description: string
  href?: string
  available?: boolean
}

export function GameCard({ number, title, description, href, available = false }: GameCardProps) {
  const inner = (
    <div className="relative bg-surface border border-outline rounded-2xl pt-7 px-6 pb-6 overflow-hidden group transition-all duration-200 hover:-translate-y-0.5 hover:border-soft cursor-pointer">
      <div className="absolute top-0 left-0 right-0 h-0.5 bg-accent opacity-0 group-hover:opacity-100 transition-opacity duration-200" />
      <p className="font-heading font-bold text-xs tracking-[0.12em] text-muted uppercase mb-3">{number}</p>
      <h2 className="font-heading font-bold text-[22px] tracking-wider text-primary uppercase mb-2">{title}</h2>
      <p className="font-body text-[13px] text-soft leading-relaxed mb-5">{description}</p>
      <div className="flex justify-end">
        <Badge variant={available ? 'play' : 'soon'} />
      </div>
    </div>
  )

  if (available && href) {
    return <Link href={href} className="block">{inner}</Link>
  }
  return inner
}
```

- [ ] **Step 2: Create `app/page.tsx`**

```tsx
import { GameCard } from '@/components/hub/GameCard'

export default function HubPage() {
  return (
    <main className="min-h-screen px-6 py-16 max-w-[1200px] mx-auto">
      <header className="text-center mb-16">
        <h1 className="font-heading font-bold text-[44px] uppercase tracking-wide text-primary mb-3">
          MATE<span className="text-accent">VERSE</span>
        </h1>
        <p className="font-body text-soft text-base">
          La plateforme de mini-jeux Gentle Mates
        </p>
      </header>

      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <GameCard
          number="01"
          title="Matedle"
          description="Devine le membre du club du jour en 8 tentatives."
          href="/matedle"
          available
        />
        <GameCard
          number="02"
          title="Jeu 2"
          description="Bientôt disponible."
        />
        <GameCard
          number="03"
          title="Jeu 3"
          description="Bientôt disponible."
        />
      </div>
    </main>
  )
}
```

- [ ] **Step 3: Check hub in browser**

```bash
npm run dev
```

Open `http://localhost:3000`. Expect:
- Dark dot-grid background
- "MATE**VERSE**" title (VERSE in pink `#FF005C`)
- 3 GameCards — card 01 links to `/matedle`, cards 02 and 03 show "Soon"
- Hover on card 01: top accent stripe appears, card lifts slightly

- [ ] **Step 4: Commit**

```bash
git add components/hub/GameCard.tsx app/page.tsx
git commit -m "feat: hub page with GameCard grid and MATE/VERSE title"
```

---

## Task 9: Matedle stateless sub-components

**Files:**
- Create: `components/matedle/BackButton.tsx`
- Create: `components/matedle/AttemptDots.tsx`
- Create: `components/matedle/GuessCard.tsx`
- Create: `components/matedle/GuessRow.tsx`

- [ ] **Step 1: Create `components/matedle/BackButton.tsx`**

```tsx
import Link from 'next/link'

export function BackButton() {
  return (
    <Link
      href="/"
      aria-label="Retour au hub"
      className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg border border-outline text-soft font-heading font-semibold text-[12px] uppercase tracking-widest transition-all duration-150 hover:text-primary hover:border-[#3E4A60] hover:bg-elevated"
    >
      <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
        <path d="M10 3L5 8L10 13" stroke="currentColor" strokeWidth="1.75" strokeLinecap="round" strokeLinejoin="round" />
      </svg>
      Hub
    </Link>
  )
}
```

- [ ] **Step 2: Create `components/matedle/AttemptDots.tsx`**

```tsx
type AttemptDotsProps = {
  total: number
  used: number
  status: 'playing' | 'won' | 'lost'
}

export function AttemptDots({ total, used, status }: AttemptDotsProps) {
  return (
    <div className="flex items-center gap-1.5" role="progressbar" aria-valuenow={used} aria-valuemax={total}>
      {Array.from({ length: total }, (_, i) => {
        let color = '#1C2540'
        if (status === 'won' && i < used) color = '#22c55e'
        else if (i < used) color = '#3E4A60'
        else if (i === used && status === 'playing') color = '#FF005C'
        const isActive = i === used && status === 'playing'
        return (
          <div
            key={i}
            className="rounded-full transition-all duration-200"
            style={{ width: 8, height: 8, backgroundColor: color, transform: isActive ? 'scale(1.25)' : 'scale(1)' }}
          />
        )
      })}
    </div>
  )
}
```

- [ ] **Step 3: Create `components/matedle/GuessCard.tsx`**

```tsx
'use client'
import { motion } from 'framer-motion'
import type { ColumnResult } from '@/lib/types'

const STYLES: Record<ColumnResult, { bg: string; text: string; border: string }> = {
  correct: { bg: '#166534', text: '#E8ECF4', border: '#22c55e' },
  close:   { bg: '#78350f', text: '#E8ECF4', border: '#f59e0b' },
  wrong:   { bg: '#141B2A', text: '#7A8499', border: '#1C2540' },
}

type GuessCardProps = {
  label: string
  value: string
  result: ColumnResult
  delay?: number
}

export function GuessCard({ label, value, result, delay = 0 }: GuessCardProps) {
  const s = STYLES[result]
  return (
    <motion.div
      initial={{ scale: 0.75, opacity: 0 }}
      animate={{ scale: 1, opacity: 1 }}
      transition={{ delay, duration: 0.2, ease: [0.16, 1, 0.3, 1] }}
      className="flex flex-col items-center justify-center rounded-xl text-center"
      style={{ minHeight: 64, padding: '10px 8px', backgroundColor: s.bg, border: `1px solid ${s.border}` }}
    >
      <div className="font-heading font-bold text-[10px] uppercase tracking-[0.1em] mb-1" style={{ color: '#7A8499' }}>
        {label}
      </div>
      <div className="font-body font-bold text-xs leading-tight" style={{ color: s.text }}>
        {value}
      </div>
    </motion.div>
  )
}
```

- [ ] **Step 4: Create `components/matedle/GuessRow.tsx`**

```tsx
import { GuessCard } from '@/components/matedle/GuessCard'
import type { GuessResult } from '@/lib/types'

const GAME_SHORT: Record<string, string> = {
  valorant: 'Valorant', 'valorant-gc': 'Val. GC', cs2: 'CS2', lol: 'LoL',
  fortnite: 'Fortnite', 'rocket-league': 'RL', 'age-of-empires': 'AoE',
  tft: 'TFT', 'fighting-games': 'FGC', 'call-of-duty': 'CoD',
}

type GuessRowProps = {
  guess: GuessResult
  rowIndex: number
}

export function GuessRow({ guess, rowIndex }: GuessRowProps) {
  const { player: p, columns: c } = guess
  const d = rowIndex * 0.04

  return (
    <div className="grid gap-1.5" style={{ gridTemplateColumns: 'repeat(7, 1fr)' }}>
      <GuessCard label="Jeu"     value={GAME_SHORT[p.game] ?? p.game}              result={c.game}        delay={d} />
      <GuessCard label="Rôle"    value={p.role}                                     result={c.role}        delay={d + 0.04} />
      <GuessCard label="Natio"   value={`${p.flag} ${p.nationality.slice(0, 3)}`}  result={c.nationality} delay={d + 0.08} />
      <GuessCard label="Âge"     value={p.age?.toString() ?? '?'}                  result={c.age}         delay={d + 0.12} />
      <GuessCard label="Arrivée" value={p.yearJoined?.toString() ?? '?'}           result={c.yearJoined}  delay={d + 0.16} />
      <GuessCard label="Actif"   value={p.isActive ? 'Oui' : 'Non'}               result={c.isActive}    delay={d + 0.20} />
      <GuessCard label="IGL"     value={p.isIGL ? 'Oui' : 'Non'}                  result={c.isIGL}       delay={d + 0.24} />
    </div>
  )
}
```

- [ ] **Step 5: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 6: Commit**

```bash
git add components/matedle/BackButton.tsx components/matedle/AttemptDots.tsx components/matedle/GuessCard.tsx components/matedle/GuessRow.tsx
git commit -m "feat: Matedle sub-components — BackButton, AttemptDots, GuessCard, GuessRow"
```

---

## Task 10: GuessInput autocomplete

**Files:**
- Create: `components/matedle/GuessInput.tsx`

- [ ] **Step 1: Create `components/matedle/GuessInput.tsx`**

```tsx
'use client'
import { useState, useRef, useEffect } from 'react'
import { Avatar } from '@/components/ui/Avatar'
import type { Player } from '@/lib/types'

type GuessInputProps = {
  players: Player[]
  usedIds: string[]
  onGuess: (player: Player) => void
  disabled: boolean
}

export function GuessInput({ players, usedIds, onGuess, disabled }: GuessInputProps) {
  const [query, setQuery] = useState('')
  const [open, setOpen] = useState(false)
  const inputRef = useRef<HTMLInputElement>(null)
  const containerRef = useRef<HTMLDivElement>(null)

  const available = players.filter(p => !usedIds.includes(p.id))
  const suggestions = query.length >= 1
    ? available.filter(p => p.pseudo.toLowerCase().includes(query.toLowerCase())).slice(0, 6)
    : []

  function select(player: Player) {
    onGuess(player)
    setQuery('')
    setOpen(false)
    inputRef.current?.focus()
  }

  useEffect(() => {
    function onClickOutside(e: MouseEvent) {
      if (containerRef.current && !containerRef.current.contains(e.target as Node)) {
        setOpen(false)
      }
    }
    document.addEventListener('mousedown', onClickOutside)
    return () => document.removeEventListener('mousedown', onClickOutside)
  }, [])

  return (
    <div ref={containerRef} className="relative w-full max-w-[480px] mx-auto">
      <div className="relative">
        <input
          ref={inputRef}
          type="text"
          value={query}
          onChange={e => { setQuery(e.target.value); setOpen(true) }}
          onFocus={() => setOpen(true)}
          onKeyDown={e => { if (e.key === 'Escape') setOpen(false) }}
          disabled={disabled}
          placeholder="Chercher un joueur…"
          className="w-full px-4 py-3 pr-11 rounded-xl font-body text-[15px] text-primary placeholder:text-muted bg-elevated border border-outline focus:border-soft focus:outline-none transition-colors duration-150 caret-accent disabled:opacity-45 disabled:cursor-not-allowed"
        />
        <svg className="absolute right-3.5 top-1/2 -translate-y-1/2 text-muted pointer-events-none" width="16" height="16" viewBox="0 0 16 16" fill="none">
          <circle cx="7" cy="7" r="5" stroke="currentColor" strokeWidth="1.5" />
          <path d="M11 11L14 14" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" />
        </svg>
      </div>

      {open && suggestions.length > 0 && (
        <div
          className="absolute top-[calc(100%+6px)] left-0 right-0 bg-surface border border-outline rounded-xl overflow-hidden z-50 p-1"
          style={{ boxShadow: '0 8px 24px rgba(0,0,0,0.4)' }}
        >
          {suggestions.map(player => (
            <button
              key={player.id}
              onMouseDown={() => select(player)}
              className="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-elevated transition-colors duration-100 cursor-pointer text-left"
            >
              <Avatar id={player.id} pseudo={player.pseudo} avatarUrl={player.avatarUrl} size={32} />
              <span className="font-body font-semibold text-[15px] text-primary flex-1">{player.pseudo}</span>
              <span className="font-body text-xs text-soft">{player.game}</span>
            </button>
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/matedle/GuessInput.tsx
git commit -m "feat: GuessInput autocomplete with avatar dropdown"
```

---

## Task 11: Game state hook

**Files:**
- Create: `hooks/useMatedleGame.ts`

- [ ] **Step 1: Create `hooks/useMatedleGame.ts`**

```ts
import { useState, useEffect, useCallback } from 'react'
import { players as allPlayers } from '@/lib/players'
import { compareGuess } from '@/lib/matedle/game-logic'
import { getDailyPlayer, getTodayString, getDayNumber } from '@/lib/matedle/daily'
import { buildShareText } from '@/lib/matedle/share'
import type { GameState, Player } from '@/lib/types'

const MAX_GUESSES = 8

function loadState(key: string): GameState | null {
  try {
    const raw = typeof window !== 'undefined' ? localStorage.getItem(key) : null
    return raw ? (JSON.parse(raw) as GameState) : null
  } catch {
    return null
  }
}

function saveState(key: string, state: GameState) {
  try {
    localStorage.setItem(key, JSON.stringify(state))
  } catch {}
}

export function useMatedleGame() {
  const todayStr = getTodayString()
  const storageKey = `matedle-${todayStr}`
  const dayNumber = getDayNumber(todayStr)
  const target = getDailyPlayer(allPlayers, todayStr)

  const [state, setState] = useState<GameState>({
    guesses: [],
    status: 'playing',
    targetId: target.id,
  })
  const [hydrated, setHydrated] = useState(false)

  useEffect(() => {
    const saved = loadState(storageKey)
    if (saved && saved.targetId === target.id) setState(saved)
    setHydrated(true)
  }, [storageKey, target.id])

  const submitGuess = useCallback(
    (guess: Player) => {
      setState(prev => {
        if (prev.status !== 'playing') return prev
        const result = compareGuess(guess, target)
        const guesses = [...prev.guesses, result]
        const won = guess.id === target.id
        const lost = !won && guesses.length >= MAX_GUESSES
        const next: GameState = {
          guesses,
          status: won ? 'won' : lost ? 'lost' : 'playing',
          targetId: target.id,
        }
        saveState(storageKey, next)
        return next
      })
    },
    [target, storageKey],
  )

  const share = useCallback(() => {
    const text = buildShareText(state, dayNumber)
    navigator.clipboard.writeText(text).catch(() => {})
  }, [state, dayNumber])

  const eligiblePlayers = allPlayers.filter(p => !p.isStaff)

  return { state, hydrated, target, submitGuess, share, dayNumber, eligiblePlayers }
}
```

- [ ] **Step 2: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add hooks/useMatedleGame.ts
git commit -m "feat: useMatedleGame hook with localStorage hydration"
```

---

## Task 12: Result modal

**Files:**
- Create: `components/matedle/ResultModal.tsx`

- [ ] **Step 1: Create `components/matedle/ResultModal.tsx`**

```tsx
'use client'
import { useEffect, useState } from 'react'
import { Avatar } from '@/components/ui/Avatar'
import { Button } from '@/components/ui/Button'
import { getTimeUntilMidnight, formatCountdown } from '@/lib/matedle/daily'
import type { Player, GameStatus } from '@/lib/types'

type ResultModalProps = {
  status: GameStatus
  target: Player
  guessCount: number
  onShare: () => void
}

export function ResultModal({ status, target, guessCount, onShare }: ResultModalProps) {
  const [countdown, setCountdown] = useState(() => formatCountdown(getTimeUntilMidnight()))
  const [copied, setCopied] = useState(false)
  const isWin = status === 'won'

  useEffect(() => {
    const id = setInterval(() => setCountdown(formatCountdown(getTimeUntilMidnight())), 1000)
    return () => clearInterval(id)
  }, [])

  function handleShare() {
    onShare()
    setCopied(true)
    setTimeout(() => setCopied(false), 2000)
  }

  return (
    <div
      className="fixed inset-0 z-50 flex items-center justify-center p-6"
      style={{ backgroundColor: 'rgba(7, 10, 18, 0.85)' }}
    >
      <div className="w-full max-w-[400px] bg-surface border border-outline rounded-[20px] p-8 flex flex-col gap-6">
        {/* Header */}
        <div className="flex flex-col items-center gap-3 text-center">
          {isWin ? (
            <svg width="40" height="40" viewBox="0 0 24 24" fill="none">
              <circle cx="12" cy="12" r="10" stroke="#22c55e" strokeWidth="2" />
              <path d="M8 12l3 3 5-5" stroke="#22c55e" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />
            </svg>
          ) : (
            <svg width="40" height="40" viewBox="0 0 24 24" fill="none">
              <circle cx="12" cy="12" r="10" stroke="#3E4A60" strokeWidth="2" />
              <path d="M15 9l-6 6M9 9l6 6" stroke="#3E4A60" strokeWidth="2" strokeLinecap="round" />
            </svg>
          )}
          <h2 className={`font-heading font-bold text-2xl uppercase tracking-wide ${isWin ? 'text-primary' : 'text-soft'}`}>
            {isWin ? 'Gagné !' : 'Perdu'}
          </h2>
          <p className="font-body text-base text-soft">
            {isWin
              ? `Trouvé en ${guessCount} tentative${guessCount > 1 ? 's' : ''}`
              : <>C&apos;était <strong className="text-primary font-bold">{target.pseudo}</strong></>}
          </p>
        </div>

        {/* Avatar */}
        <div className="flex justify-center">
          <Avatar id={target.id} pseudo={target.pseudo} avatarUrl={target.avatarUrl} size={80} />
        </div>

        {/* Stats */}
        <div className="flex flex-col gap-2">
          <div className="flex items-center justify-between px-3.5 py-2.5 bg-elevated rounded-xl">
            <span className="font-body text-[13px] text-soft">Score</span>
            <span className="font-heading font-bold text-[15px] text-primary">
              {isWin ? `${guessCount}/8` : 'X/8'}
            </span>
          </div>
          <div className="flex items-center justify-between px-3.5 py-2.5 bg-elevated rounded-xl">
            <span className="font-body text-[13px] text-soft">Prochain Matedle</span>
            <span className="font-heading font-bold text-[13px] text-muted tabular-nums">{countdown}</span>
          </div>
        </div>

        {/* Actions */}
        <Button variant="secondary" className="w-full justify-center" onClick={handleShare}>
          {copied ? 'Copié !' : 'Partager'}
        </Button>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/matedle/ResultModal.tsx
git commit -m "feat: ResultModal with countdown timer and share action"
```

---

## Task 13: MatedleGame assembly

**Files:**
- Create: `components/matedle/MatedleGame.tsx`

- [ ] **Step 1: Create `components/matedle/MatedleGame.tsx`**

```tsx
'use client'
import { useMatedleGame } from '@/hooks/useMatedleGame'
import { GuessInput } from '@/components/matedle/GuessInput'
import { GuessRow } from '@/components/matedle/GuessRow'
import { AttemptDots } from '@/components/matedle/AttemptDots'
import { ResultModal } from '@/components/matedle/ResultModal'

export function MatedleGame() {
  const { state, hydrated, target, submitGuess, share, eligiblePlayers } = useMatedleGame()

  if (!hydrated) return null

  const usedIds = state.guesses.map(g => g.player.id)
  const isOver = state.status !== 'playing'

  return (
    <div className="flex flex-col items-center gap-6 w-full">
      <AttemptDots total={8} used={state.guesses.length} status={state.status} />

      {state.guesses.length > 0 && (
        <div className="flex flex-col gap-2 w-full">
          {state.guesses.map((guess, i) => (
            <GuessRow key={guess.player.id} guess={guess} rowIndex={i} />
          ))}
        </div>
      )}

      {!isOver && (
        <GuessInput
          players={eligiblePlayers}
          usedIds={usedIds}
          onGuess={submitGuess}
          disabled={false}
        />
      )}

      {isOver && (
        <ResultModal
          status={state.status}
          target={target}
          guessCount={state.guesses.length}
          onShare={share}
        />
      )}
    </div>
  )
}
```

- [ ] **Step 2: Verify TypeScript**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/matedle/MatedleGame.tsx
git commit -m "feat: MatedleGame — assembles game loop with input, grid, and modal"
```

---

## Task 14: Matedle route & end-to-end check

**Files:**
- Create: `app/(games)/matedle/page.tsx`

- [ ] **Step 1: Create `app/(games)/matedle/page.tsx`**

```tsx
import { BackButton } from '@/components/matedle/BackButton'
import { MatedleGame } from '@/components/matedle/MatedleGame'

export const metadata = { title: 'Matedle — Mateverse' }

export default function MatedelePage() {
  return (
    <main className="min-h-screen px-6 py-8">
      <div className="max-w-[640px] mx-auto">
        <div className="relative flex items-center justify-center mb-8">
          <div className="absolute left-0">
            <BackButton />
          </div>
          <h1 className="font-heading font-bold text-[32px] uppercase tracking-widest text-accent">
            MATEDLE
          </h1>
        </div>
        <MatedleGame />
      </div>
    </main>
  )
}
```

- [ ] **Step 2: Full build check**

```bash
npm run build
```

Expected: no TypeScript errors, no build errors. Warnings about img tags are acceptable.

- [ ] **Step 3: Manual end-to-end test**

```bash
npm run dev
```

Walk through the full game flow:
1. Open `http://localhost:3000` — hub loads, MATE**VERSE** title visible, 3 cards
2. Click "Matedle" card (01) — navigates to `/matedle`
3. `MATEDLE` title in accent red, BackButton top-left, 8 empty dots
4. Type a player name in the input — dropdown shows avatar + pseudo + game
5. Click/Enter a suggestion — row appears with 7 animated cards (correct/close/wrong colors)
6. First dot turns grey, active dot advances
7. Guess the correct player — modal appears: "Gagné !", avatar, score, countdown
8. Click "Partager" — clipboard receives emoji grid + `mateverse.gg/matedle`
9. Refresh page — state rehydrates from localStorage, game already won
10. Click "Hub" button — returns to hub

- [ ] **Step 4: Run all tests one last time**

```bash
npm test
```

Expected: all tests pass.

- [ ] **Step 5: Final commit**

```bash
git add "app/(games)/matedle/page.tsx"
git commit -m "feat: Matedle route — complete MVP with hub + daily guessing game"
```
