<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="OpenSSL Workshop -- Real keys &amp; chains. Graded on artifacts."/></picture>
</p>

<p align="center">
  <a href="docs/user/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quickstart-light.svg"/><img src="./brand/readme/nav-quickstart.svg" alt="Quickstart"/></picture></a>&nbsp;
  <a href="docs/DESIGN.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-design.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-design-light.svg"/><img src="./brand/readme/nav-design.svg" alt="Design"/></picture></a>&nbsp;
  <a href="ROADMAP.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-roadmap.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-roadmap-light.svg"/><img src="./brand/readme/nav-roadmap.svg" alt="Roadmap"/></picture></a>&nbsp;
  <a href="https://github.com/ciphertls-io/core"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-core-engine.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-core-engine-light.svg"/><img src="./brand/readme/nav-core-engine.svg" alt="Core Engine"/></picture></a>
</p>

<p align="center">
  <a href="#intended-behavior"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-artifact-graded-lessons.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-artifact-graded-lessons-light.svg"/><img src="./brand/readme/card-artifact-graded-lessons.svg" width="48.8%" alt="Artifact-Graded Lessons"/></picture></a>&nbsp;
  <a href="#completion-that-knows-your-release-mockup-of-the-m4-shell-tutor"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-release-aware-completion.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-release-aware-completion-light.svg"/><img src="./brand/readme/card-release-aware-completion.svg" width="48.8%" alt="Release-Aware Completion"/></picture></a>
  <br/>
  <a href="docs/DESIGN.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-design-roadmap.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-design-roadmap-light.svg"/><img src="./brand/readme/card-design-roadmap.svg" width="48.8%" alt="Design &amp; Roadmap"/></picture></a>&nbsp;
  <a href="https://github.com/ciphertls-io/core"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-powered-by-ciphertls-io-core.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-powered-by-ciphertls-io-core-light.svg"/><img src="./brand/readme/card-powered-by-ciphertls-io-core.svg" width="48.8%" alt="Powered by ciphertls-io/core"/></picture></a>
</p>

---
<!-- markframe:end -->

# openssl-workshop

<!-- markframe:block:workshop-scaffold-callout:start -->
<p align="center">
  <a href="docs/setup-review.md">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/callout-workshop-scaffold-callout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/callout-workshop-scaffold-callout-light.svg"/><img src="./brand/readme/callout-workshop-scaffold-callout.svg" width="100%" alt="SCAFFOLD · PLANNED SCOPE: No working release is claimed — examples below illustrate planned behavior"/></picture>
  </a>
</p>
<!-- markframe:block:workshop-scaffold-callout:end -->

Program priority (2026-11-12): the first delivery is the core/terminal documentation companion
([DR-008](https://github.com/ciphertls-io/core/blob/main/docs/decisions/DR-008-companion-first.md)).
The learning experience below remains later scope. It is not required to install or use the
companion; its own first lesson still depends on core M0. The first companion preview belongs
to terminal M6; this repository retains the later teaching site.


**Availability: scaffold; no working product release is claimed.** The examples below illustrate
planned behavior. Start with the [current quickstart](docs/user/README.md),
[setup gaps](docs/setup-review.md) and [design](docs/DESIGN.md).

Lessons generated from OpenSSL's own documentation for the version you pick, graded on the real
artifacts you make, planned to re-test when its cited release snapshot changes, published as a site.

Title: **OpenSSL Workshop**. Maintainer: veronaimars. Apache-2.0. A workshop built as a tribute to OpenSSL,
on OpenSSL's own documentation, maintained independently.

## Intended behavior

<!-- markframe:block:workshop-flow:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-workshop-flow.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-workshop-flow-light.svg"/><img src="./brand/readme/diagram-workshop-flow.svg" width="100%" alt="PLANNED ARTIFACT-GRADED LESSON LOOP -- PICK RELEASE → SANDBOX RUN → ARTIFACT GRADE → DRIFT RETEST"/></picture>
</p>
<!-- markframe:block:workshop-flow:end -->

- You pick an OpenSSL release. Every lesson step cites the manual section for that release.
- You run the real `openssl` in a sandbox and make real keys, requests, certificates and chains.
- The grader checks the artifact you made, not the text you typed, and tells you which section
  explains the result.
- The planned drift workflow detects changes between cited release snapshots, re-runs affected
  lessons and marks their explanations for review.
- The site shows every command with the output captured by the run that graded it.

Lessons are files anyone can read and propose changes to. The model drafts and explains; the
checks grade; a person confirms.

## A look (mockup of the M0 target)

<!-- markframe:block:workshop-lesson-mockup:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/code-workshop-lesson-mockup.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/code-workshop-lesson-mockup-light.svg"/><img src="./brand/readme/code-workshop-lesson-mockup.svg" width="100%" alt="MOCKUP 1 — PKI BASICS · LESSON 3 OF 5 · VERIFY LEAF.PEM WITH INTERMEDIATE"/></picture>
</p>
<!-- markframe:block:workshop-lesson-mockup:end -->

The grader read the files you made and ran the real `openssl` on them. The explanation quotes the manual
for the release you chose.

## Completion that knows your release (mockup of the M4 shell tutor)

<!-- markframe:block:workshop-completion-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-workshop-completion-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-workshop-completion-table-light.svg"/><img src="./brand/readme/table-workshop-completion-table.svg" width="100%" alt="MOCKUP 2 — M4 SHELL TUTOR · RELEASE-AWARE COMPLETION FOR OPENSSL REQ -NEW -KEY LEAF.KEY"/></picture>
</p>
<!-- markframe:block:workshop-completion-table:end -->

The shell completes `openssl` itself, with one line per option taken from the manual for the release
you are running, and tells you when an option you remember is gone.

## Why

The earlier public teaching module taught an end-of-life release, a chain check that passed with
a missing intermediate, and a key match that only worked for RSA, and nobody noticed for a year. Its site is
down and its repository is archived; this is where it moved.
Material that cites a versioned source and is re-tested against the real binary cannot go stale
quietly.

## Status

Scaffold. Nothing runs yet. Delivery state: `docs/PHASES.md`, proven by `hack/acceptance/`.
Direction: `ROADMAP.md`. Design: `docs/DESIGN.md`. Decisions: `docs/decisions/`.

## Layout

| Path | What |
|---|---|
| `cmd/workshop/` | the CLI (`lesson check`, `lesson draft`, `site build`, later `ask`) |
| `internal/` | lesson runner, generator, site renderer (created in M0) |
| `lessons/` | lessons as files; see `lessons/README.md` |
| `site/` | templates for the static site; output is published, never committed |
| `docs/` | design, phases, decisions |
| `hack/` | `check.sh` (scrub) and the acceptance gates |

The corpus, release images, and checks come from
[ciphertls-io/core](https://github.com/ciphertls-io/core) (`ciphertls-core` standalone Rust engine
consumed via its stdlib-only `CGO_ENABLED=0` Go SDK `github.com/ciphertls-io/core/bindings/go`,
`DR-010`).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md): the gate, the DCO sign-off (`git commit -s`), the commit
grammar, and what happens after you open an issue or a pull request. Governance is in
[GOVERNANCE.md](GOVERNANCE.md) and [MAINTAINERS.md](MAINTAINERS.md); security reports go through
[SECURITY.md](SECURITY.md). Check the issue prerequisites: lesson and product tasks depend on the unfinished M0 runner.

## Licence

Apache-2.0 (`LICENSE`). Third-party material, if any, is listed in `NOTICE`.
