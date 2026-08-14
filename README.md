# Bodera — Public

Public-facing pages for the **Bodera** iOS app. This repository contains no application source
code; it exists so the privacy policy and terms of service have stable, publicly reachable URLs.

Those URLs are required by the Apple App Store and by third-party API providers (Oura's developer
portal requires both before it will approve an application for more than 10 users).

## Pages

| Page | URL |
|------|-----|
| Home | `https://edwardayala.github.io/Bodera-Public/` |
| Privacy Policy | `https://edwardayala.github.io/Bodera-Public/privacy.html` |
| Terms of Service | `https://edwardayala.github.io/Bodera-Public/terms.html` |

Served by GitHub Pages from the `main` branch. Plain HTML — no build step, no dependencies.

## Editing

Edit the `.html` files directly and push to `main`; Pages redeploys automatically.

**When you change either document, update its "Last updated" date.** Both pages tell readers that
prior versions remain visible in this repository's commit history, so that history is part of the
promise — avoid force-pushing over it.

## Accuracy

Both documents describe how the app actually behaves — no servers, no analytics, and network
access restricted in code to three named hosts. If that behaviour changes, these pages must change
in the same release. A privacy policy that overstates its guarantees is worse than one that
never made them.

Neither document has been reviewed by a lawyer. They are written to be accurate and plain, which
is not the same as being legally sufficient for every jurisdiction.
