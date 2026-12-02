# Platform Docs (Public Knowledge Base) — Repo Guide for Claude

> **Per-repo CLAUDE.md.** Loaded only when working inside this repo. The
> SDD Constitution lives in `../eudistack-platform-dev/CLAUDE.md`.

## Identity

Public-facing **Knowledge Base** for the EUDIStack platform: user
guides, API references, integration tutorials, FAQ. Distinct from
internal SDD docs (which live in `eudistack-platform-dev/docs/`).

> Audience: external developers, customers, partners. Tone: tutorial /
> reference / formal.

## Tech stack

- **MkDocs** (Material theme via `overrides/`) — config in `mkdocs.yml`, deps in `requirements.txt`.
- Custom domain via `CNAME`. Generated site committed under `site/`.

## Common commands

| Task | Command |
|------|---------|
| Install deps | `pip install -r requirements.txt` |
| Dev server | `mkdocs serve` |
| Build | `mkdocs build` |
| Deploy (GitHub Pages) | `mkdocs gh-deploy` |

## Conventions

- Every page exists in **Spanish** (`page.md`, default locale) and **English** (`page.en.md`, mkdocs-static-i18n suffix structure). A change to one language goes to the other in the same PR.
- **As-Is and To-Be.** Developer guides and OpenAPI contracts describe what is deployed in `stg`. What is defined but not deployed goes in a closing "Próxima versión" / "Next version" section, never mixed into the steps. A coming breaking change gets a warning box at the top of the guide.
- **Writing: ASD-STE100 at about 80%.** One instruction per sentence; instructions ≤ 20 words, descriptions ≤ 25; active voice ("la API responde…", not "se rechaza con…"); simple tenses; one word for one meaning.
- Code examples must be tested and pinned to a version.
- API references generated from OpenAPI specs in the backend repos when possible.
- Screenshots: WebP preferred, captions mandatory, alt text for accessibility.

## Developer page templates

Every Issuer and Verifier page under `docs/developers/` follows one of three templates. Same section names and order in ES and EN. Sections in brackets are optional.

**Overview** (`issuer/index`, `verifier/index`):
1. `# Integrar con el <Emisor|Verificador>` and a short intro.
2. `## Qué puedes hacer`: table Operación | Para qué | Guía.
3. `## Cómo encaja tu sistema`: a Mermaid diagram and short bullets.
4. [`## Elige tu camino`]: when there is more than one integration path.
5. [Own sections]: concepts the guides share (life cycle, delivery modes, client registration).
6. `## Tu recorrido`: numbered steps with links, from access to production.
7. `!!! info "Lo que describen estas páginas"`.

**Task guide** (issue, query, revoke, quickstart, access, login, broker, M2M, SSO):
1. `# <Title>`, equal to the nav label, and one sentence with what you get.
2. Buttons: the matching API reference as primary (`.md-button--primary`), one related guide as secondary.
3. `??? tip "¿Cuándo usar esta guía?"`, `??? info "Requisitos previos"`, `!!! abstract "En resumen"` (numbered steps that link to the sections).
4. `## Cómo funciona`: the Mermaid diagram of the flow.
5. `## Paso N: <imperative>` (capital after the colon), or own sections when the guide is not a sequence.
6. `## Errores`: one table. APIs: HTTP | `type` (or `error`) | Causa | Qué hacer. Browser flows: Situación | Qué pasa | Qué hacer. [`??? question "Solución de problemas"`] after it.
7. `??? warning "Consideraciones de seguridad"`.
8. [`## Próxima versión`].
9. [`## Referencia`]: reference data the guide owns (token contents, lifetimes).
10. `## Siguientes pasos`: bullets, each with a link, the reference contract last.

**API reference** (`api-reference/issuer`, `api-reference/verifier`):
1. `# Referencia de la API del <Emisor|Verificador>` and what the page covers.
2. Buttons: the overview as primary, M2M authentication as secondary.
3. `## Antes de empezar`: two-column table with addresses, authentication, tenant, authorization or signing, errors.
4. [`## Estado de cada API`]: when the service has more than one API.
5. One section per API or topic.

Rules for all templates: `---` between `##` sections. Link text uses the page title. No A/B/C letters in titles or links (only in the decision diagram).

## What NOT to put here

- Internal SDD specs (those live in `eudistack-platform-dev/docs/EUDISTACK-NNN-*/`).
- Architecture decisions internal to the team (those live in SAD §ADR).
- Sensitive operational info (runbooks, credentials, internal URLs).

## Git workflow

- **Squash merge to `main`.** Conventional Commits.

## References

- Constitution: `../eudistack-platform-dev/CLAUDE.md` (internal repo, not publicly linked)
- Figma page **10 Knowledge Base**.
