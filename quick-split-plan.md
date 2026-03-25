Quick Split - plan

Problem
A single-file (HTML) tip calculator that lets a user enter a bill amount, select a tip percentage (including a custom percentage), and see the calculated tip and total. Must be simple, clean, accessible, responsive, and work offline.

Proposed approach
- Deliver a single HTML file (quick-split.html) containing HTML, minimal CSS, and JS.
- UI: bill amount input (type=number), preset tip percentage radio buttons (10, 15, 18, 20), a "Custom" option with a number input, and a live results area showing Tip and Total formatted as currency.
- Behavior: live calculation on input/change, validation for non-negative numbers, display helpful errors for invalid input, and aria-live updates for results for accessibility.
- Styling: centered, mobile-first, readable typography, clear labels, good color contrast, compact layout.

Todos
- plan-quick-split: Write plan.md (this file) describing problem, approach, and todos.
- implement-quick-split: Create single-file quick-split.html with HTML/CSS/JS and accessibility features.
- test-quick-split: Manually test sample values and edge cases (empty, zero, large, invalid input) and verify formatting.

Notes & considerations
- Keep the file self-contained so it works offline and can be dropped anywhere.
- Use Intl.NumberFormat for currency formatting where available; fallback to toFixed(2).
- Accessibility: use <label> elements, keyboard-focusable controls, and aria-live="polite" on results.
- Keep code small and well-commented only where needed.

Acceptance criteria
- Single HTML file that updates tip and total instantly when inputs change.
- Correct calculations (tip = bill * pct / 100; total = bill + tip) and 2-decimal currency formatting.
- Reasonable UX on mobile and desktop; accessible labels and screen-reader-friendly updates.
