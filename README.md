# AUTHEO developer documentation

## [Read the documentation →](https://autheo-dev-docs.shadw.app/)

The link opens the **rendered documentation website**. [This GitHub repository](https://github.com/autheo-os/autheo-dev-docs) holds its source and tools.

The 44 documents are Markdown in `site/`. A Next.js app in `web/` renders them to a static export that is committed in `dist/`, which is what Shadw and Vercel serve with no build step on the host. Search runs in your browser. GitHub Actions workflows are turned off.

- [Documentation home](https://autheo-dev-docs.shadw.app/)
- [API reference](https://autheo-dev-docs.shadw.app/reference/api.html)
- [Hosting guide](https://autheo-dev-docs.shadw.app/deployment/index.html)

## Edit and build

Markdown lives in `site/`; `publication.json` lists every published page. After editing:

~~~sh
npm ci --ignore-scripts
(cd web && npm ci)
npm run docs:build
npm test
node scripts/provenance.mjs --update
~~~

Commit the Markdown, provenance and regenerated `dist/` together. Generated references: `node scripts/gen-mcp-reference.mjs --source ../autheo-MCP` and `node scripts/gen-devhub-reference.mjs`. Never upload an unfiltered local checkout, Git history, dependencies or credentials.
