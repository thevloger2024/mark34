# MARK 34 — Leaf Gallery UI Design System Direction

**Status:** User-approved visual direction (`UI-001` / `D-019`); concrete tokens, component contracts, and screen layouts below are **Phase 2 design proposals** awaiting Phase 1 close and Phase 2 sign-off. No runtime UI code or device performance claim exists yet (**all checks `NOT RUN`**).  
**Direction:** iPhone Photos–inspired calm, simple-yet-refined **Sticky Liquid Glass** native Android UI.  
**Stack:** Kotlin + Jetpack Compose (`com.leafgallery.app` proposed package).

---

## 1. Visual philosophy — Calm, refined, media-first

Leaf Gallery adopts an **iPhone Photos–inspired** aesthetic: quiet, legible, timeless, and uncluttered. The photos and videos are always the hero; the chrome recedes into soft, translucent frosted glass that responds gently as content scrolls underneath.

### What Leaf Gallery **IS**
- **Calm & spacious:** generous breathing room, balanced padding, minimal visible chrome at rest, clear typographic hierarchy.
- **Sticky Liquid Glass:** translucent layered floating bars, detached bottom capsule navigation pill, sticky date headers, contextual selection bars, and frosted modal bottom sheets.
- **Subtle optical depth:** fine `0.5dp–1dp` specular hairline borders, restrained tonal tinting, whisper-soft shadows, and adaptive background blur where the handset supports it cleanly.
- **Gentle, purposeful motion:** short, natural spring/ease transitions (`180ms–280ms`); zero perpetual decorative animation.
- **Media-first:** edge-to-edge imagery (`contentPadding` accounts for floating chrome so nothing hides permanently behind bars).

### What Leaf Gallery is **NOT**
- **NOT** loud, neon, cyberpunk, or heavily saturated glassmorphism.
- **NOT** maximalist, dashboard-heavy, or filled with cluttered "modern" cards, badges, ribbons, gradients, or floating buttons stacked on top of each other.
- **NOT** an exact copy of Apple's proprietary iOS assets, SF Symbols, or trademarked layouts; it uses native Android Material/Compose ergonomics and vector icons.
- **NOT** blur-for-blur's-sake: legibility, contrast, and 60/120 Hz smooth scrolling always outrank blur strength.

---

## 2. Sticky glass chrome architecture

All floating chrome sits inside a single edge-to-edge Compose `Box`/`Scaffold` overlay architecture. Scrolling grids extend **behind** the top bar and detached bottom capsule with proper `WindowInsets` + dynamic content padding so the first and last rows scroll cleanly into view.

| Component (`ui/components/`) | Role & Sticky Behavior | Scroll / Interaction State | Surface Treatment |
|---|---|---|---|
| `StickyGlassTopBar.kt` | Floating translucent header showing screen title, subtle item/scope count (honest about partial access), and 1–3 calm icon actions (e.g., Search, Select, Overflow). | **Collapses gracefully on scroll:** large title header (`~96–112dp` calm area at rest) crossfades and compacts into a slim sticky frosted capsule/strip (`56dp` content height + status-bar inset) once scrolled past threshold; hairline divider fades in smoothly. | Tier A adaptive backdrop blur or Tier B crisp translucent tint + `0.5–1dp` bottom specular hairline. |
| `FloatingGlassNavBar.kt` | **Detached floating glass bottom capsule pill** anchored above the gesture navigation bar (`16dp` bottom margin + `navigationBars` inset), centered horizontally with compact width. Holds top-level destinations only (e.g., Photos, Albums, Search — exact tabs finalized in Phase 2). | Stays calmly pinned while scrolling; gently dims/slides down or hides during full-screen viewer, video playback, editor, Smart Delete triage, and multi-select mode (replaced by `StickyActionBar`). Active tab uses a soft luminous inner capsule highlight, never neon glow. | Full pill radius (`RoundedCornerShape(50)`), translucent glass fill, `0.75dp` specular top-edge rim, whisper shadow (`elevation` / ambient shadow tuned low). |
| `StickyDateHeader.kt` | Sticky day/month date headers inside Timeline and Album grids (e.g., `"Today"`, `"December 2026"`, `"14 Dec"`). | Pins immediately below `StickyGlassTopBar` using sticky header positioning inside the lazy grid/list; transitions smoothly from transparent/minimal text over whitespace to a subtle frosted pill/strip when content passes underneath. Optional subtle select-all circle when selection mode is active. | Lightweight frosted tint strip or pill; **zero** per-row heavy blur if multiple headers coexist. |
| `StickyActionBar.kt` | Contextual sticky selection / action bar that smoothly replaces `FloatingGlassNavBar` when items are selected (or hosts contextual viewer/editor/triage actions). | Slides/fades in (`200–240ms`) when `selectedCount > 0`. Displays crisp item count, Share, Favourite, Move/Hide, and Trash actions (`48dp+` targets). Destructive actions stay clearly separated and high-contrast. | Floating glass capsule (matching bottom nav geometry) or calm grounded bar with elevated scrim for critical actions. |
| `GlassBottomSheet.kt` | Frosted modal bottom sheet for sorting, filter options, album pickers, media details, edit export options, and Settings sub-flows. | Drag handle at top, soft rounded top corners (`28dp`), gentle scrim over dimmed gallery, spring settle/dismiss (`220–280ms`), full swipe-down and Back-button dismissal. | Higher-opacity frosted glass fill for reliable text legibility over arbitrary photos; `0.5–1dp` top hairline highlight. |
| `GlassSurface.kt` | Shared low-level frosted container primitive enforcing Tier A/B/C fallback rules, specular hairline border, inner highlight, and safe tint clamping. | Stateless reusable surface wrapper consumed by all chrome above. | Reads `BlurCapability` from `CompositionLocal`; centralizes opacity, border, and fallback logic. |
| `MediaGridTile.kt` | Clean edge-to-edge photo/video grid cell (minimal `2dp`–`3dp` gaps). Shows subtle duration pill for videos, crisp checkmark badge in selection mode, restrained heart glyph for local favourites (if `CAND-003` approved). | **NO blur modifier, NO glass card wrapper, NO drop shadow per tile.** Instant tap/long-press ripple and gentle `0.97f` press scale only. | Pure media surface; tiny high-contrast scrim pill only where metadata text sits over video thumbnails. |
| `PermissionStateCard.kt` | Calm glass card for denied, partial/selected-access (`READ_MEDIA_VISUAL_USER_SELECTED`), or revoked-access states, explaining exact scope honestly with a clear "Manage Access" / "Select Media" action. | Inline banner or centered calm state depending on full vs partial access. | Translucent glass card on quiet background with high-contrast CTA. |
| `EmptyStateView.kt` | Minimal centered empty, loading, error, or unavailable-media state with monochrome line icon, concise message, and optional single action. | Used across Timeline, Albums, Search, Recently Deleted, Duplicates, Hidden. | Clean background; optional subtle frosted icon medallion. |
| `ConfirmActionSheet.kt` | Specialized non-blur-obscured confirmation sheet for Recently Deleted, Permanent Delete, Smart Delete batch commit, or Vault destructive actions. | Requires explicit user tap on a distinctly labelled button; never auto-confirms or dismisses silently mid-operation. | **High-contrast solid/semi-opaque panel** (opacity `>= 0.94`) overriding glass translucency behind critical copy & buttons (see Section 6). |

> **Screen-to-chrome rule:** Full-bleed immersion screens (`PhotoViewerScreen`, `VideoPlayerScreen`, `PhotoEditorScreen`, `SmartDeleteScreen`) hide `FloatingGlassNavBar` and use minimal translucent top/bottom control bars that auto-hide on tap (viewer/player) or stay calm and single-purpose (editor/triage).

---

## 3. Concrete material tokens (Phase 2 proposed baseline)

These token values belong in `ui/theme/GlassTokens.kt`, `GlassTheme.kt`, `GlassTypography.kt`, and `GlassShapes.kt`. They are **proposed starting values** to be visually tuned and contrast-verified on physical Android hardware in Phase 2/4.

### 3.1 Color & Glass Material Tokens — Light & Dark

| Token | Light Mode | Dark Mode | Purpose |
|---|---|---|---|
| `CanvasBackground` | `#F7F7F9` (soft alabaster) | `#000000` / `#0B0B0E` (true-calm obsidian) | App backdrop behind media and empty states |
| `GlassFillChrome` (Tier A w/ blur) | `rgba(255, 255, 255, 0.72)` | `rgba(28, 28, 32, 0.68)` | `StickyGlassTopBar`, `FloatingGlassNavBar`, `StickyActionBar` |
| `GlassFillChromeFallback` (Tier B no blur) | `rgba(248, 248, 252, 0.90)` | `rgba(26, 26, 30, 0.88)` | Crisp translucent tint + subtle vertical gradient (`±4%` alpha) |
| `GlassFillSheet` (Tier A/B modal) | `rgba(252, 252, 255, 0.88)` (`0.95` fallback) | `rgba(24, 24, 28, 0.86)` (`0.94` fallback) | `GlassBottomSheet`, `PermissionStateCard` |
| `GlassFillHighContrast` (Tier C / reduced transparency) | `#FFFFFF` (`1.00`) | `#18181C` (`1.00`) | Accessibility reduced-transparency mode & critical overlays |
| `GlassBorderSpecular` | `rgba(255, 255, 255, 0.80)` top → `rgba(0, 0, 0, 0.08)` bottom (`0.75dp`) | `rgba(255, 255, 255, 0.18)` top → `rgba(255, 255, 255, 0.06)` bottom (`0.75dp`) | Delicate `0.5dp–1dp` Liquid Glass edge sheen |
| `HairlineDivider` | `rgba(0, 0, 0, 0.08)` (`0.5dp`) | `rgba(255, 255, 255, 0.10)` (`0.5dp`) | Scroll-revealed divider on `StickyGlassTopBar` |
| `ModalScrim` | `rgba(0, 0, 0, 0.28)` | `rgba(0, 0, 0, 0.52)` | Background dim behind `GlassBottomSheet` / `ConfirmActionSheet` |
| `MediaOverlayScrim` | Linear `rgba(0, 0, 0, 0.40)` → transparent | Linear `rgba(0, 0, 0, 0.55)` → transparent | Localized text/icon contrast scrim on full-bleed photos/videos |
| `TextPrimary` | `#111114` | `#F5F5F7` | Titles, body, primary icons |
| `TextSecondary` | `#5C5C66` | `#A1A1AA` | Counts, dates, metadata subtitles |
| `AccentCalm` | `#1E6F5C` (muted leaf-teal; tunable in Phase 2) or neutral graphite | `#52B79A` (soft desaturated leaf-mint) | Selected tab indicator, primary non-destructive CTA (no neon!) |
| `DestructiveSolid` | `#B91C1C` (text `#FFFFFF`) | `#EF4444` (or `#DC2626` fill, text `#FFFFFF`) | Permanent Delete, Confirm Trash, Remove actions |
| `DestructiveSurface` | `#FEF2F2` | `#2E1515` | High-contrast warning box inside `ConfirmActionSheet` |
| `WarningCaution` | `#92400E` on `#FFFBEB` | `#FCD34D` on `#2E2411` | Partial access notices, uninstall-loss warnings, Hidden Album non-security notice |

> **Rule:** Never stack bright neon accents, multi-hue rainbow borders, or glowing drop shadows onto glass chrome.

### 3.2 Corner Radii & Shapes (`GlassShapes.kt`)

| Surface | Corner Radius | Border / Elevation |
|---|---|---|
| `FloatingGlassNavBar` / `StickyActionBar` | Full capsule (`50%` height, `~28–32dp`) | `0.75dp` specular hairline + subtle `8dp` ambient shadow (`alpha <= 0.12` light / `0.35` dark) |
| `StickyGlassTopBar` (compact pill mode) | `0dp` full-width strip **or** `24dp` floating pill (finalized in Phase 2) | `0.5dp` bottom hairline when scrolled |
| `GlassBottomSheet` / `ConfirmActionSheet` | `28dp` top-start & top-end | `0.75dp` top specular highlight |
| `PermissionStateCard` / settings group cards | `20dp` | `0.5dp` subtle hairline |
| `StickyDateHeader` pill | `16dp` (compact) / `0dp` (full-width strip) | Optional `0.5dp` hairline on scroll |
| `MediaGridTile` | `0dp` (classic tight Photos grid) or `2–4dp` gentle micro-radius (finalized in Phase 2) | **None** (zero border, zero shadow) |
| Video duration / selection pills | `10–12dp` capsule | Flat scrim, no blur |

### 3.3 Spacing & Typography Rhythm (`GlassTypography.kt`)

- **System typeface:** Use Android's default Roboto / system sans-serif for **zero APK font-bloat** (supports `NFR-001` minimum app size). Avoid bundling large custom font families unless explicitly approved.
- **Scale (using `sp` so system font scaling works automatically):**
  - Screen Large Title (uncollapsed top bar): `30sp`, SemiBold, tight tracking (`-0.5sp`).
  - Compact Top Bar Title: `18sp`, SemiBold.
  - Sticky Date Header: `15sp`, SemiBold (section title) + `13sp`, Regular (optional subtitle/count).
  - Card/Sheet Title: `17sp`, SemiBold.
  - Body / List Row: `15sp`, Regular (`lineHeight 22sp`).
  - Metadata / Pill Label: `12sp–13sp`, Medium (`tabular` numerals `fontFeatureSettings = "tnum"` for counts, sizes, durations, and dates).
- **Whitespace & grid:** Outer chrome horizontal margin `16dp`; card internal padding `16dp–20dp`; grid spacing `2dp`–`3dp`; minimum touch target `48dp × 48dp` even when the visual icon is `22–24dp`.

### 3.4 Motion & Spring Durations

| Transition | Duration / Physics | Reduced-Motion Behavior |
|---|---|---|
| Top bar collapse / hairline reveal | Driven smoothly by scroll offset (`0–1` fraction, no lag) | Snap/instant opacity step |
| `FloatingGlassNavBar` ↔ `StickyActionBar` | `220ms` ease-out fade + `12dp` subtle vertical slide (or gentle damped spring `stiffness = 420f`, `dampingRatio = 0.85f`) | Instant `120ms` crossfade, zero slide |
| `GlassBottomSheet` open / dismiss | `260ms–280ms` damped spring (`dampingRatio = 0.86f`) | Instant appear / `100ms` fade |
| Viewer open / dismiss / zoom settle | `200ms–260ms` smooth cubic ease-out | Instant switch / `100ms` fade |
| Smart Delete swipe card snap / undo | `180ms–240ms` spring settle; never loops perpetually | Instant state transition / fade |
| Tile press feedback | `120ms` scale `1.0f → 0.97f` | Ripple only, no scale |

**Absolute motion rule:** No continuous shimmer, floating orbs, animated noise shaders, or idle pulsing icons.

---

## 4. Native Android adaptive blur & fallback strategy

Android graphics APIs behave differently across OS versions and OEMs. Leaf Gallery isolates capability detection inside `util/BlurCapability.kt` and applies effects strictly through `ui/components/GlassSurface.kt`.

### 4.1 Crucial platform caveats
1. **Compose `Modifier.blur()` blurs its own content, NOT what is behind it.** Calling `Modifier.blur()` directly on a toolbar will blur the toolbar's own text/icons! Real frosted-glass backdrop blur requires either:
   - Capturing/rendering the background layer through a `RenderEffect.createBlurEffect(...)` node (API 31+ / Android 12+) positioned *behind* the crisp foreground chrome layer, **OR**
   - Android 12+ cross-window blur (`Window.setBackgroundBlurRadius` / `FLAG_BLUR_BEHIND`) strictly for floating dialogs/sheets where the OS reports `WindowManager.isCrossWindowBlurEnabled == true`.
2. **OEM & thermal throttling:** Cross-window blur can be disabled by the user in Developer Options, turned off automatically in Battery Saver mode, unsupported on low-RAM/budget GPUs, or dropped by OEM skins.
3. **Scroll performance law (NON-NEGOTIABLE):** **NEVER** apply real-time blur per-tile inside a scrolling `LazyVerticalGrid` or `LazyColumn`. Limit live blur solely to a small number of top-level floating chrome surfaces (`StickyGlassTopBar`, `FloatingGlassNavBar`, `StickyActionBar`, `GlassBottomSheet`).

### 4.2 Three-tier adaptive fallback (`BlurCapability.kt`)

| Tier | Condition | Rendering Strategy |
|---|---|---|
| **Tier A — Adaptive Liquid Glass (Full Blur)** | API 31+ (`Build.VERSION_CODES.S`), hardware-accelerated window, Battery Saver OFF, user setting = Auto/Standard, device not flagged low-RAM (`!isLowRamDevice`), cross-window blur enabled when using window blur | Restrained blur radius (`18dp–24dp` for sheets/bars; capped below excessive GPU cost) behind a crisp unblurred `GlassFillChrome` tint + `0.75dp` specular hairline. |
| **Tier B — Refined Translucent Fallback (Default Safe)** | API < 31, OR blur disabled by OS/Battery Saver, OR low-RAM / performance mode, OR profiling flags jank on target handset | No live blur shader. Uses higher-opacity `GlassFillChromeFallback` + subtle 2-stop vertical luminance gradient (`+4%` top edge highlight to `-2%` bottom tint) + `0.75dp` specular hairline + soft ambient shadow. Preserves the same calm Liquid Glass identity at near-zero GPU cost. |
| **Tier C — Reduced Transparency / High Contrast** | User enables in-app "Reduce transparency" toggle (or OS high-contrast accessibility preference where exposed) | Solid `GlassFillHighContrast` surface + crisp `1dp` divider. Zero blur, zero translucency dependence. |

- **No heavy third-party blur library:** Do not add bulky blur/glassmorphism libraries unless native platform rendering is proven insufficient and the dependency passes Phase 3 size, licence, and performance review.

---

## 5. Accessibility & inclusive usability

- **Contrast:** Aim for WCAG AA minimum contrast (`>= 4.5:1` for normal body/label text, `>= 3:1` for large titles and essential UI icons) against *worst-case* underlying bright white and deep black photos in **both** light and dark themes. Adjust tint opacity or add `MediaOverlayScrim` wherever media sits behind controls.
- **TalkBack & semantics:** Every icon-only button, `MediaGridTile`, `StickyDateHeader`, toggle, and Smart Delete action requires a meaningful `contentDescription` / state description (e.g., `"Photo, 14 Dec 2026, Selected"`, `"Move 4 photos to Recently Deleted"`). Group redundant elements so TalkBack does not announce clutter.
- **Touch targets:** Minimum `48dp × 48dp` interactive hit target for every button, tab, close icon, checkbox, and swipe-alternative button (`Keep` / `Mark for review`). Maintain comfortable spacing between destructive and non-destructive controls.
- **Font & display scaling:** All text uses `sp`; top bars, sheets, pills, and cards must expand cleanly without clipping or overlapping at `1.3x–2.0x` system font scale and larger display sizes.
- **Reduced motion:** Observe system `ANIMATOR_DURATION_SCALE` / `Settings.Global.ANIMATOR_DURATION_SCALE == 0f` (plus optional in-app override) and drop slides/springs to quick crossfades or instant transitions.
- **Non-color state indication:** Never communicate selected, favourite, hidden, trashed, error, or exact-vs-similar duplicate status through glow, blur, or color alone. Always pair with clear icon shape, border/check indicator, and text label.
- **In-app visual fallback switch:** Provide a calm Settings toggle (when `SettingsScreen` is approved) for **Effects: Auto / Reduced Blur / Solid (High Contrast)** so users on low-power devices or with sensitivity to transparency can tune readability immediately.

---

## 6. Destructive-action presentation

Recently Deleted, Restore, Permanent Delete, Empty Bin, Smart Delete batch commit, and any Vault removal carry real data-loss consequences and **must never be camouflaged by subtle glass styling**:

1. **High-contrast solid surface:** `ConfirmActionSheet.kt` uses `>= 0.94` opacity panel fill (no distracting blurred media bleeding behind warning text).
2. **Explicit labels & counts:** Show exact item count, action verb (`"Move 6 photos to Recently Deleted"` vs `"Permanently delete 6 items"`), and plain-language consequence (`"Cannot be undone"` for permanent deletion).
3. **Visual separation:** Keep Restore and Cancel calmly styled and spatially separated from destructive buttons (`DestructiveSolid`). Never use one-tap permanent deletion on thumbnails.
4. **System-prompt integrity:** Glass sheets only stage intent and count; Android's OS `MediaStore` confirmation prompt remains completely unobstructed and authoritative.

---

## 7. Performance acceptance direction

- Smooth scrolling and responsive touch latency on the target handset (e.g., mid-range hardware such as POCO M6 5G / Dimensity 6100+ class noted in project research) take absolute priority over blur radius.
- Benchmark on the target handset and at least one lower-capability supported Android device across **Tier A (blur on)**, **Tier B (translucent fallback)**, and **Tier C (solid)** modes.
- Measure: janky frame %, cold start to first grid, scroll smoothness across large libraries, peak GPU/RAM memory, battery drain, and thermal throttling.
- Verify automatic downgrade when Battery Saver or system blur toggle is switched off.
- **Current verification status:** **ALL `NOT RUN`** — zero Android UI/source code exists in this repository yet.

---

## 8. Phase 2 gate & sign-off note

- **Confirmed by owner (`D-019` / `UI-001`):** iPhone Photos–inspired calm Liquid Glass visual direction with adaptive blur, smooth restrained motion, accessibility, and translucent fallback.
- **Still pending Phase 2 sign-off:** Final exact numeric token values, tab count/labels inside `FloatingGlassNavBar`, compact-vs-pill `StickyGlassTopBar` geometry, exact tile micro-radius (`0dp` vs `2–4dp`), and individual screen wireframes (which depend on closing Phase 1 decisions `PH1-D01`–`PH1-D13` and `SD-OD-01`–`SD-OD-11`).
- No Phase 4 UI implementation begins until Phase 1 and Phase 2 gates are approved.

---

## 9. References & cross-links

### Repository documents
- Engineering Blueprint: [`docs/AI_STUDIO_BLUEPRINT.md`](../AI_STUDIO_BLUEPRINT.md)
- Tech Stack & Guardrails: [`docs/decisions/TECH_STACK.md`](TECH_STACK.md)
- UI Prompt Pack: [`prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md`](../../prompts/09_STICKY_LIQUID_GLASS_UI_PROMPT.md)
- Acceptance Criteria: [`docs/ACCEPTANCE_CRITERIA.md`](../ACCEPTANCE_CRITERIA.md)
- Performance Research: [`docs/research/LOCAL_GALLERY_PERFORMANCE.md`](../research/LOCAL_GALLERY_PERFORMANCE.md)
- Product Requirements & Rules: [`docs/PRODUCT_REQUIREMENTS.md`](../PRODUCT_REQUIREMENTS.md), [`docs/PROJECT_RULES.md`](../PROJECT_RULES.md)

### Official Android references
- Jetpack Compose blur (self-blur semantics & `RenderEffect` notes): https://developer.android.com/develop/ui/compose/graphics/blur/overview
- Android window blur & performance guidance: https://source.android.com/docs/core/display/window-blurs
- Android 12 graphics effects (`RenderEffect`): https://developer.android.com/about/versions/12/features
- Compose Accessibility guidance: https://developer.android.com/develop/ui/compose/accessibility
