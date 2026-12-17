# MARK 34 — Leaf Gallery UI Design System Direction

**Status:** User-approved visual direction; detailed screen design remains in Phase 2.  
**Direction:** Liquid Glass-inspired native Android UI.  
**Stack:** Kotlin + Jetpack Compose.

## 1. Visual direction

Leaf Gallery should use a modern Liquid Glass-inspired visual language:
- Translucent, layered surfaces with a frosted-glass appearance.
- Subtle background blur where the device supports it.
- Fine light/dark edge strokes, soft highlights and restrained shadows for depth.
- Rounded floating panels, toolbar surfaces, bottom navigation and contextual controls.
- Smooth, short transitions and restrained motion; no distracting perpetual animation.
- Photo/video content remains the visual focus. Glass surfaces must not overpower media.

This is a design direction, not a requirement to copy another platform's exact UI or assets.

## 2. Native Android implementation and fallback

- Use Jetpack Compose and Android platform graphics where possible.
- Compose Modifier.blur blurs the content drawn by that composable; it is not by itself a backdrop blur of everything behind the surface.
- Android window background blur is available from Android 12 on supported devices, but cross-window blur can be expensive and device/OEM support varies.
- Never rely on blur for legibility or critical state indication.
- On devices without capable/available blur, use translucent tinted surfaces, layered gradients, fine borders and subtle elevation to preserve the same glass appearance.
- Prefer adaptive blur: limit area/radius, avoid applying expensive blur to every list item or every scrolling thumbnail, and disable/reduce effects on low-performance devices.
- Preserve readable text/icon contrast over photos and wallpapers; adapt scrims and surface opacity to image brightness.
- Avoid adding a large third-party UI/blur library unless native APIs are insufficient and the dependency is reviewed for size, licence and performance.

## 3. Accessibility and usability

- Maintain readable contrast in both light and dark themes.
- Support system font scaling and display-size changes.
- Keep touch targets comfortably usable; do not place small actions too close together.
- Respect system reduced-motion/animation settings where available.
- Provide a low-transparency/reduced-effects option if testing shows blur harms readability or performance.
- Provide clear focus, selected, pressed, disabled and error states; do not communicate state only through glow or colour.
- Ensure important controls stay readable above full-bleed photos and videos.

## 4. Performance acceptance direction

- Smooth scrolling on the target handset is more important than maximum blur.
- Test the UI on the user's target handset and at least one lower-capability Android device.
- Compare blur enabled, reduced and disabled modes.
- Measure frame drops, memory, battery/thermal impact and scrolling under large media libraries.
- Verify fallback when Android/window blur is disabled or unsupported.
- No runtime code or rendering performance is claimed as verified yet.

## 5. Destructive-action presentation

Recently Deleted, Restore and Permanent Delete actions must be visually distinct. Use Liquid Glass surfaces for layout only; irreversible actions require readable high-contrast labels, clear item counts, explicit cannot-undo messaging and separate confirmation. Do not use blur, glow or translucency to obscure destructive-action meaning.

## 6. Phase gate

Liquid Glass visual direction is confirmed by the user. Detailed tokens (surface opacity, blur radius, corner radii, borders, elevation), navigation, screen layouts, motion durations and accessibility variants are designed and reviewed in Phase 2 before implementation.

## 6. References

- Jetpack Compose blur: https://developer.android.com/develop/ui/compose/graphics/blur/overview
- Android window blur and performance guidance: https://source.android.com/docs/core/display/window-blurs
- Android 12 graphics effects: https://developer.android.com/about/versions/12/features
