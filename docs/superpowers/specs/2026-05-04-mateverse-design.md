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

### Principes

Dark, premium, propre. **Zéro glow/neon.** La hiérarchie passe par l'opacité, la couleur de surface et les bordures — jamais par des effets lumineux. L'accent `#FF005C` est réservé aux actions primaires et éléments de marque : il ne couvre jamais de grandes zones.

### Tokens CSS (Tailwind v4 `@theme inline` dans `globals.css`)

```css
--color-accent:   #FF005C;   /* CTA, dot actif, bande top card */
--color-accent2:  #00C8FF;   /* accents informatifs secondaires */
--color-bg:       #070A12;   /* fond de page */
--color-surface:  #0D1220;   /* cards, panels, modal */
--color-elevated: #141B2A;   /* inputs, dropdown items, cellules */
--color-outline:  #1C2540;   /* bordures neutres */
--color-primary:  #E8ECF4;   /* texte principal */
--color-soft:     #7A8499;   /* labels, descriptions secondaires */
--color-muted:    #3E4A60;   /* placeholders, disabled, décoratif */
--color-correct:  #22c55e;
--color-close:    #f59e0b;

--duration-fast:   100ms;
--duration-base:   150ms;
--duration-medium: 200ms;
--ease-out: cubic-bezier(0.16, 1, 0.3, 1);
```

### Couches de background

| Élément | Token |
|---|---|
| `<body>` / page | `bg` `#070A12` |
| GameCard, modal card | `surface` `#0D1220` |
| Input, cellules grille, dropdown items | `elevated` `#141B2A` |
| Dropdown container | `surface` `#0D1220` (contraste avec l'input) |
| Modal backdrop | `bg` à `opacity: 0.85` |

### Hiérarchie des couleurs de texte

| Token | Usage concret |
|---|---|
| `text-primary` `#E8ECF4` | Titres, valeurs de cellule correct/close, pseudo dans suggestion, stats modal |
| `text-soft` `#7A8499` | Labels de colonnes, descriptions GameCard, numéro "01", dos de tentatives |
| `text-muted` `#3E4A60` | Placeholder input, disabled, compteur dénominateur, countdown |

### Typographie

**Syne** (`font-heading`) — toujours `uppercase` + `letter-spacing`. Headings, titres de jeu, boutons, badges.

**DM Sans** (`font-body`) — casse naturelle. Corps, suggestions, descriptions, valeurs de cellule.

#### Scale

| Taille | Valeur | Usage |
|---|---|---|
| `text-xs` | 10px | Labels colonnes, numéro jeu, micro-badges |
| `text-sm` | 12px | Back button, badges, sous-labels |
| `text-base` | 14px | Corps de texte, descriptions, stats modal |
| `text-md` | 15px | Input, suggestions, lecture courante |
| `text-lg` | 18px | Titres secondaires |
| `text-xl` | 22px | Titres GameCard |
| `text-2xl` | 24px | Titres modal |
| `text-3xl` | 32px | Titre MATEDLE nav |
| `text-4xl` | 44px | Titre MATE/VERSE hub |

### Bordures

Utiliser `outline` (`#1C2540`) autour des : GameCards, inputs, dropdown, modal, dos de cellules.  
**Pas de bordure** sur : bouton Primary (fond suffit), dots, éléments flottant sur `bg`.

#### Border radius par composant

| Composant | Radius |
|---|---|
| GameCard | `16px` |
| Modal card | `20px` |
| Input, dropdown | `10–12px` |
| Boutons, back button, suggestion item | `8px` |
| Badge pill (JOUER, SOON) | `9999px` |
| GuessCell | `12px` |
| Avatar | `12px` |
| Attempt dot | `9999px` |

### Boutons

**Primary** — fond `#FF005C`, hover `#D4004D`, active `#B3003F` + `scale(0.98)`, disabled `opacity: 0.35`. Police Syne uppercase.

**Secondary (ghost)** — fond transparent, border `outline`, hover `border #7A8499` + `bg elevated`, active `bg #1C2540` + `scale(0.98)`. Police Syne uppercase.

**Danger** — fond transparent, couleur et border `#FF005C` à `opacity: 0.7`, hover `opacity: 1` + `bg rgba(255,0,92,0.08)`.

### Back button

Composant `BackButton` : icône SVG flèche gauche + label "Hub". Fond transparent, border `outline`, couleur `text-soft`. Hover : `text-primary` + `border #3E4A60` + `bg elevated`. Syne 12px uppercase. Positionné en haut à gauche de la page jeu.

### Input & autocomplete

Input : `bg elevated`, border `outline`, focus `border #7A8499`, caret `#FF005C`, placeholder `text-muted`. Icône loupe à droite.  
Dropdown : `bg surface`, border `outline`, `border-radius 12px`, `box-shadow 0 8px 24px rgba(0,0,0,0.4)`. Suggestion item : avatar 32px + pseudo `text-primary` + jeu `text-soft` + hover `bg elevated`.

### GameCard (hub)

`bg surface`, border `outline`, `border-radius 16px`, `padding 28px 24px`. Hover : `border #3E4A60` + `translateY(-2px)` + bande accent 2px en `::before` opacity 1. Badge JOUER : pill `bg accent` Syne 11px. Badge SOON : pill transparent border `outline` `text-muted`.

### GuessCell (Matedle)

`border-radius 12px`, `min-height 64px`, DM Sans 12px bold, animation Framer Motion flip/pop séquentiel.

| État | Fond | Texte | Border |
|---|---|---|---|
| wrong | `#141B2A` | `#7A8499` | `#1C2540` |
| correct | `#166534` | `#E8ECF4` | `#22c55e` |
| close | `#78350f` | `#E8ECF4` | `#f59e0b` |

Pas de glow sur aucun état.

### Attempt dots (8 dots)

`width/height 8px`, `border-radius 9999px`. États :

| État | Couleur |
|---|---|
| empty (non joué) | `#1C2540` |
| used (joué, mauvaise rép.) | `#3E4A60` |
| active (en cours) | `#FF005C` + `scale(1.25)` |
| correct (victoire) | `#22c55e` |

Pas de `box-shadow`. La couleur sur fond `#070A12` est suffisante.

### Modal fin de partie

Backdrop `bg #070A12` à `opacity 0.85`. Card `bg surface`, border `outline`, `border-radius 20px`, `padding 32px 28px`, `max-width 400px`.

| | Victoire | Défaite |
|---|---|---|
| Icône | SVG trophée `#22c55e` | SVG ✕ `#3E4A60` |
| Titre | "GAGNÉ !" `text-primary` | "PERDU" `text-soft` |
| CTA | btn-secondary "Partager" | btn-secondary "Demain" |

Stats dans des blocs `bg elevated`, `border-radius 10px`.

### Espacement

Grille de 4px. Espaces fréquents : `gap-2 (8px)`, `gap-3 (12px)`, `p-4 (16px)`, `p-6 (24px)`, `p-8 (32px)`.  
`max-width` contenu jeu : `640px`. `max-width` page hub : `1200px`.

---

## 5. Modèle de données

### `Player` (`lib/types.ts`)

```ts
type Game =
  | "valorant" | "valorant-gc" | "cs2" | "lol"
  | "fortnite" | "rocket-league" | "age-of-empires"
  | "tft" | "fighting-games" | "call-of-duty"

type Player = {
  id: string              // slug kebab-case unique, ex: "cs2-alex"
  pseudo: string          // nom affiché, ex: "alex"
  fullName?: string       // nom civil complet
  game: Game
  role: string            // rôle in-game ou staff : "IGL" | "AWPer" | "Coach" | "Manager" | …
  isStaff: boolean        // true pour coachs, analystes, managers
  nationality: string     // nom complet, ex: "Spain"
  flag: string            // emoji drapeau, ex: "🇪🇸"
  age?: number
  yearJoined?: number
  isActive: boolean       // false = équipe dissoute ou benché
  isIGL: boolean
  avatarUrl?: string      // URL image (owcdn.net pour Valorant, null pour sections sans photo)
  jerseyNumber?: number
}
```

**Note Matedle :** pour le MVP, seuls les **joueurs** (`isStaff: false`) participent au jeu. Le staff peut être ajouté en v2 si souhaité.

### Roster complet (`lib/players.ts`)

**~55 entrées** — joueurs + staff, actifs + dissous. Source : Liquipedia + VLR.gg (mai 2026).

#### Valorant VCT EMEA — 5 joueurs + 5 staff (actifs)

| pseudo | Nationalité | Rôle | Arrivée | IGL | Staff |
|---|---|---|---|---|---|
| starxo | 🇵🇱 Pologne | IGL | 2025 | ✓ | |
| bipo | 🇮🇹 Italie | Player | 2025 | | |
| GLYPH | 🇵🇭 Philippines | Player | 2025 | | |
| marteen | 🇨🇿 Tchéquie | Player | 2025 | | |
| Minny | 🇨🇿 Tchéquie | Player | 2024 | | |
| pakko | 🇷🇸 Serbie | Head Coach | 2025 | | ✓ |
| KUNDIKUNDI | 🇫🇮 Finlande | Assistant Coach | 2025 | | ✓ |
| Mavera | 🇹🇷 Turquie | Assistant Coach | 2026 | | ✓ |
| ManyFender | 🇫🇷 France | Manager | 2025 | | ✓ |
| Luinwes | 🇹🇷 Turquie | Head of Division | 2025 | | ✓ |

#### Valorant Game Changers — 5 joueurs + 3 staff (actifs)

| pseudo | Nationalité | Rôle | Arrivée | IGL | Staff |
|---|---|---|---|---|---|
| Nami | 🇩🇿 Algérie | IGL | 2026 | ✓ | |
| berryx | 🇹🇷 Turquie | Player | 2026 | | |
| Marti | 🇵🇱 Pologne | Player | 2026 | | |
| tokameite | 🇷🇺 Russie | Player | 2026 | | |
| wens | 🇹🇷 Turquie | Player | 2026 | | |
| Ex6TenZ | 🇧🇪 Belgique | Head Coach | 2026 | | ✓ |
| iDex | 🇧🇪 Belgique | Assistant Coach | 2026 | | ✓ |
| Mel | 🇫🇷 France | Content Creator | 2026 | | ✓ |

#### CS2 — 5 joueurs + 2 staff (actifs)

| pseudo | Nationalité | Rôle | Arrivée | IGL | Staff |
|---|---|---|---|---|---|
| alex | 🇪🇸 Espagne | IGL | 2025 | ✓ | |
| dav1g | 🇪🇸 Espagne | Rifler | 2025 | | |
| MartinezSa | 🇪🇸 Espagne | AWPer | 2025 | | |
| mopoz | 🇪🇸 Espagne | Entry Fragger | 2025 | | |
| sausoL | 🇪🇸 Espagne | Support | 2025 | | |
| repk3ys | 🇪🇸 Espagne | Assistant Coach | 2025 | | ✓ |
| deLonge | 🇪🇸 Espagne | Head Coach | 2025 | isActive:false (benché avr. 2026) | ✓ |

#### Fortnite — 5 joueurs (actifs)

| pseudo | Nationalité | Arrivée |
|---|---|---|
| Vanyak3kk | 🇺🇦 Ukraine | 2024 |
| Akiira | 🇫🇷 France | 2024 |
| Merstach | 🇱🇻 Lettonie | 2024 |
| MariusCOW | 🇩🇰 Danemark | 2025 |
| Kurama | 🇫🇷 France | 2026 |

#### Rocket League — 3 joueurs + 3 staff (actifs)

| pseudo | Nationalité | Rôle | Staff |
|---|---|---|---|
| Archie | 🏴󠁧󠁢󠁥󠁮󠁧󠁿 Angleterre | Player | |
| nass | 🇲🇦 Maroc | Player | |
| Oski | 🇵🇱 Pologne | Player | |
| Snaski | 🇩🇰 Danemark | Coach | ✓ |
| AzoX | 🇫🇷 France | Manager | ✓ |
| itachi | 🇲🇦 Maroc | Content Creator | ✓ |

#### Age of Empires — 1 joueur + 1 staff (actifs)

| pseudo | Nationalité |
|---|---|
| MarineLorD | 🇫🇷 France |
| Elyona | 🇫🇷 France (Manager) |

#### TFT — 2 joueurs (actifs)

| pseudo | Nationalité | Arrivée |
|---|---|---|
| L3SCoco | 🇫🇷 France | 2023 |
| Jedusor | 🇫🇷 France | 2025 |

#### Fighting Games — 1 joueur + 1 CC (actifs)

| pseudo | Nationalité | Rôle |
|---|---|---|
| Wawa | 🇫🇷 France | Player |
| RZA | 🇫🇷 France | Content Creator |

#### LoL — dissous le 07/11/2025 (isActive: false)

5 joueurs + 6 staff — Empyros, Zicssi, Eika, Comp, Erdote + GotoOne, Nalkya, Lounet, Krakmo, Doigby, Skyyart.

#### Call of Duty — dissous le 16/08/2024 (isActive: false)

4 joueurs + 1 coach — Harry, Bance, Cobra, Denza + MarkyB.

---

**Sections sans roster confirmé :** Warzone (inclus dans CoD), pas d'équipe R6.

#### Avatars

Photos disponibles (owcdn.net) pour les **10 joueurs Valorant + GC** actifs. Toutes les autres sections : `avatarUrl` absent → fallback initiales CSS.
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

- Titre split : `MATE` (texte normal `text-primary`) + `VERSE` (couleur `accent #FF005C`, pas de glow)
- Sous-titre : "La plateforme de mini-jeux Gentle Mates"
- Grid de `GameCard` : numéro `01`, nom, description courte, bouton `JOUER`
- Cartes futures affichées en état `SOON` (grisées, non cliquables)
- Background dot-grid, pas de navigation complexe

---

## 8. UI — Matedle (`/matedle`)

### Header
- Bouton retour hub : composant `BackButton` avec icône SVG flèche gauche + label "Hub", bg `surface`, border `outline`, border-radius `rounded-lg`, hover `bg-elevated`. Pas de texte brut `←`.
- Titre `MATEDLE` centré (Syne, pas de glow — accent color `#FF005C`, font-weight bold)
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
- Bouton "Partager" copie `buildShareText()` dans le clipboard. Le texte inclut un lien vers la page du jeu (ex: `https://mateverse.gg/matedle`) pour que les gens puissent cliquer directement depuis les réseaux sociaux.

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
