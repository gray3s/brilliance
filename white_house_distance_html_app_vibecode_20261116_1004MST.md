# Vibecoding Brief: Create a Right-Clickable “Distance From the Trump White House” Webpage

Created: 2026-11-16 10:04 MST  
Project: `white-house-distance`  
Target: A safe, local-first HTML application that users can right-click, open in Firefox, and run without installing anything.

## Required outcome

Use this brief to create the actual runnable webpage and its local support files. Do not return only a plan, mockup, explanation, or code listing.
The finished project must contain an obvious `index.html` at its root. A user must be able to right-click that file, select `Open With Firefox`,
and immediately see a polished page reminding them how far they are from the Trump White House. Opening the page must not require a terminal,
local server, build command, installer, account, browser extension, network connection, or technical knowledge.

## Product vision

Build a polished single-page app that tells a user how far their current location is from the Trump White House. The experience should feel immediate,
friendly, trustworthy, and understandable to a nontechnical user. It must be an HTML-based project that runs without installation, compilation,
accounts, advertising, analytics, or a backend service. A user should be able to download the project, open `index.html`, and use it safely in a
favorite browser. If a browser blocks location access for a local file, the interface must explain the limitation and offer manual coordinate entry.

## Definition of distance

Report the great-circle, straight-line distance from the user's coordinates to the White House at latitude `38.8977` and longitude `-77.0365`.
Calculate it locally with the Haversine formula. Display miles and kilometers, rounded sensibly for the precision supplied by the browser. Never
claim mathematical exactness beyond the available location accuracy; show the browser-reported accuracy radius and label the result as an estimate.

## Core user experience

Present a clear title, a short privacy statement, and a prominent `Use my location` button. Do not request location permission until the user presses
that button. While locating, show calm progress feedback. On success, display the distance in large type, both measurement units, the coordinates,
the reported accuracy, and the time of the reading. Include `Check again` and `Enter coordinates manually` actions without forcing a page reload.

Manual entry must accept valid decimal latitude and longitude values, validate their ranges, and calculate the same result without geolocation access.
Use plain-language errors for denied permission, unavailable location, timeouts, unsupported APIs, invalid entries, and local-file browser restrictions.
Do not blame the user. Include brief instructions for enabling location or using manual mode, but never pressure anyone to grant permission.

## Privacy and safety requirements

Keep all calculations in the browser. Do not transmit, save, log, fingerprint, cache, or otherwise retain the user's location. Do not load maps,
fonts, scripts, styles, images, telemetry, APIs, or other resources from the network. Do not use cookies, local storage, service workers, pop-ups,
iframes, redirects, `eval`, dynamically injected executable code, or third-party dependencies. The app must remain useful while completely offline.

Treat all manual input as untrusted. Parse it strictly as numbers, reject non-finite values, enforce latitude from `-90` through `90` and longitude
from `-180` through `180`, and render messages with safe text APIs rather than HTML insertion. Add a restrictive Content Security Policy suitable
for the final file layout. Do not present political advocacy, visitor guidance, security-sensitive information, or claims of affiliation with the
White House, the United States government, or any public official. This is only a geographic distance calculator.

## Technical shape

Use standards-based HTML5, modern CSS, and vanilla JavaScript. Prefer three small, readable files at the project root: `index.html`, `styles.css`,
and `app.js`. Keep the code simple enough to audit. Use semantic HTML, progressive enhancement, visible keyboard focus, sufficient color contrast,
responsive sizing, and reduced-motion preferences. The complete interface must work with keyboard navigation and common screen-reader landmarks.

Use `navigator.geolocation.getCurrentPosition()` with documented, conservative options. Put the Haversine calculation in a pure function using an
Earth mean radius of `6,371.0088 km`, and derive miles with `0.621371192237334`. Normalize display behavior deliberately and keep full precision
inside calculations. Explain in source comments that GPS accuracy, device sensors, and Earth's non-spherical shape limit real-world precision.

Direct opening through a `file:` URL is the primary launch path. Because browser security policies differ, detect unavailable geolocation cleanly
and keep manual coordinate entry fully functional. Add an optional note that serving the same static files from `localhost` or HTTPS may enable
geolocation in stricter browsers, but do not require a server and do not add a server script, package manager, build system, or runtime dependency.

## Visual direction

Use a restrained civic visual language without copying official government branding: warm white, deep navy, muted red accents, generous spacing,
and a single centered result card. Favor clarity over decoration. A subtle compass or distance motif may be created with CSS only. Make the status,
result, privacy promise, and manual fallback visually distinct. The design should remain attractive from a narrow phone viewport to a desktop screen.

## Project deliverables

Create the runnable app files at the project root and a concise `README.md` explaining direct-open usage, privacy behavior, browser permission rules,
manual fallback, calculation method, accessibility features, and known accuracy limits. Add a dependency-free browser test page only if useful; do
not introduce Python, Node.js, npm, remote libraries, generated bundles, package metadata, containers, or any installation step anywhere in RPA2.

## Acceptance checks

Verify known-coordinate calculations against independently derived Haversine values, including the White House itself, antipodal-like points, and
locations near the international date line. Confirm rejection of empty, malformed, infinite, and out-of-range inputs. Exercise permission allowed,
denied, unavailable, timed-out, and unsupported paths. Confirm the app remains functional offline, makes zero network requests, stores no location,
contains no external resources, and produces no console errors during normal use. Test keyboard-only use, narrow-screen layout, and reduced motion.

The finished handoff must let a cautious user inspect the small source set, open `index.html`, decline location access if desired, enter coordinates
manually, and receive an honest distance estimate without exposing personal data or installing anything.
