# Host these docs

This repository holds the approved public documentation for **autheo-os/autheo-dev-docs**. The 49 documents are Markdown under `site/`. A small Next.js app in `web/` renders them to a static export, and the result is committed in `dist/`. **Serve `dist/` as plain static files: no build, server or SPA fallback is needed on the host.**

**[Read the live documentation](https://autheo-dev-docs.shadw.app/).** The site is deployed at that address and is also valid for Vercel. The [GitHub repository](https://github.com/autheo-os/autheo-dev-docs) is the source view, not the rendered website. This repository has no GitHub Actions workflows turned on.

This documentation deployment does not verify an AUTHEO product deployment. The site keeps **noindex, nofollow** pending a separate indexing decision; this is **not access control**.

## Host settings

- Publish directory: **`dist/`** (the root `vercel.json` sets `outputDirectory` to `dist`; `dist/vercel.json` sets `.`, so either Root Directory works).
- Build and install commands: **none**. `fluid.json` points `static_dir` at `dist`.
- Entry file: `dist/index.html`. A root `index.html` redirects to it for other static hosts.
- Every document has a real `.html` file. Do not add a catch-all SPA rewrite.
- The repository root stays plain static: it holds no framework dependency, so a host does not try to build it as one.

## Edit and regenerate

Edit the Markdown under `site/`; `publication.json` is the exact public page list. Then:

~~~sh
npm ci --ignore-scripts
(cd web && npm ci)
npm run docs:build
npm test
~~~

`docs:build` renders the Markdown, runs the Next.js static export and rewrites `dist/`, then checks every page: one heading, body text equal to the Markdown, every local link and fragment, the search index and the deploy files. After editing a page run `node scripts/provenance.mjs --update` and commit `dist/` together with the source.

## Preview

Serve `dist/` with any static file server, for example `python -m http.server` from inside `dist/`, and open the printed address.

## Operator release checklist

- Preserve source-backed, design/planned and unknown status statements.
- Keep the reviewed public documents and the confidentiality exclusions.
- Confirm applicable rights and official support or security contacts; this viewer adds neither a license grant nor invented contacts.
- Decide separately whether to remove noindex or configure a domain.
- Smoke-test the public URL, including a direct reload of a document, and record the release commit and date. Local checks alone do not establish a live deployment.
