---
# Task story: the source of the task variables. Fill every {variable} from its source (variables.md).
task_id: "CS-001"
role: pm
by: "pm1"
pm_version: "2"
pm_status: "ready_for_dev"
updated: "2026-01-12 16:05"
type: "bug"
devices: [mobile]
title: "[Product] Make Add to cart red on mobile"
branch: "dev/fix/CS-001-red-mobile-cart-button"
page: "Product"
url: "https://demo-shop.example/product"
design: "—"
acceptance_criteria:
  AC1: "Add to cart is red on mobile"
  AC2: "Add to cart is 56px tall on mobile"
removed: []
depends_on: []
project_links: "https://app.clickup.com/t/0000"
kit: "https://github.com/kyrylo-wearepeachy/team-flow"
---

# CS-001 · PM · pm1

## Request

Client, 2026-01-12: "On phones the Add to cart button is black, it should be red like on desktop." 2026-01-13: "And a bit bigger, please."

## Code per acceptance criterion

- AC1 — `css/style.css:103` — `.btn-primary { background: #111 }` in the mobile query overrides the red accent.
- AC2 — `css/style.css:104` — no height set; the button is about 44px.

## Solution steps

1. Drop the background override in `css/style.css:103`, so the red accent shows on mobile (AC1).
2. Set the mobile button height next to it, in the same query (AC2).

## Materials

- `IMG_4821.png` — phone screenshot of the product page, black button.

## Versions

- v2 — the client asked for a bigger button: AC2 added.
