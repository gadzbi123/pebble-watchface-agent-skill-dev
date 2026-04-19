# Visual Verification Checklist

Open the emulator screenshot and stop if any item fails.

## A. Cropping Check (FAIL if any element is cut off)

- [ ] **All visual elements fully visible** — No element should be cut off at screen edges
- [ ] **Key graphics not clipped** — Main visual elements must be 100% within 200x228 bounds
- [ ] **No overflow at bottom** — Elements near y=228 must have margin
- [ ] **No overflow at sides** — Elements near x=0 or x=200 must have margin
- [ ] **Text not truncated** — All text fits within its designated area

## B. Positioning Check (FAIL if layout doesn't match design)

- [ ] **Time in correct position** — Matches the designed location
- [ ] **Visual elements properly placed** — Each element appears where designed
- [ ] **Proportional spacing** — Elements have appropriate margins
- [ ] **Center alignment** — Centered elements are actually centered (x=100 center)

## C. Color Scheme Check (FAIL if colors don't match design)

- [ ] **Primary colors correct** — Main colors match design spec
- [ ] **Contrast sufficient** — Text and elements are readable

## D. Design Intent Check (FAIL if doesn't match user request)

- [ ] **Theme recognizable** — Watchface represents the requested theme
- [ ] **Key features prominent** — Main visual features are visible
- [ ] **Overall composition balanced** — Layout looks intentional

If any check fails, fix the issue, rebuild, reinstall, and capture a new screenshot before delivery.
