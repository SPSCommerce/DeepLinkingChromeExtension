# Threat model (draft for owning team review)

## Purpose and runtime

This proof of concept adds a deep-link button to ERP sales order pages. It is a Chrome Manifest V3 extension loaded unpacked in the browser. Its content script runs at `document_end` on URLs matched by `manifest.json`; the script interacts with the page DOM. See `README.md` (Scope, Installation) and `manifest.json:1-12`.

## Entry points

- `manifest.json:7-12` injects `content.js` on URLs containing `SO301000`, on `qbo.intuit.com/app/invoice*`, and on `https://*.s4hana.cloud.sap/ui*`. The first match pattern allows HTTP or HTTPS on any host. `content.js:20-32` chooses an ERP by substring checks on the current URL, not by a separate host authorization check.
- A captured document `load` event starts `observeDOMChanges()` (`content.js:275-278`). The observer watches child-list changes under `document.body` and calls `addButtonToERP()` (`content.js:253-267`). The direct initial calls are commented out (`content.js:271-273`). Whether every supported page emits a suitable event and mutation is UNKNOWN.
- The injected button's `click` handler reads the chosen field's current value and opens a new tab to the Fulfillment redirect with a `keyword` query parameter (`content.js:48-52`). Mouseover and mouseout handlers switch its image (`content.js:183-250`).
- No server routes, queue consumers, scheduled jobs, CLI handlers, or repository CI workflow triggers are present in the tracked files.

## Untrusted inputs and use

- The current page URL controls injection through `manifest.json:9` and ERP selection through `content.js:14-32`. The S/4HANA branch checks `ui#SalesOrder-display` in the URL.
- Page DOM structure, iframe contents, input IDs or names, and nonempty input values determine the selected order field (`content.js:76-173`). Acumatica and S/4HANA look in iframes; QBO looks in page inputs. Whether the frames are accessible depends on the browser's same-origin rules; cross-origin access is not an extension authorization decision.
- The field value is concatenated into the Fulfillment redirect URL as `keyword` without query-component encoding (`content.js:49-51`). The code also logs selected field values in the finder functions (`content.js:101-103,135-138,165-168`).
- DOM changes trigger repeated search and button insertion; the adjacent-sibling class check prevents a duplicate at that position (`content.js:54-60,253-267`).

## Boundaries and assets

- The browser injects the content script according to manifest URL matches. The script then reads ERP page data and creates UI in that page (`manifest.json:7-12`, `content.js:12-63`). It has no in-code login or role check. ERP and Fulfillment authentication and user entitlements are UNKNOWN.
- A user click transfers the customer order number or similar field value from the ERP page to the Fulfillment redirect in a URL query (`README.md:4-5`, `content.js:48-52`). The behavior of the destination, including any server-side authorization, is UNKNOWN.
- The extension exposes `sps.png` and `spshover.png` as web-accessible resources for all URLs (`manifest.json:14-19`); the buttons obtain image URLs with `chrome.runtime.getURL` (`content.js:183-250`).
- Assets are ERP order identifiers, the Fulfillment search keyword and result access, the integrity of the injected button, and the extension's requested browser permissions (`manifest.json:6`). Credentials and secret stores in this repository: none identified. Any credentials used by the ERP or Fulfillment services are UNKNOWN.

## Assessment finding in this repository

The following comes from an assessment; it has not necessarily been confirmed live:

- **Informational — Deep-link browser extension requests scripting and activeTab permissions that its code never uses.** `manifest.json:6-12`, `content.js`: injection is declared through `content_scripts`, while the script calls `chrome.runtime.getURL`, not `chrome.scripting` or `chrome.tabs`. The assessment lists internal staff as the attacker and reach as not established.

## Out of scope and assumptions

- ERP and Fulfillment servers, their data stores, deployment, and access policies are outside this repository. Their implementation and protections are UNKNOWN.
- The README calls this a proof of concept (`README.md:4-5`); production deployment and supported browser versions beyond Manifest V3 are UNKNOWN.
- No attack paths were supplied in the assessment context. Whether the unused permissions have any exploitable effect in a deployed build is UNKNOWN.
