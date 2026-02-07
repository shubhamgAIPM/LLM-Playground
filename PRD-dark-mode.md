# PRD: Dark Mode for Memory Game

## Summary
Add a user-selectable Dark Mode theme to the Memory Game that complements the existing light theme, respects the user's system preference, and persists the preference across sessions.

## Objectives
- Provide a visually consistent dark theme for the entire app (UI, cards, modal, controls, and text).
- Allow users to toggle between Light and Dark modes via a visible control in the UI.
- Respect `prefers-color-scheme` when the user has not chosen an explicit preference.
- Persist the explicit user preference in `localStorage` so the choice survives reloads.
- Maintain accessibility (contrast, focus states, ARIA attributes) and responsive behavior.

## Success Metrics
- Dark mode toggle is visible and functional on all supported screen sizes.
- User preference persists across page reloads and browser restarts.
- No regressions in keyboard accessibility, contrast ratios meet WCAG AA for normal text.
- At least one automated visual/manual QA pass validating light/dark parity for key screens.

## Scope
In scope:
- Add CSS variables representing colors used throughout the app and a dark-theme variant.
- Add a toggle button in the header or controls to switch themes.
- Detect `prefers-color-scheme` on first visit and set initial theme accordingly.
- Persist preference in `localStorage` with key `memoryGameTheme`.
- Update documentation (`README.md`) briefly describing the new feature.

Out of scope:
- Complex theming UI (color pickers, multiple themes beyond dark/light).
- Server-side storage of preferences.

## User Stories
- As a user, I want a dark theme so the UI is easier on my eyes in low-light conditions.
- As a user, I want the site to follow my system preference when I haven't chosen explicitly.
- As an accessible-user, I want the theme toggle to be keyboard-focusable and to expose an accessible label.

## Requirements
### Functional
1. Add a visually distinct dark theme with color tokens for: background, surface (cards), primary, text, secondary text, card-front, card-back, and success/positive states.
2. Add a toggle control labelled `Dark Mode` (or similar) that toggles between `light` and `dark` modes.
3. Persist explicit theme choice in `localStorage` and apply it before the first paint when possible.
4. On first visit, if no stored preference, use CSS `prefers-color-scheme` to set the initial mode.
5. Toggle must be reachable via keyboard (Tab), operable by Space/Enter, and expose the current state with `aria-pressed` or `aria-checked`.
6. Ensure modal, grid, cards, and text adapt to the theme.

### Non-Functional
1. No external dependencies.
2. Minimal performance overhead; theme switch should be instant (CSS-only switch where possible).
3. Keep bundle size unchanged (only small JS additions allowed).
4. Maintain responsive layout and animations (card flip) intact.

## Accessibility
- Contrast: Ensure text and interactive elements meet WCAG AA contrast ratios against their backgrounds in both themes.
- Focus: Provide visible focus outlines that work on both themes (e.g., use a focus ring color variable).
- ARIA: Toggle must include `role="switch"` or be a button with `aria-pressed` and accessible label text.
- Motion: Respect `prefers-reduced-motion` for flip animation if user requests reduced motion.

## Design / Implementation Approach
1. Introduce CSS custom properties at `:root` for all colors currently hard-coded in the stylesheet. Example tokens:
   - --bg, --surface, --primary, --text, --muted, --card-front, --card-back, --focus-color, --success-color
2. Add a `.theme-dark` class on the `html` or `body` element that overrides those variables with dark variants.
3. Add a small JavaScript module to:
   - Read `localStorage.getItem('memoryGameTheme')` (values: `light`, `dark`, or `system`/null).
   - If a stored value exists, apply it by toggling `document.documentElement.classList` before user-visible paint.
   - If none exists, check `window.matchMedia('(prefers-color-scheme: dark)')` and apply dark if matches.
   - Provide a `toggleTheme()` function to switch and save preference.
4. Place a toggle button near the header or in the `.controls` area. Implementation details:
   - Markup: `<button class="theme-toggle" aria-pressed="false" aria-label="Enable dark mode">🌙</button>`
   - JS should update `aria-pressed` and the button label/icon when toggled.
5. Persist choice in `localStorage` using key `memoryGameTheme`.
6. Keep theme-related styles isolated to CSS variables so existing classes, animations, and JS logic remain unchanged.

## Storage & Migration
- Use key `memoryGameTheme` in `localStorage` with values `light` or `dark` (or `system` for explicit system-following, optional).
- No migration required for existing users; default behavior remains unchanged unless the user toggles or has system preference.

## Testing Plan
- Manual: Verify both themes on desktop and mobile widths; check cards, modal, controls, and best-scores list.
- Accessibility: Use Lighthouse / axe to test contrast and keyboard operability.
- Cross-browser: Test on Chrome, Firefox, Safari (macOS and iOS) for `prefers-color-scheme` handling.
- Edge cases: Rapid toggles, toggling while game in-progress, toggling while modal is open.

## Acceptance Criteria
- Dark toggle exists and toggles UI colors immediately.
- User preference persists after reload and browser restart.
- When no preference stored, theme follows system setting.
- Keyboard and screen-reader accessibility verified (toggle has ARIA state and focusable).
- No visual regressions to layout or card flip animation (unless `prefers-reduced-motion` applies).

## Implementation Tasks (Est. effort)
1. Add CSS variables and `.theme-dark` overrides (0.5d)
2. Add toggle UI markup and minimal styles (0.25d)
3. Add JS initialization & toggle logic with `localStorage` and `matchMedia` (0.25d)
4. QA & accessibility checks (0.5d)
5. Update `README.md` to mention the feature (0.1d)

## Rollout
- Merge to main branch behind a small PR with screenshots of both themes.
- Release immediately (no backend dependencies). Monitor user feedback.

## Risks & Mitigations
- Risk: Poor contrast in dark theme — mitigate by verifying color tokens against WCAG ratios.
- Risk: Flicker on first paint when applying theme via JS — mitigate by applying persisted theme as early as possible (inline script in HTML head).

---

*Notes:* This PRD focuses on a simple, accessible, low-risk dark mode addition that uses CSS variables and a small JS initializer to persist and apply user preference. The next step is a small implementation PR that changes CSS tokens and adds ~25–40 lines of JS to perform detection and toggling.
