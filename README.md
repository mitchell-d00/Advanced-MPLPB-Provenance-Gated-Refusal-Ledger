# Advanced MPLPB — JavaScript project API hub

## Start here and how this tool fits

**Use this for:** Try several project APIs in one browser workspace. Browser-local project API hub and evidence console.

**Start here:** [Open the browser site](https://mitchell-d00.github.io/Advanced-MPLPB-Provenance-Gated-Refusal-Ledger/). Example: Open the project API hub, run a bundled smoke check and inspect the evidence report.

**Requires:** A browser. The hub bundles its selected engines; deployment probes are separate online actions.

**Relationship to Combined MPLPB:** A separately deployed hub bundles a pinned Combined engine alongside calculator and pendulum APIs. Combined also retains its own Advanced-mode history; the repositories and releases are separate.

[Combined MPLPB](https://github.com/mitchell-d00/Combined-MPLPB-A-closed-local-ledger-of-pages-that-answers-only-from-those-pages) · [This tool in Nabu](https://nabu-observation-index.games-inc-5395.chatgpt.site/projects/advanced-mplpb-provenance-gated-refusal-ledger/) · [Choose a tool by task](https://nabu-observation-index.games-inc-5395.chatgpt.site/tools/)

Choose this entry with its own prerequisites, version and evidence. Catalog links
do not make every feature a dependency of Combined or transfer test results
between products.

**Version 0.3.0 · project API hub · provenance-gated console**

**[Open Advanced MPLPB](https://mitchell-d00.github.io/Advanced-MPLPB-Provenance-Gated-Refusal-Ledger/)**: it runs entirely in your browser, with no account, API key or server.

Advanced MPLPB brings **Combined MPLPB, Mitchell Tech and Pendulums** into one
browser-local JavaScript hub, usable on the live site or localhost. Run their
bundled APIs, inspect deployment assets, retain test evidence and follow the same
release checklist across projects: current docs, automated tests, browser checks
and deployment verification.

The **Project API hub** provides project/live/CI links, a JSON playground,
individual/all-project smoke checks and evidence-required release checklists.
The existing **Evidence console** retains strict source gates, calculator and
conservation checks, and an exportable hash-linked refusal ledger. Composition
requires a supported source answer; page retrieval alone cannot unlock it.

```js
await AdvancedMPLPBHub.ready();
await AdvancedMPLPBHub.call('calculator','calculate',['sin(pi/2)+2^3']);
await AdvancedMPLPBHub.checkAll();
await AdvancedMPLPBHub.checkDeployment('pendulums');
AdvancedMPLPBHub.exportReport();
```

Read the [hub API guide](docs/HUB_API.md) for adapters, local deployment URLs,
check scope and export formats. API calls execute the pinned bundled engines.
Deployment probes explicitly fetch a chosen project's asset; they report HTTP
status and hashes, rather than claiming to execute that remote API.

> One owner returns. Two owners stop. No owner refuses.

## Built from three projects

| Project | What Advanced MPLPB uses | Repository | Live site |
| --- | --- | --- | --- |
| **Combined MPLPB**: a closed local ledger of pages that answers only from those pages | The unchanged full Python engine in WebAssembly for page ownership, seals, provenance, delivery profiles, refusals and provenance-gated page retrieval (`MPLPB.retrieve`) | [Repository](https://github.com/mitchell-d00/Combined-MPLPB-A-closed-local-ledger-of-pages-that-answers-only-from-those-pages) | [Open Combined MPLPB](https://mitchell-d00.github.io/Combined-MPLPB-A-closed-local-ledger-of-pages-that-answers-only-from-those-pages/) |
| **Mitchell Tech V120.2**: a self-teaching scientific and graphing calculator | The unchanged calculator page and its numeric `window.MitchellTech.calculate` path, in radians. Its CAS, graphing and Mr. E tutor stay in the original app and are not called here. | [Repository](https://github.com/mitchell-d00/Mitchell-Tech-V120.2-A-self-teaching-scientific-and-graphing-calculator-) | [Open Mitchell Tech](https://mitchell-d00.github.io/Mitchell-Tech-V120.2-A-self-teaching-scientific-and-graphing-calculator-/) |
| **Pendulums**: a top-down 3D spherical-pendulum sandbox | The unchanged `physics.js`: the 240 Hz RK4 integrator with projected constraints, measured energy E and vertical angular momentum Jz | [Repository](https://github.com/mitchell-d00/Pendulums) | [Open Pendulums](https://mitchell-d00.github.io/Pendulums/) |

Each project is pinned to an exact commit selected on 2026-10-27. These are
reproducible snapshots, not automatically tracking upstream `main`. Later
upstream documentation updates do not change the bundled engines:

| Project | Pinned commit | Copy in this repo | Changes |
| --- | --- | --- | --- |
| Combined MPLPB | `d2f92a89` | `upstream/MPLPB/` → built into `web/vendor/mplpb/` | None. Matches the commit except one bulky archive listed in `UPSTREAM_OMISSIONS.json`. |
| Mitchell Tech | `07693fea` | `upstream/MitchellTech/` → `web/vendor/calculator/index.html` | None. The app file is byte-identical. Three test-output JSON files were regenerated by running the upstream tests. |
| Pendulums | `39670130` | `upstream/Pendulums/` → `web/vendor/physics.js` | None. Byte-identical. |

The engine code is unchanged here; the calculator snapshot has the generated
test-output differences listed above. Rebuilding `web/` from these copies
reproduces the shipped files byte for byte. `verify_assets.py` checks the 35
listed `web/` and `src/` files against `ASSET_SHA256.json` on every push; it does
not compare the full upstream trees or validate a deployment.
The hub uses bundled same-origin copies for queries and calculations. Only an
explicit deployment probe contacts a selected project site.

## Why this is a separate project

Each of the three projects stands alone and knows nothing about the others.
Advanced MPLPB is the layer that connects them. It changes none of them, and
adds what does not belong in any one of them:

- **It adds an API and release hub.** Three fixed adapters, a JSON playground,
  deployment probes and per-project evidence checklists work in the hosted app
  and localhost.
- **It adds a cross-engine gate.** Composed calculator and physics work can only start
  from an MPLPB answer that is supported, with intact source identity and quoted
  body evidence. Neither the calculator nor the pendulum sandbox has a notion of
  source authority, and MPLPB has no notion of numeric or dynamic checks.
- **It enforces the split between two contracts.** *Retrieve page* returns a
  cited page marked `answer_supported:false`. *Supported answer* requires source
  support. Only the second can unlock composition, and the console checks source
  identity and quoted evidence again at its own gate.
- **It keeps one ledger across all three engines.** Receipts for retrievals,
  refusals, calculations, conservation checks and kill tests are hash-linked
  in a single exportable session.
- **It pins exact versions.** Upstream repositories keep changing. This repo
  freezes the commits above and verifies the shipped files by SHA-256, so the
  measured results stay reproducible.

## The retrieval repair (now in Combined MPLPB)

The repair was developed here in 0.2.0 and merged into Combined MPLPB as
[pull request #18](https://github.com/mitchell-d00/Combined-MPLPB-A-closed-local-ledger-of-pages-that-answers-only-from-those-pages/pull/18)
(commit `d2f92a8`). It now lives only there. This repository uses it unchanged,
and Combined MPLPB's own `tests/test_page_retrieval.py` holds its tests.


Version 0.1 scored 20/56 because its console sent the historical
**page-retrieval** benchmark through MPLPB's narrower **supported-answer** API.
That was an integration error. The unmodified legacy retrieval reader scores
50/56 on the same questions, which matches the upstream record.

Version 0.2.0 fixed the integration and the reader itself:

1. A discourse wrapper such as “what does it mean if …” no longer adds the
   irrelevant word “mean” to the page lookup. Quantities, polarity, subjects and
   modifiers are kept.
2. When majority-scope and full-prose matching find no owner, a complete
   multi-term `when-to-use` situation clause can select the page that declares it.
   All matching owners are kept. There is no ranking, synonym generation, external
   source, probe-ID lookup or answer synthesis.
3. Generic-topic matches refuse when their proposed owners leave out a requested
   term that eligible pages explicitly exclude. This is not a global ban: a real
   owner of that term can still claim it.
4. A new `MPLPB.retrieve` API checks the selected page against the existing
   provenance gate. If the page is rejected, retrieval stops rather than choosing
   another owner.
5. The console separates **Retrieve page** from **Supported answer**.

The corpus, all 56 questions, expected owner IDs, frozen hashes and existing test
assertions were not changed to get this result.

## Measured results

| Frozen set | v0.1 console (strict-answer path) | Original retrieval reader | Repaired provenance-gated retrieval |
| --- | ---: | ---: | ---: |
| Historical 56 | 20/56 | 50/56 | **56/56** |
| Additional historical 30 | 11/30 | 22/30 | **22/30** |
| Adjacent historical 20 | 10/20 | 15/20 | **16/20** |

- The six repaired cases are `op02`, `om03`, `om04`, `om08`, `ot04` and `ot07`.
  No previously correct case regressed across the 106 frozen probes.
- 12 mismatches remain in the additional sets, including three wrong page
  retrievals. They are listed in [the repair report](docs/RETRIEVAL_REPAIR.md).
- The 56 were used to design the repair, so 56/56 is a regression result, not
  evidence of independent generalization.
- **56/56 is page retrieval, not 56 supported answers.** The strict-answer path
  scores 22/56 and still declines all 32 questions that expect a page return.

The benchmark is byte-identical to upstream commit
`2af5a58711783ecffc95acb4b6113832c40d2780`, SHA-256
`fd0f8b1d61a206dcbb612fdc7503ab339a09ec02aebf576b27554c1fb4cb9076`. Raw results
are in [`evaluation/retrieval-repair/`](evaluation/retrieval-repair/).

## Use it

**Online:** open the [live site](https://mitchell-d00.github.io/Advanced-MPLPB-Provenance-Gated-Refusal-Ledger/).
It loads the full engine, about 37 MB, at startup. Computation then runs in the
browser tab. A warmed tab can query locally without network access; offline
reload is not guaranteed, and there is no service worker or installable offline
package.

**Locally:** clone the repository and serve `web/`:

```sh
python -m http.server 8000 --directory web
```

Then open http://localhost:8000. Opening `web/index.html` directly as a file
does not work, because the split runtime is loaded with local `fetch` requests.
Use HTTPS hosting or localhost. You need WebAssembly, Web Workers, IndexedDB,
Web Locks, local storage and Web Crypto. Keep only one MPLPB runtime open per
origin and browser profile: the hidden engine holds the upstream single-writer
lock. Close another Advanced/Combined MPLPB tab on that origin if startup stops.

Start with the [user guide](docs/USER_GUIDE.md), including the five console modes,
delivery profiles and ledger export limits. The [documentation index](docs/README.md)
lists operational and historical guides.

**From code or an AI agent:** use `window.AdvancedMPLPB` in the open page:

```js
await AdvancedMPLPB.ready();
await AdvancedMPLPB.retrieve('what does it mean if the guard has gone over', {corpus:'studio', profile:'internal'});
await AdvancedMPLPB.query('What is Dungeons and Dragons?', {corpus:'logic', profile:'internal'});
await AdvancedMPLPB.calculate('sin(pi/2)+2^3');
await AdvancedMPLPB.checkDynamics({duration:10, damping:0});
AdvancedMPLPB.exportSession();
```

This is a page-local JavaScript API, not a network service. See
[docs/AGENT_API.md](docs/AGENT_API.md).

## Test and rebuild

Requires Python 3.10+ and Node.js 18+. CI uses Python 3.13 and Node 22.

```sh
python scripts/test.py            # non-browser composition, integration, upstream retrieval and Node suites
python scripts/test.py --full     # adds all 674 upstream MPLPB Python tests (several minutes)
python scripts/verify_assets.py   # SHA-256 check of every file in web/ and src/
python scripts/evaluate_retrieval.py --output evaluation/current-retrieval.json
```

Every push and pull request runs `test.py` and `verify_assets.py` in GitHub
Actions (**Composition regression checks**). Its separate Chromium job installs
Playwright and the matching browser, then checks both the candidate console and
the deployed site. See [testing and evidence](docs/TESTING.md) for exact scope
and current results. Both candidate-hub and deployed-console Chromium checks
passed in [run 40887912028](https://github.com/mitchell-d00/Advanced-MPLPB-Provenance-Gated-Refusal-Ledger/actions/runs/40887912028);
pre-merge deployment testing observes the old live version.

Running the upstream Mitchell Tech suites rewrites their result files under
`upstream/MitchellTech/tests/`, with last-digit floating-point differences.
Review those changes and restore only generated reports before committing; see
[development](docs/DEVELOPMENT.md). Do not reset the whole tests directory if it
contains intentional work.

Browser-only upstream suites need their own Playwright/Chromium setup. The new
`node tests/browser.cjs` checks this combined console. The Node integration test
runs the real Python bridge, calculator code and physics engine with a stubbed
DOM; its results alone do not test rendering or browser storage.

To rebuild `web/` from `upstream/` (the result matches the committed files):

```sh
python scripts/build.py                                   # downloads the hash-pinned Pyodide 314.0.7 core
python scripts/build.py --core-archive pyodide-core-314.0.7.tar.bz2   # offline
python scripts/update_assets.py                           # record new hashes after an intentional change
node scripts/test_wasm.mjs /path/to/extracted/pyodide evaluation/current-wasm.json
```

## Website

GitHub Pages publishes this repository from **main / (root)**, as Pendulums
does, and redeploys on every push. The root [`index.html`](index.html) forwards
to the app in `web/`, and `.nojekyll` makes Pages serve every file as-is.

Alternatively, set **Settings → Pages → Source: GitHub Actions** and run the
**Publish GitHub Pages manually** workflow. It publishes `web/` itself as the
site root, without rebuilding anything.

## Repository layout

| Path | Contents |
| --- | --- |
| `web/` | The complete app as served: project hub, console and bundled engines |
| `src/` | Editable console and orchestration sources (copied into `web/`) |
| `upstream/` | Unmodified snapshots of the three projects at their pinned commits |
| `tests/` | Composition guards and real-engine integration |
| `scripts/` | Test, build, benchmark, asset-hash and release-packaging commands |
| `evaluation/retrieval-repair/` | Frozen benchmark, before/after outputs, per-case changes and test logs |
| `docs/` | User, API, development and testing guides; repair evidence and validation limits |
| `ASSET_SHA256.json` | Hashes of every shipped app file, checked by CI |
| `RELEASE_SHA256.json` | Snapshot manifest for the packaged release; not a rolling checksum of current main |
| `UPSTREAM_OMISSIONS.json` | One bulky upstream archive left out on purpose, with its hash and source URL |

## Limits

- Retrieval does not prove semantic support, source truth or authorship. Composition
  still requires a supported source answer before calculator or physics work.
- The bundled Dungeons & Dragons example exercises control flow and independent
  numeric checks. It is not a scientific link between a game definition and
  pendulum dynamics.
- The ledger is browser-local and exportable, not a shared or externally signed
  log. A same-origin script can rewrite local storage. Hash chains show byte
  consistency, not who created the content. Browser quota and the 2,000-record
  cap limit storage, so export significant runs.
- Browser validation scope and current results are recorded in
  [docs/VALIDATION.md](docs/VALIDATION.md). Chromium checks do not establish
  cross-browser compatibility, cross-origin CORS behavior or independent human
  performance. Evaluation protocols are in `web/protocols/`.

## License

The original orchestration code and documentation are MIT-licensed ([LICENSE](LICENSE)); see [license scope](LICENSE_SCOPE.md). The three upstream
projects, their corpora, the embedded Python/Pyodide runtime and other resources
keep their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
