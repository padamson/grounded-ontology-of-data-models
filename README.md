# GODM — a grounded ontology of data models

GODM models data models (OWL ontologies, LinkML schemas, JSON Schemas,
SHACL shapes graphs and relational schemas), their parts, the relations
between models, and the datasets that conform to them, so that
data-modeling tools and schemas share one vocabulary for what they
describe.

It is a [LinkML](https://linkml.io) ontology grounded in BFO 2020
(ISO/IEC 21838-2:2020) and the Common Core Ontologies (CCO), authored via
Noy & McGuinness's *Ontology Development 101* (N&M) method, with the build
documented chapter by chapter as an mdbook, *Building GODM*. Prefix
`godm`, namespace `https://w3id.org/godm/`.

## Authoring the ontology

Work one N&M step at a time with the
**`ontology-authoring-advance-step`** skill (*"do Step 1"*), a managed
install pinned in `skills-lock.json` alongside `mdbook-listings` and
`panschema-usage` (see `CLAUDE.md` "Agent skills"): write
`book/src/introduction.md`, then `book/src/ch01`…
`ch07`, so the rendered Chapter N is N&M Step N. Each step advances
`schema/godm.yaml` only as its worked example demands and freezes a
listing snapshot the chapter embeds. Grounding is by URI — reference reuse
vocabularies as prefixes, never LinkML `imports:`.

## Building the book

```
cd book && mdbook serve   # local preview with live reload
cd book && mdbook build   # output to book/build/
./scripts/build-book.sh   # the CI gate: mdbook build, failing on a logged ERROR
```

Preprocessors must be on `PATH`: `mdbook-listings`, the `mdbook-admonish`
fork, and `mdbook-panschema` — `scripts/install-assets.sh` installs all
three. Also once after cloning: `panschema fetch`, which downloads the
cqa contract (the schema the competency-question benchmark conforms to)
at the release `panschema.lock` pins, after which `panschema verify` /
`generate` and the pre-commit hook run offline. CI
(`.github/workflows/docs.yml`) checks the lockfile, verifies the
instance data, generates the machine-readable formats (via
`panschema.toml`), builds the book, and deploys the combined site to
Pages.

## Layout

```
schema/
  godm.yaml               # source of truth (LinkML)
data/
  godm-benchmark.yaml     # the competency questions as cqa benchmark records (Step 1)
book/                     # mdbook documenting the N&M build
scripts/                  # dev loop, rebuild, schema-path helpers
panschema.toml            # panschema manifest: generate (ttl/shacl/...) + check gates
panschema.lock            # the cqa contract's resolved checksum (written by panschema fetch)
panschema-publish.toml    # panschema's release + publish manifest
.github/
  dependabot.yml          # weekly, grouped action bumps (one PR, merged by hand)
  workflows/docs.yml
```

The schema path is read from `panschema-publish.toml` (`[files].main`), so
CI, the pre-commit hooks, and the scripts never hardcode the schema
filename.

## Dogfooding the tooling

This repo exercises [panschema](https://github.com/padamson/panschema),
`mdbook-listings`, and the `mdbook-admonish` fork. The scripts call each
producer by name and resolve it through `$PATH`, the same contract CI
uses, and every rebuild prints the binary that answered and its version,
which is what exposes a stale install. They never build a producer: you
build it in its own checkout.

### Using local debug builds

To have the scripts, `mdbook`'s preprocessors, the pre-commit hooks, and
your shell all run your local debug builds, put each producer's
`target/debug` on `PATH`. An alias is not enough. It reaches only the
commands you type, while `mdbook build` spawns `mdbook-listings` and
`mdbook-admonish` itself and reads `PATH`.

```zsh
# ~/.zshrc
export PRODUCER_ROOT="/path/to/producers"   # wherever you cloned them
for p in panschema mdbook-listings mdbook-admonish; do
  d="$PRODUCER_ROOT/$p/target/debug"
  [[ -d $d ]] || continue
  (( ${path[(Ie)$d]} )) && continue   # already on PATH
  i=${path[(ie)$HOME/.cargo/bin]}     # one past the end if absent
  path[i,i-1]=("$d")                  # insert just ahead of ~/.cargo/bin
done
```

The directories go just ahead of `~/.cargo/bin` rather than at the front,
because a producer workspace builds other binaries into the same directory
and one with a common name would shadow a system command. So the loop has
to come after whatever puts `~/.cargo/bin` on `PATH` (a
`. "$HOME/.cargo/env"` line, say); run before it, the directories land at
the end of `PATH`. panschema's `target/debug` holds `mdbook-panschema`
too. If a `cargo install`ed copy of a producer is still in
`~/.cargo/bin`, a missing debug build silently falls through to it;
uninstall it to make that fail loudly instead. To check what a script will
see, ask a non-interactive shell:

```bash
bash -c 'for t in panschema mdbook-panschema mdbook-listings mdbook-admonish; do command -v $t; $t --version; done'
```

CI installs `panschema` and the fork from their branch tips, so a debug
build of each tip is what CI runs. `mdbook-listings` comes from the
crates.io release pinned in `docs.yml`, so a debug build of its `main` can
be ahead of CI, and the published book can render a listing differently
from your preview.

### Seams for external tooling

`scripts/dev.sh` honors two optional environment variables, so a wrapper
that manages producer binaries can drive the loop without the repo
knowing about it:

- **`DEV_WATCH_EXTRA`** — space-separated extra paths to watch; edits
  there trigger a rebuild like any watched source. Never hand it a
  directory containing build output (a `target/`), which would loop the
  watcher.
- **`REBUILD_CMD`** — what to run on each change (default
  `scripts/rebuild.sh`). A wrapper that resolves producer binaries can
  point this back through itself so every cycle re-resolves — that is
  how edit-producer → site-rebuilds loops are wired.

> **panschema wasm note:** editing `panschema-viz/src` (the graph viz) does
> not rebuild the embedded wasm via `cargo build` — `build.rs` only runs
> `wasm-pack` when `panschema-viz/pkg/` is missing. Rebuild it with
> `wasm-pack build` in `panschema-viz`, or `rm -rf panschema-viz/pkg`.

## License

The GODM schema and the book are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`LICENSE`). The
template scaffolding this repo was built from is Apache-2.0
(`LICENSE-APACHE`).
