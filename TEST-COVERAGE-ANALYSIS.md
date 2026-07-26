# Test Coverage Analysis — ASFORD Talent Hub

## 1. Baseline: current coverage is 0%

| Metric | Value |
| --- | --- |
| Tracked files | 6 (all `.html`) |
| Total lines | 3,747 |
| Test files | 0 |
| Test runner / `package.json` | none |
| CI configuration | none |
| Linting / formatting config | none |

The project is six standalone static pages with all CSS and JS inlined. There
is no build step, no dependency manifest, and no automated check of any kind.
Every regression is currently caught only by manual browsing.

## 2. What there is to test

Although the codebase is small, it is not behaviour-free. The testable surface:

**JavaScript (~20 lines, 3 inline `<script>` blocks + 6 inline handler attributes)**

| Behaviour | Location |
| --- | --- |
| `switchTab(tab, btn)` — tab panel switching | `comment-ca-marche.html:414` |
| `toggleFaq(el)` — FAQ accordion | `comment-ca-marche.html:589` |
| `selectRadio(el)` — work-mode radio cards | `publier-mission.html:482` |
| Character counter on description | `publier-mission.html:427` |
| Mobile nav toggle (`.nav-mobile`) | `index.html:356` |
| Mobile nav toggle (`#burger`/`#navLinks`) | `devenir-expert.html:781` |

**Structural surface**: 6 pages × shared nav/footer, 6 internal link targets,
a 14-field mission form, responsive breakpoints at mobile widths.

## 3. Bugs found while performing this analysis

These were confirmed by driving the pages in headless Chromium. They are listed
here because they are direct evidence of where coverage is missing — each one is
cheap to catch with a test and currently reaches production unnoticed.

### 3.1 Mobile navigation is completely dead on 4 of 6 pages (high severity)

At mobile widths every page hides `.nav-links` / `.nav-actions` and shows
`.nav-burger` (`display: flex`). But only two pages wire the button up:

Measured at 390×844, counting visible nav links before → after clicking the burger:

```
index.html               burger=shown   1 -> 6   works (.nav-mobile toggle)
devenir-expert.html      burger=shown   2 -> 6   works (#burger/#navLinks)
comment-ca-marche.html   burger=shown   1 -> 1   DEAD
parcourir-experts.html   burger=shown   1 -> 1   DEAD
profil-expert.html       burger=shown   2 -> 2   DEAD
publier-mission.html     burger=shown   1 -> 1   DEAD
```

On those four pages the burger renders, is clickable, and does nothing — there is
no handler and no mobile menu element to toggle. Mobile users cannot navigate
away from the page. Note also that the two working pages use two *different*
implementations, which is what allowed the other four to be missed.

### 3.2 Character counter renders a duplicated suffix (low severity, user-visible)

`publier-mission.html:427-428`:

```html
<textarea id="desc" oninput="document.getElementById('char-count').textContent = this.value.length + ' caractères'"></textarea>
<div class="char-count"><span id="char-count">0</span> caractères</div>
```

The handler writes the unit into the `<span>`, but the surrounding `<div>` already
supplies it. Typing 5 characters renders:

```
"5 caractères caractères"
```

### 3.3 Keyboard users cannot operate two controls (medium severity)

- FAQ triggers are `<div class="faq-q" onclick=...>` — `tagName=DIV`, no
  `tabindex`, no `role`. Not focusable, not activatable by keyboard.
- Work-mode radios are styled `<label>`s wrapping `.radio-card input
  { display: none; }`. The input computes to `display: none`, so calling
  `.focus()` on it does not make it the active element — the field is
  unreachable by keyboard and invisible to assistive tech.

### 3.4 Missing form semantics

`publier-mission.html` has **0** elements with `required`, and 9 `label[for=]`
for 14 form controls. The form is `<form onsubmit="return false;">`, so nothing
is validated or submitted. The tabs also carry no `role="tab"` / `aria-selected`
(measured: 2 `.tab-btn`, 0 with either attribute).

## 4. Proposed test areas, in priority order

### P1 — Cross-page structural invariants (highest ROI)

A single parameterised test that loops over all six pages catches the entire
class of bug in §3.1. Assertions:

- If `.nav-burger` is visible at mobile width, clicking it must increase the
  number of visible nav links.
- Every page exposes the same nav destinations and a footer.
- No uncaught `pageerror` on load or on interacting with primary controls.

This is roughly 30 lines of test code and would have caught a bug affecting
two-thirds of the site.

### P2 — Interactive JS behaviour

Unit/DOM tests for the six behaviours in §2. Each is small and currently wholly
untested:

- `switchTab` — correct panel *and* details panel become active; previous one
  deactivates; guards against a missing `panel-*`/`details-*` target (it would
  currently throw a `TypeError` on `null`).
- `toggleFaq` — opens and closes; independent items don't interfere.
- `selectRadio` — exactly one `.radio-card.selected` at all times, and the
  underlying `input:checked` state matches the highlighted card.
- Character counter — asserts the rendered string, which pins §3.2.

### P3 — Mission form validation

This is as much a specification gap as a test gap: there is no validation to
test yet. Decide the rules (required fields, budget min ≤ max, numeric budget,
description length bounds), then write the tests alongside. Worth covering:
empty submit, budget inversion, non-numeric budget, category/sector left on the
disabled placeholder option.

### P4 — Link integrity

Assert every internal `href` resolves to a file that exists in the repo. Also
flag the placeholder `href="#"` on "Se connecter", present on every page, so it
is tracked rather than forgotten.

### P5 — Accessibility

An automated pass (e.g. `axe-core` via Playwright) on all six pages, plus
explicit keyboard tests for §3.3: tab to each interactive control and activate
it with Enter/Space. Also assert the tabs expose `role="tab"` + `aria-selected`
and the burger exposes `aria-expanded`.

### P6 — Responsive / visual regression

Screenshot baselines at ~390px, ~768px and ~1280px for each page. Cheap for a
static marketing site and effective at catching layout breakage in the inlined
CSS.

## 5. Suggested setup

Minimal and proportionate to a static site:

- `package.json` + **Playwright Test** — covers P1, P4, P5, P6 directly, and can
  cover P2/P3 by driving the real pages, avoiding a second framework and any
  need to extract the inline JS.
- A GitHub Actions workflow running the suite on pull requests. Chromium is
  already available in this environment.
- Optionally `html-validate` for markup linting and `axe-core` for P5.

## 6. Recommended sequencing

1. Fix §3.1 (dead mobile nav) — consolidate the two divergent nav
   implementations into one shared pattern, then add the P1 test that locks it in.
2. Add P1 + P4 (structural + link tests) — highest coverage per line of test code.
3. Fix §3.2 and add the P2 behaviour tests.
4. Define and implement form validation with P3 tests.
5. Layer in P5 accessibility and P6 visual baselines.
