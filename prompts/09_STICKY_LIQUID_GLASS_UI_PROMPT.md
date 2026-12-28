# 09 — STICKY LIQUID GLASS UI PROMPT (JETPACK COMPOSE)

> **Purpose:** Dedicated copy-paste prompt for designing or implementing **Leaf Gallery's (MARK 34)** **iPhone Photos–inspired Sticky Liquid Glass UI** in native Jetpack Compose — zero bloat, zero neon/clutter, zero third-party blur libraries.
>
> **PHASE GATE:** Use for Phase 2 UX prototypes or Phase 4 implementation **after** owner approval of [`../docs/decisions/UI_DESIGN_SYSTEM.md`](../docs/decisions/UI_DESIGN_SYSTEM.md). Do not add unapproved feature screens or dependencies.

---

## COPY-PASTE UI PROMPT START

```markdown
Build or refine **only** the **Sticky Liquid Glass UI layer** for **Leaf Gallery (MARK 34)** in native **Kotlin + Jetpack Compose** (zero third-party blur/UI SDKs, zero Rust/NDK, zero `INTERNET`, zero AI API).

### 1. Visual Philosophy (Read Carefully — Do NOT Make It "Loud Modern")
Aim for **iPhone Photos–inspired calm, simple-yet-refined Sticky Liquid Glass**:
- **Media first:** photos and videos are the hero; chrome recedes quietly.
- **Generous whitespace, quiet restraint:** crisp system sans-serif typography, balanced alignment, minimal vector icons, soft neutral light/dark canvases.
- **Explicitly AVOID:** neon gradients, glowing orbs, thick heavy drop shadows, rainbow borders, cyberpunk/glassmorphism noise, loud saturated accent bars, oversized cards, stacked badges, or perpetual floating/pulsing animations.

### 2. Canonical Theme & Component Files
Create/update strictly these files (inside the existing package root, proposed `com.leafgallery.app`):
- `ui/theme/GlassTokens.kt` — single source of truth for opacity, hairline alpha, blur radius, corner radii, spacing, elevation, scrims, and motion durations.
- `ui/theme/GlassTheme.kt` — Light & Dark `ColorScheme` + `CompositionLocalProvider` for `GlassTokens` & `BlurCapability`.
- `ui/theme/GlassTypography.kt` — clean system font scale (`tabular` numerals `fontFeatureSettings = "tnum"` for counts, durations, dates).
- `ui/theme/GlassShapes.kt` — `Capsule` (nav pill / chips), `Sheet` (28.dp top corners), `Card` (16.dp), `Control` (12.dp), `Tile` (0–4.dp crisp gallery edges).
- `util/BlurCapability.kt` — runtime capability check (`Build.VERSION.SDK_INT >= 31` for `RenderEffect`, plus low-transparency / reduced-effects user toggle and reduced-motion detection).
- `ui/components/GlassSurface.kt` — reusable translucent layered container with adaptive blur OR crisp fallback, 0.5–1.dp specular hairline border, soft ambient shadow.
- `ui/components/StickyGlassTopBar.kt` — floating pinned translucent top bar that smoothly condenses/collapses on scroll.
- `ui/components/FloatingGlassNavBar.kt` — detached floating glass capsule bottom pill with proper inset spacing.
- `ui/components/StickyDateHeader.kt` — sticky frosted day/month header bar over scrolling media.
- `ui/components/StickyActionBar.kt` — contextual sticky bottom selection/review action bar.
- `ui/components/GlassBottomSheet.kt` — frosted modal bottom sheet (sort, filters, details, tool options).
- `ui/components/ConfirmActionSheet.kt` — high-contrast confirmation sheet (special strict rules for destructive actions).
- `ui/components/MediaGridTile.kt` — **BLUR-FREE**, razor-crisp photo/video tile with subtle press scale, clean video duration badge (high-contrast scrim pill), and clear selection checkmark (never color-only).
- `ui/components/PermissionStateCard.kt` & `ui/components/EmptyStateView.kt` — calm, centered glass state cards.

### 3. Concrete Material Tokens (`GlassTokens.kt` Baseline Proposal — Confirm in Phase 2)
Keep values centralized and easy to tune on a real handset:
- **Canvas background:** Light `#F6F6F7` (soft off-white) | Dark `#09090B` (calm near-black).
- **Primary text / icon:** Light `#111113` | Dark `#F5F5F7`. Secondary: 62%–68% alpha of primary.
- **Glass fill (Blur ACTIVE, API 31+ chrome only):**
  - Light: `#FFFFFF` at `0.68f` alpha (subtle `0.78f` on scrolled top bar)
  - Dark: `#1C1C1E` at `0.62f` alpha (subtle `0.74f` on scrolled top bar)
- **Glass fill (NO-BLUR FALLBACK — API < 31 / reduced effects / low power):**
  - Light: vertical gradient `#FFFFFF` (`0.90f`) → `#F2F2F5` (`0.84f`)
  - Dark: vertical gradient `#242428` (`0.90f`) → `#161618` (`0.86f`)
  - Result must still read unmistakably as refined translucent frosted glass — never flat grey brick or unreadable clear text.
- **Specular hairline border:** `0.5.dp`–`1.dp` vertical gradient stroke:
  - Light: `#FFFFFF` `0.85f` top → `#000000` `0.08f` bottom
  - Dark: `#FFFFFF` `0.24f` top → `#FFFFFF` `0.06f` bottom
- **Bounded blur radius (chrome ONLY):** `16.dp`–`24.dp` (`TileMode.Clamp`). Zero larger radii.
- **Photo legibility scrims:** subtle top/bottom linear gradient scrims (`0.0f` → `0.38f` black) behind floating text/icons in full-screen viewer & grid badges.
- **Destructive accent (Trash / Permanent Delete):** crisp high-contrast `#D92D20` (Light) / `#FF6B63` (Dark) on **near-opaque** surface (`>= 0.92f` alpha) so wording is never softened by blur or translucency.
- **Motion durations (gentle & restrained):**
  - Micro press / selection toggle: `140–180ms`
  - Chrome collapse, sticky bar slide, tab pill indicator, sheet transition: `200–280ms` (`FastOutSlowInEasing` or soft damped spring `dampingRatio = 0.85f`, `stiffness = Spring.StiffnessMediumLow`).
  - When system reduced motion is enabled: instant / crossfade-only (`<= 120ms`).

### 4. Sticky Chrome Behavior & Exact Layout Contract
1. **`StickyGlassTopBar`:**
   - Edge-to-edge behind status bar using `WindowInsets.statusBars`.
   - At scroll offset `0`: spacious calm title + clean trailing action icon button(s) (48dp touch targets) on open canvas.
   - As user scrolls down: smoothly interpolates (`scrollFraction` 0f → 1f) into a compact sticky translucent glass bar with `0.5.dp` bottom hairline and compact centered/aligned title.
2. **`FloatingGlassNavBar` (Bottom Capsule Pill):**
   - Detached rounded `CircleShape` capsule floating `16.dp` above `navigationBars` inset, horizontally centered with generous side margins (compact width proportional to approved tabs, max 4–5 items).
   - Active tab highlighted with a soft translucent inner capsule pill that slides smoothly (220ms) between tabs — icon + short label or crisp icon with TalkBack label.
   - **Mandatory clearance:** every scrollable grid/list MUST apply bottom `contentPadding` equal to `navBarHeight + 24.dp + navigationBarsBottom` so the last row of photos is ALWAYS fully scrollable above the capsule.
3. **`StickyDateHeader`:**
   - Uses `stickyHeader` (or cleanly pinned overlay) for day/month groups.
   - Lightweight frosted pill or slender full-width tinted glass strip (`0.5.dp` hairline) that stays legible as photos scroll beneath.
   - Zero heavy blur inside fast-scrolling lists unless verified jank-free on target device; default to crisp translucent gradient + hairline in `LazyVerticalGrid`.
4. **`StickyActionBar`:**
   - Smoothly replaces `FloatingGlassNavBar` (crossfade + gentle vertical slide `220ms`) during multi-select or Smart Delete review. Shows selected count (tabular numerals), Clear/Cancel, and only approved action icons/labels.
5. **`GlassBottomSheet` & `ConfirmActionSheet`:**
   - `28.dp` top corner radius, slim centered drag handle (`36.dp × 4.dp`), frosted fill + `0.5.dp` top specular highlight, subtle dark scrim behind sheet.
   - `ConfirmActionSheet` for destructive actions (Trash / Permanent Delete / Empty Bin): MUST display exact item count, unmistakable action title, plain "cannot be undone" copy for permanent delete, and crisp high-contrast button fill (NO translucent/ghost delete button).

### 5. Blur-vs-Fallback Composable Contract (`GlassSurface.kt`)
- **Critical Compose caveat:** `Modifier.blur` blurs the content *drawn inside that composable*, NOT a true backdrop behind it. Use Android 12+ (`API 31+`) `RenderEffect` / real backdrop surface strategy carefully on bounded chrome containers only (and document window-blur device/OEM caveats).
- Signature must expose: `blurEnabled: Boolean = LocalBlurCapability.current.allowChromeBlur`, `reducedEffects: Boolean = LocalBlurCapability.current.reducedEffects`, `shape: Shape`, `elevation: Dp`, `borderWidth: Dp = 0.75.dp`, `scrimTone: GlassTone`.
- **ABSOLUTE PERFORMANCE RULE:** NEVER attach blur (`Modifier.blur` / `RenderEffect` / `graphicsLayer` blur) to `MediaGridTile`, thumbnails, or repeated rows inside `LazyVerticalGrid` / `LazyColumn`. Smooth 60/120fps scrolling ALWAYS beats extra blur.

### 6. Accessibility Checklist (Mandatory)
- [ ] Light AND Dark themes maintain strong foreground/background contrast (`>= 4.5:1` for body text, `>= 3:1` for large labels/icons) over bright white AND dark photos.
- [ ] Every interactive control is at least **48.dp × 48.dp** touch target.
- [ ] Works cleanly at `1.3x`–`2.0x` system font scaling & large display size (no clipped labels or overlapping pills).
- [ ] Selection, pressed, focused, disabled, and error states NEVER depend solely on color, blur, or glow (pair with icon/shape/border/label).
- [ ] TalkBack content descriptions are concise and meaningful (never read raw file paths).
- [ ] Respects reduced motion + exposes a simple local "Reduced glass effects" toggle hook for Settings (`PreferencesStore`).

### 7. Deliverable Report
List exact files created/modified, confirm **zero third-party blur/UI dependencies added**, confirm **zero per-tile scrolling blur**, confirm light/dark + no-blur fallback Preview composables, and report build/test status honestly as `PASS` / `FAIL` / `BLOCKED` / `NOT RUN`.
```

## COPY-PASTE UI PROMPT END
