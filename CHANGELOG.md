# Changelog

Every release of apogee-lang, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

### Fixed

- Brazilian Portuguese (`pt_BR`, `pt-BR`) took Portugal's plural rule: a count of 0 now takes
  the first form, as CLDR says.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-container 0.2.1.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-package.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-package.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- Per-request locales: `Lang.setLocale` is per thread (`setDefaultLocale` for
  the app's), `Lang.withLocale`, and the `locale` middleware (route parameter,
  `?lang=`, cookie, Accept-Language; `app.locales`). Needs grav 1.12.0.
- `LangPackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.

### Dependencies

- Uses apogee-package 0.1.0, apogee-http 0.3.0, apogee-routing 0.3.0 (from their GitHub tags).

## 0.1.1 (2026-11-21)

### Performance

- Plural messages are parsed once and kept: `choice()` is about four times as
  fast.
- Placeholders are filled in one pass over the message (no sorting, no
  string per replacement): `get()` with placeholders is twice as fast.
- A lookup takes the lock once instead of up to three times.

## 0.1.0 (2026-11-20)

The first release. Needs grav 1.10.0 or newer.

- `Translator`: JSON message files per locale (groups, nested keys, sentence
  keys), placeholders, plurals with explicit ranges and CLDR plural forms, a
  fallback locale, messages added from code.
- `Locale.negotiate` for `Accept-Language`; the `Lang` facade with `trans` and
  `transChoice`.
