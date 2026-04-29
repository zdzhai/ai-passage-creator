# Frontend Editorial Teal Theme Design

## Summary

Replace the existing green-centered `./frontend` visual theme with an `Editorial Teal` direction across global tokens, page-level highlight treatments, supporting accent colors, and brand image assets. The change is intentionally visual-only: no layout, copy, navigation structure, or business behavior changes are in scope.

This design targets a balanced re-theme. It will update the core theme system and the current hard-coded color usages that would otherwise leave visible green remnants, while avoiding a larger theme architecture refactor.

## Goals

- Shift the frontend from bright green to a calmer `Editorial Teal` visual identity.
- Keep the product feeling modern and tool-oriented without drifting into generic enterprise blue.
- Preserve the content-product tone the user preferred during visual comparison.
- Unify global CTAs, hero sections, nav highlights, focus states, cards, charts, and brand assets under the new direction.
- Preserve semantic clarity for warning and error states.

## Non-Goals

- No page layout redesign.
- No copy or IA changes.
- No interaction flow or logic changes.
- No broad design-system refactor beyond what is needed for this theme swap.
- No semantic recoloring of warnings and destructive states into teal.

## Theme Direction

### Primary Palette

- `--color-primary`: `#0F766E`
- `--color-primary-light`: `#14B8A6`
- `--color-primary-dark`: `#115E59`
- `--color-cta`: `#0F766E`
- `--color-success`: `#0F766E`
- `--color-info`: cyan-adjacent teal, centered around `#0891B2`

### Supporting Surfaces and Gradients

- Hero gradient: `#D9F9F1 -> #FFFFFF`
- Dark hero / dark brand gradient: deep teal anchored around `#134E4A` and `#115E59`
- Soft accent backgrounds: `rgba(15, 118, 110, 0.08)` to `rgba(15, 118, 110, 0.14)`
- Focus ring / glow: `rgba(15, 118, 110, 0.10)` to `rgba(15, 118, 110, 0.30)`
- Elevated CTA shadow: `rgba(15, 118, 110, 0.22)` to `rgba(15, 118, 110, 0.35)`

### Semantic Color Rules

- `success` aligns with the teal system.
- `info` uses a neighboring cyan-blue so informational states remain distinct.
- `warning` stays amber.
- `error` stays red.

The goal is visual cohesion without degrading status recognition.

## Scope

### 1. Global Theme Layer

Update the shared theme primitives used across the app:

- [frontend/src/styles/variables.css](/Users/zzd/me/ai-passage-creator/frontend/src/styles/variables.css)
- [frontend/src/App.vue](/Users/zzd/me/ai-passage-creator/frontend/src/App.vue)
- [frontend/src/styles/common.css](/Users/zzd/me/ai-passage-creator/frontend/src/styles/common.css)

This includes:

- primary colors
- hero gradients
- glass backgrounds
- button gradients
- hover and active surfaces
- primary shadows
- focus visuals

### 2. Page-Level Hard-Coded Color Cleanup

Update current page and component styles that contain embedded green or unrelated accent colors which would conflict with the new theme:

- [frontend/src/pages/HomePage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/HomePage.vue)
- [frontend/src/pages/VipPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/VipPage.vue)
- [frontend/src/pages/user/UserLoginPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/user/UserLoginPage.vue)
- [frontend/src/pages/user/UserRegisterPage.vue](/Users/zzd/me/ai-passage-creator/frontend/src/pages/user/UserRegisterPage.vue)
- [frontend/src/components/AuthBrandSection.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/AuthBrandSection.vue)
- [frontend/src/components/GlobalHeader.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/GlobalHeader.vue)
- [frontend/src/components/StatusBadge.vue](/Users/zzd/me/ai-passage-creator/frontend/src/components/StatusBadge.vue)
- article creation and article flow pages/components under `frontend/src/pages/article/`
- admin statistics and management pages where cards or charts still foreground the old green

Rules:

- Remove old green-tinted backgrounds, borders, and shadows.
- Replace them with primary teal or soft-teal surface equivalents.
- Keep destructive and warning states semantically separate.
- Reduce unrelated saturated purple/orange/blue accents when they are decorative rather than semantic.

### 3. Accent Consolidation

Not every accent becomes the exact same teal. The interface should remain scannable.

Approved accent lanes:

- deep teal: primary CTA, nav active, brand anchors
- bright teal: active emphasis and success-adjacent highlights
- cyan-teal: info states and secondary chart series
- pale mint: soft backgrounds, badges, hover chips

This preserves hierarchy while keeping the entire interface inside the same color family.

### 4. Brand Assets

Update:

- [frontend/src/assets/logo.png](/Users/zzd/me/ai-passage-creator/frontend/src/assets/logo.png)
- [frontend/public/favicon.png](/Users/zzd/me/ai-passage-creator/frontend/public/favicon.png)

Rules:

- preserve the existing silhouette / mark structure
- recolor to match `Editorial Teal`
- keep the favicon simple enough for small-size legibility
- avoid introducing unnecessary additional gradients or detail

If the asset can be recolored cleanly, do that. If not, do the smallest practical redraw that preserves the current brand shape.

## Implementation Approach

### Phase 1: Establish Canonical Tokens

First update global CSS variables and any duplicated root-level token definitions so the default theme system is coherent.

Expected outcome:

- buttons, shared backgrounds, shared cards, nav highlights, and reusable surfaces start rendering in teal with minimal component changes

### Phase 2: Remove Visual Drift in Page Styles

Next update page-local hard-coded values that still pin the UI to green or to unrelated saturated accents.

Expected outcome:

- no obvious green remnants remain in key user-facing pages
- helper highlights and shadows match the new theme

### Phase 3: Normalize Supporting Visual Systems

Update chart palettes, status-adjacent colors, feature card accents, and other secondary UI elements so they stay coherent with the new theme without losing data readability.

Expected outcome:

- charts still distinguish series
- feature sections remain lively
- the app no longer feels stitched together from different color eras

### Phase 4: Replace Brand Image Assets

Regenerate or recolor the logo and favicon after the CSS system is stable, so the final assets match the actual implemented theme rather than an earlier approximation.

## File-Level Guidance

### Home Page

- Recolor the hero badge, hero gradient, CTA emphasis, and recent-article status-adjacent surfaces.
- Re-map the feature card palette from mixed green/blue/purple/orange/red/cyan into teal-family variants where the colors are decorative rather than semantic.
- Keep enough contrast between feature cards to avoid flattening the section.

### Auth Screens

- Recolor large brand gradients and glass panels to the teal family.
- Update focus rings and active input glows to match the new primary.
- Keep white card readability intact against the new background gradients.

### Article Creation Flow

- Replace old green progress, selected-state, focus-state, and glow usages.
- Preserve red warning/error treatments and amber usage where quota or caution meaning exists.
- Recolor progress bars and completion emphasis to the new primary gradient.

### Admin Statistics

- Update stat-card icons and chart series so the first-class series aligns with the new primary.
- Keep at least one neighboring cyan tone and one muted neutral to retain data separation.
- Avoid using too many near-identical teal values in the same chart.

## Data Flow / Dependency Notes

There is no backend or data contract impact. This work depends only on:

- CSS variable resolution
- component-scoped styles
- inline style props used by Ant Design Vue and chart components
- static image assets

The main implementation risk is incomplete coverage of hard-coded values rather than behavioral regression.

## Error Handling / Risk Management

- Treat any remaining visible old-green element after implementation as a defect.
- Preserve semantic red and amber colors even when the surrounding UI becomes teal.
- Validate text contrast on pale teal backgrounds before finalizing.
- Avoid collapsing all accents into one tone, especially in charts and feature sections.
- If a third-party Ant Design default color leaks through, override only the clearly visible mismatch instead of broadly patching the library.

## Testing and Validation

### Required Checks

- Build the frontend successfully with a production build.
- Visually inspect:
  - home page
  - login page
  - register page
  - VIP page
  - article create flow
  - article list/detail
  - admin statistics page

### Acceptance Criteria

- No obvious old-green primary visuals remain in the inspected frontend pages.
- Primary CTA, nav active state, hero backgrounds, focus states, and hover surfaces all read as `Editorial Teal`.
- Warning and error states remain visually distinct and semantically correct.
- Supporting accents remain distinguishable while staying within the teal-adjacent family.
- `logo.png` and `favicon.png` match the new theme direction.
- Frontend production build passes.

## Out of Scope Risks Accepted

- This change may leave some low-visibility edge-case colors untouched if they are not user-facing primary visuals.
- This spec does not attempt to unify every future accent into a formal semantic token taxonomy.
- This spec does not add runtime theming or dark mode.

## Implementation Boundary

This is a theme migration, not a UI rewrite. Prefer focused token changes and targeted page-level corrections over structural refactors.
