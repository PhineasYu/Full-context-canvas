---
name: design-audit
description: Ten-check pass/fail audit of an app's UI from screenshots, code or both (spacing, type, colour, shape, buttons, speed, motion, platform, empty states, fluff), with exact fixes and a top three. Use when the user asks to audit an app's or screen's design, or names the ten checks.
---

# Design audit

A report on the design as it stands. Fixes adjust what is already on the screen; the layout concept, the feature set and the files stay as they are until the user picks which fixes to make.

## 1. Set up

- **Material.** Work from screenshots, code or both. With neither, ask for screenshots of the user's five most-used screens and end the turn.
- **Screens.** List the screens the audit covers: all the ones supplied, or the five most used when you have the whole app. Every check runs on every listed screen.
- **House rules.** Read the project's own design rules (`CLAUDE.md`, a design system doc, token files, approved components). When a check fails because of a written house rule, mark it **fail, by design**, quote the rule, and keep it out of the top three.
- **Measure.** If the app runs here, open it at phone width and read rendered values (gaps, font sizes and weights, colours, radii, hit areas). Source alone comes second, screenshots third; say which one each number came from.

## 2. Run the ten checks in order

Give each check one verdict: **pass**, **fail**, or **not verified** with what you need to settle it. Still screenshots cannot settle speed or motion, and settle empty states only if they show one.

1. **Spacing.** Every gap is on one scale (like 4, 8, 12, 16, 24, 32). Gaps inside a group are smaller than gaps between groups.
2. **Type.** Five or six named sizes at most, two weights at most. Hierarchy comes from weight and colour before size.
3. **Colour.** Colours are named by job (background, surface, text, secondary text, accent, error). The accent is only used for the main action. Body text has a contrast ratio of at least 4.5:1.
   - Measure against the real background, at the worst point when it is an image or gradient. Large text (24 px, or 18.66 px bold) needs 3:1.
4. **Shape.** One or two corner radii. Nested corners use the outer radius minus the padding. One shadow or none.
   - Full pills, circles and correctly derived nested corners do not count towards the two.
5. **Buttons.** One filled primary button per screen. Every tappable thing has a hit area of at least 44 x 44 points.
   - Web: 44 CSS px. Android: 48 dp. Measure the tappable area, not the visible icon.
6. **Speed.** Every tap changes the screen straight away. Loading uses a skeleton for known layouts, not a spinner. Fast loads never flash a loader.
   - Straight away means within 100 ms. A load under 300 ms shows no loader.
7. **Motion.** One curve and one duration everywhere. Nothing pops in or jumps. Animations can be interrupted. Reduce Motion is respected.
   - List every duration and curve in use, with where each one is used.
8. **Platform.** Navigation, sheets, pickers and share use the system's own components, laid out the way the top apps in the category do it.
   - Name the category and the two or three apps you compare with, so the user can correct the choice.
9. **Empty states.** No screen ever shows nothing.
   - Cover first use, no results, last item deleted, failed load and offline.
10. **Fluff.** List anything on a screen that looks rarely used. Say which one to remove first and why.
    - Use analytics if the project has them. Otherwise label the list a guess.

## 3. Report

Write in the user's language. For each check:

- A heading with the number, name and verdict.
- For a fail, one row per cause: **screen**, **element**, **now**, **fix**. The fix is exact: old value → new value, using an existing token when there is one, plus `file:line` when you have code. One cause that shows up in many places is one row listing all of them.
- For a pass, one line with the evidence.

The report is complete when all ten checks have a verdict and every fail has a location and an exact fix.

End with the three fixes that would make the biggest difference, in order, each with one sentence on why. Stop there and wait for the user to say which ones to make.
