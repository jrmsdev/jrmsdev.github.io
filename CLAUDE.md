# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Keeping this file updated

Update CLAUDE.md whenever something worth knowing at the start of a new session changes: structural changes to the repo, new commands, changes to the build/dev workflow, new dependencies, or non-obvious constraints discovered during work. Keep entries concise — only what isn't obvious from reading the code.

## Development workflow

All development happens inside a Docker container. The typical flow:

```sh
make docker          # build the container image (jrmsdev/site)
./docker/devel.sh    # run container, mounts repo at /opt/jrmsdev/site, exposes :8045
```

Inside the container, use these Make targets:

```sh
make build    # install npm deps + run Hugo build -> ./public
make check    # shellcheck hugo/*.sh + tsc type-check + npm audit
make clean    # remove ./public and ./resources
```

The dev server (Hugo + live reload) is what runs by default when you launch the container via `docker/devel.sh`. It starts automatically via `ENTRYPOINT` → `docker/user-login.sh`.

## Dependency upgrades

```sh
./upgrade.py --check   # report only (exit 2 if upgrades are available)
./upgrade.py           # upgrade in-place (needs npm)
```

Targets:
- `HUGO_VERSION=...` in `hugo/install.sh`
- npm packages in `package.json` (and `package-lock.json`)
- GitHub Actions versions in `.github/workflows/`

It includes major versions, so run `make check` and `make build` after upgrading. The `Dockerfile` (base image `jrmsdev/claude`, `LABEL version`) is not covered.

## Architecture

Hugo static site using a fully custom theme (`themes/jrmsdev/`). No third-party theme is used.

**Theme layout** (`themes/jrmsdev/layouts/`):
- `baseof.html` — base shell; includes `_partials/head.html`
- `home.html` / `page.html` — page-type templates
- `_partials/head/css.html` + `js.html` — asset fingerprinting via Hugo pipes

**Theme assets** (`themes/jrmsdev/assets/`):
- `css/main.css` — site styles (processed by Hugo pipes)
- `js/main.ts` — TypeScript, compiled by Hugo's JS bundler (esbuild); strict mode via `tsconfig.json`

**Content** (`content/`): Markdown pages; currently `_index.md`, `cv.md`.

**Static assets** (`static/`): `w3css/` (W3.CSS framework) and `CV/` (CV files).

Hugo is configured in `hugo.yaml` at the root. The theme declares its own `hugo.yaml` (menus, minimum Hugo version).

The `HUGO_JRMSDEV_BUILD` environment variable (set to a Unix timestamp) is injected at build time by `hugo/build.sh` and `hugo/devel.sh` for cache-busting.

## TypeScript

`tsconfig.json` targets ES2019, strict mode, `noImplicitAny: false`, `noImplicitOverride: true`. Output goes to `./public` but type-checking is run with `--noEmit`. The only TS source is `themes/jrmsdev/assets/js/main.ts`.
