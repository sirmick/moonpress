# Working on Moonpress

Start with the [workflow](README.md) and [design and file formats](docs/moonpress.md). This repo owns the generator, web editor and Android reader. Nightstand owns the books.

## Local checks

Use Node.js 22 or newer. From the root run `npm ci` and `npm test`. The tests use the tracked `sample/` shelf and need no model calls. For reader changes run `(cd app && ./gradlew assembleDebug)` with JDK 17 or 21 and Android SDK 34.

Run `node moonpress/cli.js status --content ./sample` for a read-only check. Use an explicit `--content` pointing to a disposable copy for write tests. The default is `NIGHTSTAND` or the tracked fixture. `--dry-run` controls model calls. It does **not** prevent `publish` from writing packages and the catalog.

## Preserve edits and sync behavior

- Keep prompt assembly in [lib/prompts.js](moonpress/lib/prompts.js). Preserve human edits when deciding which pages to write. Stale image inputs alone must never trigger a paid redraw.
- Keep the editor's authored changes in `book.json` and generator bookkeeping in `state.json`. Share rendering between preview and packaging. The reader draws text separately, so check both device metadata and web composites.
- When changing package output, review [packageInputs](moonpress/passes/package.js) and the [render tests](moonpress/test/render.test.js). The catalog hash comes from those inputs. Rebuilding with `--force` alone cannot make readers fetch a changed rendering under the same hash.
