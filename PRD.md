# PRD — Gentle Timer (ADHD Focus Timer)

## 1. Product Overview
A single-page, installable web timer for ADHD and neurodivergent adults who find standard pomodoro apps too rigid, noisy, or guilt-inducing. It pairs a visual countdown ring (fights time blindness) with the user's own YouTube lofi/focus playlist (no copyright risk), and remembers theme + interval preferences locally so it feels personal from the first visit.

## 2. Target Audience
ADHD adults and neurodivergent users who:
- Experience time blindness (can't sense how much time passed)
- Have inconsistent energy (5 minutes one day, 45 the next)
- Struggle to start tasks (initiation paralysis)
- Are sensitive to sensory overload (bright colors, loud alarms, autoplay)
- Need gentle, shame-free cues

## 3. Design Read & Dial Decisions
| Decision | Value | Rationale |
|----------|-------|-----------|
| Page kind | Single-page tool / PWA | Utility users keep open, not a landing page |
| Audience | ADHD / neurodivergent adults | Accessibility-critical, calm-first |
| Vibe | Calm, gentle, personal, low-stimulation | Sensory-safe design overrides aesthetic preference |
| Aesthetic family | Editorial minimalist / premium utilitarian minimalism | Warm monochrome, no gradients, no heavy shadows, no Inter font |
| DESIGN_VARIANCE | 6 | Asymmetric split layout in hero, bento grid in features |
| MOTION_INTENSITY | 3 | CSS transitions only, IntersectionObserver scroll-reveal, full `prefers-reduced-motion` support |
| VISUAL_DENSITY | 2 | Airy, one thing at a time, macro-whitespace |
| Theme | Light + Dark (system preference + manual toggle) | Dual-mode by default, no section inversion |

## 4. Layout Architecture (fixed after review)
- **Hero:** Asymmetric CSS Grid split — timer column (1.15fr / ~57%) on left, side column (0.85fr / ~43%) with brain dump + music + settings on right. Fills screen width up to 1400px max instead of narrow centered column.
- **Timer card:** Double-bezel architecture — outer shell with border, inner core with its own border-radius and inset shadow. Large shrinking SVG ring.
- **Features:** Asymmetrical bento grid — 1 large card (spans 2 columns × 2 rows) + 5 smaller cards. No empty cells.
- **Responsive:** Collapses to single column below 900px.

## 5. Core Principles (from research)
- **Time blindness:** Time visible as shape (shrinking ring), not just digits.
- **Flexible intervals:** 5/2, 10/3, 15/5, 25/5, 45/15 presets + custom input.
- **No shame:** No broken streaks, no guilt messaging, no public leaderboards.
- **Zero friction:** No signup, no accounts, no onboarding. Open and start.
- **Local-first:** Settings, theme, last interval stored in `localStorage` only. Nothing leaves the device.
- **Music:** Embed user's own YouTube playlist tabs (pomodoro / lofi / focus). No autoplay. User clicks play.

## 6. File Structure
```
/pomodoro/
├── index.html        # Single-page app (HTML + embedded vanilla JS)
├── css/style.css     # Design system (tokens, themes, components, scroll reveals)
├── manifest.json     # PWA manifest (installable)
├── sw.js             # Service worker (offline cache)
├── PRD.md            # This document
└── README.md         # Deploy instructions (to create)
```

## 7. MVP Feature Scope

### In Scope
1. **Visual timer** — Large SVG shrinking ring + digital readout. Work/break state shown via background color shift.
2. **Interval presets** — 5/2, 10/3, 15/5, 25/5, 45/15. Custom work/break input.
3. **Task input** — One line: "What are you working on?" Shown above timer during session.
4. **Brain dump** — Textarea before start to clear working memory.
5. **Music tabs** — 3 embedded YouTube playlists (pomodoro, lofi, focus) from user's own channel. Click-to-play, no autoplay.
6. **Theme picker** — Calm, Earth, Dark, Soft Green. Remembered in localStorage.
7. **Gentle audio** — Optional soft chime on session start/end (Web Audio API, no external files). Fully muteable.
8. **Flow mode** — Skip break / extend session toggle so hyperfocus isn't punished.
9. **PWA installable** — `manifest.json`, works offline via service worker, add-to-home-screen prompt.
10. **Scroll reveal** — IntersectionObserver-based fade-up animations (no `window.scroll` listener).
11. **Local micro-stats** — Sessions completed today (stored in `localStorage`, reset at midnight).

### Out of Scope (v2+)
- User accounts, sync, cloud storage
- Blogs, affiliate links, email capture
- Analytics, tracking pixels
- Social features, leaderboards, body doubling
- Native mobile apps (PWA covers this)

## 8. Technical Stack
| Layer | Choice | Reason |
|-------|--------|--------|
| HTML | Single `index.html` | Zero build step, easy to host anywhere |
| CSS | `css/style.css`, native CSS variables | Theme switching via `data-theme` attribute |
| JS | Vanilla ES6 in `index.html` | No framework needed for a timer |
| PWA | `manifest.json` + `sw.js` | Installable, offline-capable |
| Storage | `localStorage` | Zero backend, privacy-by-default |
| Media | YouTube `<iframe>` embeds | Own playlist, no copyright risk |

## 9. Accessibility Requirements (non-negotiable)
- Respect `prefers-reduced-motion`: disable ring animation, use instant transitions.
- Respect `prefers-color-scheme`: light/dark default to system.
- Keyboard operable: all controls reachable via Tab, Enter, Space.
- Focus rings visible on all interactive elements.
- WCAG AA contrast minimum (4.5:1 body, 3:1 large text).
- ARIA labels on timer controls.
- No autoplay audio or video.

## 10. Success Metrics (MVP)
- **LCP < 2.5s** on mobile 4G
- **INP < 200ms**
- **CLS < 0.1**
- Installable as PWA (Lighthouse PWA score ≥ 90)
- Zero console errors on load
- Timer starts within 1 click of page load

## 11. Known Shortcuts / Limits
- `shortcut: single HTML file for JS`, `when to upgrade: split into modules when JS exceeds ~400 lines`
- `shortcut: localStorage only`, `when to upgrade: add backend when users request cross-device sync`
- `shortcut: YouTube embed for music`, `when to upgrade: self-host audio if YouTube embeds get blocked`
- `shortcut: no image assets (generation failed)`, `when to upgrade: add hero photography and ambient background images`

## 12. What Was Skipped (Intentional)
- No blogs, no affiliate links, no user accounts, no analytics, no social features.
- No generated images (image tool credential failure) — CSS-generated ambient texture used instead.
- No image-generation placeholders filled with fake div-screenshots.
