# Patching guidelines (draft for owning team review)

## Build and test baseline

| Command or procedure | Source | Status | Result |
| --- | --- | --- | --- |
| Load unpacked extension in Chrome through `chrome://extensions/` | `README.md:24-27` | read from repository (not run) | Browser verification is still needed. |

Build command: not found (`README.md`, `manifest.json`, and tracked files). Test command: not found (no test directory or test script). Lint command: not found. Type-check command: not found. No build, unit-test, lint, or type-check baseline is documented. A clean automated run is therefore UNKNOWN. Do not claim browser behavior was verified by a source-only check.

A benign control is to load the unpacked extension, open a supported sales order page, find the added button, and click it to search Fulfillment by the customer's order number (`README.md:4-5,24-33`, `content.js:48-52`). The README notes that a refresh may be needed if the button does not appear (`README.md:31-33`). Use a non-sensitive test value; do not share a live order value in a report.

## Reproduce and fix

- Record the exact manifest match or page condition and the affected `content.js` branch. For a permission issue, compare `manifest.json:6-12` with actual API calls in `content.js`; capture the manifest before and after. For a link or DOM issue, use a controlled test page with representative input structure and a non-sensitive value. Show the observed button state or resulting URL against the expected one. Do not assume a browser test passed if none was run.
- Change only the affected manifest entry or script branch. Keep the existing JavaScript and manifest style. Avoid unrelated refactoring. There are no existing tests; if adding tests, keep them close to the code they exercise and document how to run them.
- Preserve the manifest match coverage for Acumatica, QBO, and S/4HANA unless the issue calls for changing it (`manifest.json:9`). Preserve the field lookup, button insertion, hover images, click-to-open-new-tab behavior, and redirect query names and fixed search filters unless the fix specifically requires a change (`content.js:20-60,76-173,183-250`). Do not claim a performance target: none is documented. Avoid increasing work per DOM mutation (`content.js:253-267`).

## Review and approval

A pull request should show the affected files, a safe reproduction, the before/after outcome, the benign control result, and which checks ran or could not run. Explain any changed URL patterns, permissions, DOM selectors, redirect parameters, or observer behavior.

Changes to authentication, authorization, data stores, deployment, or secrets need owning-team review. Never include or request a real secret. Ownership of ERP and Fulfillment service policy is UNKNOWN; do not infer it from this extension.
