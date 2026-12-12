---
name: "ApprendreBien — Gaming Revision OS"
description: "Système de design sombre néon, glassmorphism et haute lisibilité pour la plateforme éducative gamifiée ApprendreBien."
---

## Overview

**ApprendreBien** (« Révise comme un gamer, réussis comme un champion. ») fusionne l'énergie des interfaces e-sport (Valorant, Discord, Steam) avec la clarté pédagogique et la boucle de récompense immédiate de Duolingo. Conçu pour les élèves de collège et lycée ainsi que leurs enseignants, l'interface privilégie un thème sombre immersif par défaut (`#0B0F1A`) ponctué d'accents néon à fort contraste, de cartes en glassmorphism (`#121829` translucide), d'états actifs lumineux (glow) et de micro-interactions nettes.

- **Style :** Dark Gaming Glassmorphism + High-Contrast HUD.
- **Public :** Élèves (11–18 ans) et enseignants, mobile-first (360px à 1920px).
- **Accessibilité :** WCAG AA strict (contraste >= 4.5:1 sur tout texte fonctionnel, focus clavier visible, support `prefers-reduced-motion`).

## Colors

Les couleurs de marque néon sont conservées à l'identique comme jetons dédiés (`neon-violet`, `neon-cyan`, `neon-green`, `neon-amber`, `neon-pink`, `void-bg`, `card-surface`), tandis que les rôles sémantiques `dark:` (défaut) et `light:` (optionnel) garantissent un contraste WCAG AA sur chaque paire `<role>` / `on-<role>`.

- **Primary (Violet Néon) :** Actions principales, progression XP, focus actif.
- **Secondary (Cyan Électrique) :** Duels temps réel, mode Focus, indicateurs de rang.
- **Success (Vert Victoire) :** Quêtes terminées, bonnes réponses, séries (streaks).
- **Warning (Ambre Légendaire) :** Badges rares, alertes d'échéance, combos.
- **Tertiary (Rose Critique) :** Événements spéciaux, défis amis, alertes urgentes.

```yaml
colors:
  neon-violet: "#8B5CF6"
  neon-cyan: "#22D3EE"
  neon-green: "#22C55E"
  neon-amber: "#F59E0B"
  neon-pink: "#EC4899"
  void-bg: "#0B0F1A"
  card-surface: "#121829"
  dark:
    surface: "#0B0F1A"
    on-surface: "#EEF0FF"
    surface-card: "#121829"
    on-surface-card: "#DFE2F2"
    surface-elevated: "#171B27"
    on-surface-muted: "#A7ABBA"
    primary: "#8B5CF6"
    on-primary: "#0B0F1A"
    primary-container: "#3C0091"
    on-primary-container: "#E9DDFF"
    secondary: "#22D3EE"
    on-secondary: "#001F25"
    secondary-container: "#004E5A"
    on-secondary-container: "#A2EEFF"
    tertiary: "#EC4899"
    on-tertiary: "#3E0022"
    success: "#22C55E"
    on-success: "#002109"
    warning: "#F59E0B"
    on-warning: "#2A1700"
    error: "#FF5449"
    on-error: "#410002"
    outline: "#434653"
    outline-variant: "#2C303C"
  light:
    surface: "#F6F7FB"
    on-surface: "#0B0F1A"
    surface-card: "#FFFFFF"
    on-surface-card: "#171B27"
    surface-elevated: "#EEF0FF"
    on-surface-muted: "#434653"
    primary: "#6D3BD7"
    on-primary: "#FFFFFF"
    primary-container: "#E9DDFF"
    on-primary-container: "#23005C"
    secondary: "#006877"
    on-secondary: "#FFFFFF"
    secondary-container: "#D4F7FF"
    on-secondary-container: "#001F25"
    tertiary: "#B4136D"
    on-tertiary: "#FFFFFF"
    success: "#006E2F"
    on-success: "#FFFFFF"
    warning: "#855300"
    on-warning: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    outline: "#737785"
    outline-variant: "#DFE2F2"
```

## Typography

Système typographique à trois voix : **Orbitron** pour les titres héroïques, niveaux et compteurs de score ; **Rajdhani** pour les en-têtes de cartes, onglets et libellés d'interface ; **Inter** pour le corps de texte et les questions de quiz, assurant une lisibilité parfaite dès 360px.

Icons: Lucide

```yaml
typography:
  display-lg:
    fontFamily: "Orbitron"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Orbitron"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Rajdhani"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Rajdhani"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Rajdhani"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0.2px
  title-md:
    fontFamily: "Rajdhani"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Rajdhani"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

Grille fluide **12 colonnes** sur desktop (conteneur max `1440px` avec sidebar fixe `256px` repliable) et **4 colonnes** sur mobile (`360px`–`767px`) avec barre de navigation basse fixe (`64px` + safe-area). Échelle stricte sur base `4px` / `8px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 20px
```

## Elevation & Depth

La profondeur repose sur des couches tonales sombres (`#0B0F1A` → `#121829` → `#171B27`) combinées à un **glassmorphism** léger (`backdrop-blur-md` et fond semi-transparent `rgba(18, 24, 41, 0.78)`), des bordures fines (`1px solid rgba(255, 255, 255, 0.08)`), et un halo lumineux (**glow**) réservé aux éléments actifs, sélectionnés ou en cours de progression (barre d'XP, bouton principal, duel en direct).

## Shapes

Langage géométrique cohérent autour d'un rayon de carte standard de **16px** (`rounded-lg`), adouci par des boutons à **12px** (`rounded-md`) et des badges/pilules entièrement arrondis (`9999px`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Mouvement vif et réactif inspiré du HUD gaming : retours de clic en `100ms`, ouvertures de modales et tiroirs en `220ms` avec décélération nette, et animations dédiées pour la barre d'XP (`500ms`) et le level-up. Respect strict de `prefers-reduced-motion` (désactivation des confettis, flottements et transitions d'échelle).

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  xp-fill:
    duration: 500ms
    delay: 50ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Ton :** Coach e-sport bienveillant, motivant et direct. Tutoiement naturel avec les élèves, vouvoiement ou ton pro sobre dans l'espace enseignant.
- **Terminologie :** « Quête » (devoir), « Arène » (quiz), « Focus » (Pomodoro), « Série » (streak), « Trophée » (badge), « XP » (points d'expérience).
- **Boutons :** Verbes d'action orientés résultat (« Lancer la quête », « Rejoindre le duel », « Valider ma réponse ») — jamais « OK » ou « Envoyer ».
- **États vides & erreurs :** Toujours accompagnés d'une icône, d'un message court et d'une action suivante claire.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Empty State** → `@components/empty-state.html` — `empty-state-default`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Toast** → `@components/toast.html` — `toast-success`
- **Xp Bar** → `@components/xp-bar.html` — `xp-bar-default`
