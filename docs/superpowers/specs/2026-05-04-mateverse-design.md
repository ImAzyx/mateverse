# Mateverse — Design Spec

**Date:** 2026-05-04  
**Scope:** Hub d'accueil + jeu Matedle (v1 MVP)

---

## 1. Vision

Mateverse est une plateforme communautaire de mini-jeux autour du club esport **Gentle Mates**. Le MVP lance le hub + un premier jeu : **Matedle**, un jeu de devinettes quotidien inspiré de Wordle où le joueur doit identifier un membre du roster en 8 tentatives maximum grâce à des indices par colonnes.

La plateforme est conçue pour accueillir d'autres jeux à l'avenir sans refactoring majeur.

---

## 2. Stack

| Couche | Technologie |
|---|---|
| Framework | Next.js 15 (App Router) |
| Langage | TypeScript strict |
| Styles | Tailwind CSS v4 (`@theme inline`) |
| Animations | Framer Motion |
| State | useState + localStorage (Zustand disponible pour v2) |
| Fonts | Syne (headings) + DM Sans (body) via next/font |
| Déploiement | Vercel |
| Données | Fichiers TypeScript locaux (pas de DB) |

---

## 3. Structure de fichiers

```
app/
  layout.tsx                  — layout global (fonts, metadata, background)
  page.tsx                    — hub d'accueil
  (games)/
    matedle/
      page.tsx                — page Matedle

components/
  ui/                         — composants partagés (Button, Badge, Input…)
  hub/
    GameCard.tsx              — carte de jeu sur le hub
  matedle/
    MatedleGame.tsx           — composant principal (client component)
    GuessInput.tsx            — input avec autocomplete dropdown
    GuessRow.tsx              — une tentative = rangée de 7 cartes
    GuessCard.tsx             — carte individuelle (icône + valeur + couleur)
    AttemptDots.tsx           — 8 dots de progression

lib/
  types.ts                    — interfaces TypeScript globales
  players.ts                  — roster Gentle Mates (données locales)
  matedle/
    game-logic.ts             — compareGuess(), résultat par colonne
    daily.ts                  — getDailyPlayer(), getTodayString(), getTimeUntilMidnight()
    share.ts                  — buildShareText() pour partage emoji

hooks/
  useMatedleGame.ts           — orchestration state, localStorage hydration

public/
  avatars/[player-id].webp    — avatars 400×400px (fallback : initiales CSS)
```

---

## 4. Design system

### Tokens (Tailwind v4 `@theme inline` dans `globals.css`)

| Token | Valeur | Usage |
|---|---|---|
| `--color-accent` | `#FF005C` | CTA, glow, bordures actives |
| `--color-accent2` | `#00C8FF` | Accents secondaires |
| `--color-bg` | `#070A12` | Background global |
| `--color-surface` | `#0D1220` | Cards, panels |
| `--color-elevated` | `#141B2A` | Inputs, dropdowns |
| `--color-outline` | `#1C2540` | Bordures neutres |
| `--color-primary` | `#E8ECF4` | Texte principal |
| `--color-muted` | `#3E4A60` | Texte désactivé |
| `--color-soft` | `#7A8499` | Texte secondaire |
| `--color-correct` | `#22c55e` | Colonne correcte (vert) |
| `--color-close` | `#f59e0b` | Colonne proche (orange) |

### Typographie

- **Syne** — headings (`font-heading`), utilisé pour les titres de page et labels de colonnes
- **DM Sans** — body (`font-body`), utilisé pour tout le texte courant

### Background global

Dot-grid radial subtil sur `#070A12` défini en CSS dans `body` pour l'atmosphère jeu.

### Utilitaires custom

- `.text-glow-accent` — neon pink text-shadow
- `.attempt-dot-used` — dot rempli (pink glow)
- `.attempt-dot-empty` — dot vide (outline)
- `.cell-correct` — fond vert avec glow
- `.cell-close` — fond orange avec glow
- `.cell-wrong` — fond gris foncé flat

---

## 5. Modèle de données

### `Player` (`lib/types.ts`)

```ts
type Player = {
  id: string          // slug kebab-case, ex: "zywoo"
  pseudo: string      // nom affiché, ex: "ZywOo"
  game: string        // "CS2" | "Valorant" | "R6S" | …
  role: string        // "AWPer" | "IGL" | "Duelist" | "Support" | …
  nationality: string // code ISO 3166-1 alpha-2, ex: "FR"
  age: number
  yearJoined: number  // année d'arrivée dans le club
  isActive: boolean   // toujours dans le club
  isIGL: boolean      // shot-caller de l'équipe
}
```

### Résultat de comparaison (`lib/types.ts`)

```ts
type ColumnResult = "correct" | "close" | "wrong"

type GuessResult = {
  player: Player
  columns: {
    game: ColumnResult
    role: ColumnResult
    nationality: ColumnResult
    age: ColumnResult
    yearJoined: ColumnResult
    isActive: ColumnResult
    isIGL: ColumnResult
  }
}
```

### State de partie (`lib/types.ts`)

```ts
type GameState = {
  guesses: GuessResult[]
  status: "playing" | "won" | "lost"
  targetId: string
}
```

Clé localStorage : `matedle-YYYY-MM-DD`

---

## 6. Logique de jeu

### `compareGuess(guess: Player, target: Player): GuessResult`

Règles de comparaison par colonne :

| Colonne | Correct | Close | Wrong |
|---|---|---|---|
| JEU | Identique | — | Différent |
| RÔLE | Identique | — | Différent |
| NATIONALITÉ | Identique | Même région géographique | Différent |
| ÂGE | Identique | ±2 ans | >2 ans d'écart |
| ARRIVÉE | Identique | ±1 an | >1 an d'écart |
| ACTIF | Identique | — | Différent |
| IGL | Identique | — | Différent |

Régions pour NATIONALITÉ : Europe de l'Ouest · Europe de l'Est · Amérique du Nord · Amérique Latine · Asie · Océanie

### `getDailyPlayer(players: Player[]): Player`

Hash de la date `YYYY-MM-DD` en index modulo longueur du roster. Même joueur pour tous les utilisateurs le même jour. Reset à minuit heure locale.

### `buildShareText(state: GameState): string`

Format :
```
MATEDLE #42 — 3/8
🟩🟨⬛🟩🟩🟩🟩
🟩🟩⬛🟩🟩🟩🟩
🟩🟩🟩🟩🟩🟩🟩
[URL à confirmer]
```

---

## 7. UI — Hub (`/`)

- Titre split : `MATE` (texte normal) + `VERSE` (`text-glow-accent`)
- Sous-titre : "La plateforme de mini-jeux Gentle Mates"
- Grid de `GameCard` : numéro `01`, nom, description courte, bouton `JOUER`
- Cartes futures affichées en état `BIENTÔT` (grisées, non cliquables)
- Background dot-grid, pas de navigation complexe

---

## 8. UI — Matedle (`/matedle`)

### Header
- Bouton `←` (rounded-lg, border, retour hub)
- Titre `MATEDLE` centré (Syne, glow accent)
- Rangée de 8 `AttemptDots` (remplis au fil des tentatives)

### Input autocomplete
- Champ texte filtrant les pseudos du roster en temps réel
- Dropdown avec avatar + pseudo pour chaque suggestion
- Soumission : Enter ou clic sur une suggestion
- Joueurs déjà soumis exclus des suggestions

### Grille de tentatives
- Les rangées apparaissent du haut vers le bas à chaque soumission
- Chaque rangée = 7 `GuessCard` avec animation Framer Motion (flip/pop séquentiel)
- `GuessCard` : icône de colonne en haut, valeur au centre, couleur de fond selon résultat
- Rangées vides non affichées (contrairement à Wordle)

### Fin de partie
- Modal overlay centré
- Victoire : avatar du joueur trouvé + "Bravo ! X/8" + countdown jusqu'au prochain Matedle
- Défaite : "C'était [pseudo]" + avatar + countdown
- Bouton "Partager" copie `buildShareText()` dans le clipboard

---

## 9. Avatars

- Convention : `/public/avatars/[player-id].webp`, 400×400px
- Fallback si fichier absent : avatar CSS avec initiales du pseudo, fond coloré basé sur un hash de l'id (hue rotatif)
- Les avatars réels seront fournis par l'utilisateur ultérieurement

---

## 10. Ce qui est hors scope (MVP)

- Authentification (Discord OAuth planifié v2)
- Classements / scores persistants en DB
- Historique des parties sur plusieurs jours
- Autres jeux que Matedle
- Internationalisation
