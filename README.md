# agent-automation-ui-element-locators

### Auto-Healing via DOM Scanning & Analysis

Modern test harnesses handle breaking changes dynamically by scanning the DOM state when a primary locator fails.

- **The Concept:** When a test successfully interacts with an element, the framework captures a multi-layered snapshot of that element's attributes (XPath, CSS, text content, relative position to neighbors, ARIA roles).
- **Execution:** If the primary locator fails in a future run, the harness doesn't instantly throw an exception. It enters an **analysis** phase, scanning the current DOM tree (often traversing it like an AST) to find the element that most closely matches the historical fingerprint.
- **Why it works:** If a developer wraps a button in a new `<div>`, breaking the strict CSS path, the scanner recognizes the button still has the exact same text and neighboring elements, auto-heals the test at runtime, and flags the locator update for your review.
