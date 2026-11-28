# precis v0.2 — design notes

> **Agent-maintained.** Entries are notes from past sessions, not edicts;
> verify anything load-bearing against the code or with the user. This is
> for decisions not visible in `src/`, not a ledger: no session logs or
> score deltas (git history has them), and delete an entry once its work
> ships. Contracts on an interface belong in its doc comment.

## Design philosophy

- **Make invalid states unrepresentable over validating with tests.** Prefer
  newtype wrappers, sealed enums, and constructor invariants to runtime
  checks that catch the same bugs after construction.
- **Release prefers invalid output to a panic.** Hot-path asserts are
  `debug_assert!`; release builds tolerate walker contract violations
  rather than abort. The end-of-run budget cross-check follows the same rule.
- **Plan files are ephemeral; design rationale lives in the repo.**
- **Simplify over validate.** When a feature would need extra validation,
  consider whether collapsing the design eliminates the need.
- **Output is a verbatim subset of the source.** No paraphrasing,
  summarization, or invented content under any circumstances. Allowed
  transforms (full lines, prefix+ellipsis truncation, bare-ellipsis
  markers) are documented on `Render` in `src/content.rs`. Walkers emit
  `Full` lines only; `Truncated` and `Ellipsis` serve the North Stars.

## North Star process

- North Star documents (`tests/north-stars/<fixture>.toml`) are agent-drafted,
  human-reviewed, and **frozen** before implementation iterates against them.
  Implementation changes do not edit them. Scores are only comparable within
  one freeze of the corpus.
- **Training vs validation tier.** Training fixtures get a full divergence
  report and drive calibration; validation fixtures get a one-line score
  and are held out for overfit detection. The holdout (their NS files and
  sources too) is enforced by process — the `iterate-divergence` skill —
  and the validation surface stays thin on purpose: a rendered snapshot
  or per-row diff would re-expose what the holdout hides.
- **The answer-key tooling is behind the `eval` feature.** `divergence`,
  `north_star`, `ns_loader`, `ns_simulate`, the `Deserialize` derives on
  the `content` types, and the `serde`/`toml` dependencies compile only
  with it, so `cargo install precis` neither builds nor exposes them. A
  path dev-dependency of the crate on itself turns the feature on for
  every test and example build, which keeps `cargo t`, `cargo lint` and
  both examples unchanged; `cargo publish` strips that dev-dependency.
  Because of it `cargo lint` never checks the build without `eval`; the
  warnings `cargo run --release` prints do. Code reachable only from
  these modules goes behind the feature or into them.

## The subset property

The scheduler stops on the first top-ranked batch that doesn't fit, after
spending what is left on the longest affordable prefix of that batch
(`src/scheduler.rs`): its first listing entries, its first source rows, or,
for a code batch, its first items taken whole, so the cut never lands
inside a signature, statement or field. The exception is an item too
large to chunk (a function body that is one long `match`, a constant
table): it is split into rows, since whole it showed nothing below the
budget that held all of it. Every decision taken at a smaller
token budget is also taken at a larger one, so the smaller output is a
subset of the larger, and the divergence metric replays one schedule per
fixture instead of running the walker per budget. Skipping an ill-fitting batch
for a smaller one would break this.

Under a char budget, batches rank on the budget they draw down faster,
because the char cap of the plugin's shell hooks (plugin 0.2 and
earlier) binds before its token budget on large repos and token-only
ranking underpriced deep indentation and long listings exactly there.
The subset property therefore holds across runs that share one
chars-per-token rate, not across runs that vary only one of the two
budgets. The grid runs uncapped; this was judged on plugin-mode output
of external repos. The hooks-module plugin runs uncapped, so only those
older installs and an explicit `--char-budget` take this path.

## Only the root README is read as a document

The markdown walker reads one document: the root README (Markdown, then
reST, then AsciiDoc), or a single named file. Every other `.md` is a
listing row, including the files the host harness already loads
(`CLAUDE.md`, `AGENTS.md`, skills, rules), so they need no special
case: an NS that ranks their content as primary is an NS-author error.
Pricing other docs' sections or outlines at any tier bought the wrong
pages (translations, migration guides, nested package READMEs) and
never reached the ones answer keys rank.

- **Root build and contributing guides** (`BUILDING.md`, `INSTALL.md`,
  `CONTRIBUTING.md`, `README.DEVELOPER`, …), the documents a README
  sends builders to, yield one `CommandBlock` each and nothing else,
  taken only under a command-titled heading: a guide's first block is
  as often a commit template, a fork's clone or a package-manager
  install as a build step. Retried for guides whose stem is itself a
  build word (`INSTALL.md` with no build heading) on 236 real
  repositories: both guides it reached showed an install of the
  published package. The grid barely sees guides, so they were judged on real-world
  output. `AGENTS.md` stays out: Claude Code loads it in place of a
  missing `CLAUDE.md`, and in all 26 repositories of the eval,
  robustness and breadth corpora that have both, one is a symlink to,
  an `@`-import of or a copy of the other. Eval answerers see neither
  file, so judges asking for `AGENTS.md` content measure the eval, not
  the product.
- **Only sections titled for building, testing, running or development
  sell a `CommandBlock`**: their leading shell blocks, one per top-level
  section, behind the outline, with the section gated on it (the
  scheduler allows overlap only with ancestors). Install and setup
  titles are a fallback, read only where the section has no
  build/test/run block, and only for a block that works in the
  checkout (clones the repository, runs `make` or a relative-path
  script, or names a build/test/run step): their other blocks are
  library `npm install x` lines, prerequisite installs, credential
  exports and sample output. Taking every install/setup block cost
  −0.0008 at 3000 and bought those on 236 real repositories.
  Within a section, a block under a heading naming a platform or
  environment (Nix, Docker, Windows, macOS, …) is taken only when no
  other is: a guide's first block is often an alternative route.
- **Back matter** (license, contributing, sponsors, …) emits no section
  text but keeps a command-titled subsection's block, since a
  Contributing section's Testing is the dev workflow. The outline keeps
  back-matter headings: answer keys read it as the README's table of
  contents, `Star History` included.
- **Chrome** (badges, logos, rules, link definitions, nav menus, and
  tables of contents: lists whose items mostly open with an in-document
  link) is left out wherever it sits, section bodies included. Catalog
  READMEs lose their category contents list with it. A reST README's
  chrome is the same set in its own syntax: comments, hyperlink
  targets, substitution definitions, `image`/`figure`/`raw`/`contents`
  directives, and paragraphs of bare substitution references, grid-table
  badge rows included.
- **A document batch cut short by the budget never leaves a fence or
  `<pre>` open**: a verbatim block's opening and closing rows are one
  unit, taken before its body. This covers README sections and the
  head of any other Markdown file (`plaintext::floor_batches`). Taking the block whole instead cost the
  grid .003 at 1000 tokens, because the partial then lost the head of
  the example.
- A repository that exhausts the pool before the budget gets one more
  round: the head of every listed file no batch touches
  (`plaintext::floor_batches`), ranked among themselves only, so it
  never displaces a priced batch.

## Gitignore and containment

- **The corpus runs with the gitignore filter inert**: `clone_fixtures`
  strips `.git`, so gitignore handling is covered only by unit tests
  (their oracle is git's walk, `git ls-files --others
  --exclude-standard`), and the heavy-directory blocklist
  (`should_skip_dir`) is what bounds traversal on every fixture and on
  any tree that isn't a repository.
- **Matching is pattern-only; the index is never read**, so a force-added
  file matching an ignore pattern is hidden.
- **Nothing outside the walk root, and nothing it hides, surfaces.**
  precis runs unattended on untrusted checkouts whose output is pasted
  into agent contexts, so containment belongs to the listing layer
  (`fs_util::list_dir`, `resolved_kind`) and every consumer inherits
  it. A link lists only when its resolved target is inside the root and
  nothing on the way down to it is internal or ignored; only regular
  files and directories list; a non-UTF-8 name doesn't list, since
  consumers reopen entries by their listed name. A link to a file in its
  own directory (`CLAUDE.md -> AGENTS.md`) lists but is never read
  through (`walker::is_refused_by_name`): its text shows under the
  target's row, not twice. A link to a file elsewhere in the tree
  (`readme.md -> packages/next/README.md`) still reads, since the
  target's row may be deep below anything the budget reaches.
- **Every content read is admitted and bounded.** `WalkCtx::read_source`
  reads a path only when its directory's listing admits it as a file,
  which holds the manifests workspace discovery and Python's
  `__init__.py` ancestry open by fixed name to the listing's rules
  (refused reads as no declaration). `SourceCache::get` then reads only
  a regular file of at most `MAX_SOURCE_BYTES` with no NUL byte,
  decoding bytes that aren't UTF-8 as U+FFFD. Everything the cache
  holds, text and line index, is charged to one run-wide
  `SOURCE_CACHE_BYTE_CAP`, whole files and the floor's heads
  (`get_head`) alike: the parse cap alone left the reads walkers make
  without parsing (the C++-header probe, fallback-language and prose
  files) unbounded. Every read, whole, gated by a caller's byte limit
  (`get_within`) or a head, goes through the one reader
  (`SourceCache::read`). The spine survey and the vendored-directory probe (the
  root `.gitattributes`) read through `read_source` too, and the
  renderer reads the root `.gitmodules` through the same listing check
  (`SourceCache::get_listed_within`); the floor reads heads of listed
  files only.
  Workspace membership
  canonicalizes member manifest paths without reading them, and the TS
  engine's nearest-`package.json` probe is a stat, which follows links
  but reads nothing.
- **Credential files never render, whichever walker reads them.**
  A credential file name (of the path or its link target,
  `walker::is_refused_by_name`) or a PEM/PGP private-key block with key
  material under its armor (`walker::holds_private_key`) is refused by
  `SourceCache` for everything it reads, so a refused file lists by name
  only — a single-file walk of one included, since naming the file
  doesn't make its secrets safe to paste; no walker carries a check of
  its own. A head cut off inside a private-key armor counts as holding
  one. The name rule exempts samples (`*.example`,
  `*.sample`, `*.template`, `*.dist`), source code and documents, which
  are about credentials rather than holding them. A URL's password
  (`scheme://user:PASSWORD@host`) and the quoted literal of a
  credential-named key (`password: "…"`, `API_KEY = "…"`) are redacted
  where rows are formatted (`render::redact_secrets`), so it holds for
  every walker and the floor, and for costing as well as output. Only
  a quoted, space-free literal with a letter, or of digits alone,
  counts: an unquoted value can't be told from a variable or a type by
  the line alone. Punctuation doesn't exempt a literal (generated
  passwords hold `$`, `%`, brackets); only a placeholder's whole shape
  or a whole interpolation inside it (`${…}`, `{name}`, `{{ … }}`, `%s`,
  `env(…)`, `<…>`) does. Documents (`.md`, `.mdx`, `.rst`, `.adoc`) keep their
  literals, which are placeholders (`API_KEY='your-key'`). Other
  secrets in ordinarily named config are not detected.

## Cross-language vs language-specific concerns

Value heuristics, ranking signals and render conventions are
cross-language; only what depends on a grammar belongs in
language-specific code. **Don't accidentally specialize cross-language
code to a single language.**

- Walker dispatch is a closed-set enum. Per-walker run state goes in
  named fields on `WalkCtx`, not a `TypeId` bag or thread-local.
- Manifests (`Cargo.toml`, `pyproject.toml`, `package.json`) share one
  ontology — identity, operational, runtime dependencies — priced once
  in `value.rs`; walkers only map their tables and keys onto it.
  Development and peer rosters, author/URL metadata and tool config are
  not emitted. A workspace's primary member is the member directory
  named after the repository, for Cargo and JS alike. A private root
  `package.json`'s entry-point scripts (build/test/lint/…) price at its
  identity value, since that identity is nearly empty; pricing every
  root's scripts that way lost 0.001–0.0025 at 1000–1442.
- A Makefile or justfile short enough to render whole keeps every
  recipe body but its housekeeping ones' (release, dist, install, clean,
  …). Keeping only build/test/run bodies lost 0.001 at 3000: NS keys buy
  dev-workflow recipes with arbitrary names (init, serve, e2e), and
  format recipes too.
- A root Makefile too long to render whole shows only the rules of its
  conventional targets (`all`, `build`, `test`, `check`, …) with their
  recipes, not its `.PHONY` declarations. Keeping the one-target ones
  gave one large runtime's Makefile 130 rows of target names, though
  it scored Score(3000) +0.0003, where a small file's target names are
  bought; keeping those that name several targets, the author's command
  list in some files, scored no better (1000 −0.0005, 3000 ±0, avg7 −0.0001) than
  dropping them. A `help` recipe is left at its head: with its `echo`
  lines, three repositories' Makefiles went from read to unread.
- A root manifest in any other format (Maven, Composer, Cabal, sbt,
  CMake, GitHub Actions, …) gets no walker of its own: the
  plaintext fallback renders its flat surface, which in these formats is
  the identity block, priced as one. Besides the root, only
  `src/` and the directory named after the repository count as the
  project's own; other nested module manifests are left to the listing,
  since they repeat the root's identity.
- Whether precis has a parser for a language must not decide which part
  of a repository wins. The plaintext fallback's declaration surface
  prices like a parsed declaration when its file is in the tree's
  primary language (most essential source bytes), and the dominant-file
  rule reads the same primary language, so a core written in an
  unparsed language is not crowded out by side clients the code engine
  parses. Its depth excludes the directories that spell the file's
  declared `package`/`namespace` (JVM, .NET and PHP layouts mirror the
  package path), or a Java library prices below its root build script.
  A .NET project directory named `Root.Suffix` over `namespace Root`
  counts as one of those directories; one spelling the whole namespace
  (`CliFx.Tests/` for `CliFx.Tests`) does not, since peripheral projects
  are named that way and no role rule damps them. Under a non-essential
  directory the discount does not apply: a test tree mirrors the
  namespace it tests, and discounting it let test surfaces take a
  library's budget. Nested Gradle scripts are module manifests, left to
  the listing.
- **A fallback row shows once per run.** A line whose trimmed text an
  earlier fallback file's surface or whole-file batch holds is left out
  of the later file's: prologues every file opens with (`open! Core`,
  `<script setup lang="ts">`, `pipeline {`, an author line) repeated
  under up to 59 files of one 8,000-token render.
  "Earlier" is emission order, which follows the schedule and never the
  budget, so the subset property holds; the first holder may go
  unscheduled, which costs nothing worth showing. Two parts keep it from
  reshaping ranking: a skipped line still counts toward a complete
  roster, or C++ headers whose column zero is a shared `namespace`
  descended into class bodies and priced out their siblings; and the
  surface's value scales by the share of the lines it passed over that
  are new, or near-copies (scripts differing in one name) ranked above
  real surfaces for being cheap. Block closers and one-word lines
  (`let`, `in`, `else`) never count as shown: they are syntax whose
  meaning is their position, and discounting them demoted every Nix
  file for sharing `let … in` with its siblings, a root `flake.nix`
  included.
- A fallback surface carries no imports: they say what a file uses, and
  in a roster among many files their rows cost the next file's
  declarations. Its four-declaration level stop keeps a roster compact;
  only the single-file outline descends past it, and only into type
  bodies. Extending the dir-mode roster the same way cost library-file
  breadth (8,000-token renders of fallback repos: 1,616 -> 1,490 files
  with rows) at a flat grid.
- Past its declaration cap, a fallback roster keeps, within each rank,
  the declarations the rest of the file names most, not the first ones:
  file order showed a big entry file's first helpers and never its
  dispatcher or its main API. A name counts only after a declaring
  keyword, before a parameter list or as a shell function, so calls and
  prose that open blocks keep file order. Flat on the grid; on the
  real-world corpus, the share of swapped-in rows whose name another file
  uses rose from 70% to 77% (plugin) and 80% to 84% (8,000 tokens).
- `hack/` is not a non-essential role, though example and sample trees
  are. In every real-world repository that has one as dev tooling
  (Kubernetes and its staging modules, moby, a Helm chart), it holds
  the scripts the root Makefile or the chart's generated templates route
  through (build, test, validation, codegen), and in facebook/infer a
  `lib/hack/` is the Hack language's models. Demoting it hid moby's
  `hack/make.sh`, `test/` and `validate/`, and the blind A/B preferred
  the output that showed them in both presentation orders.

## Output notation

- **Score is a poor judge of row formatting.** Re-pricing rows
  re-prices the NS too, so a denser format scores roughly as if the
  budget had changed. Source rows at column 0 lost on the grid and in a
  pairwise A/B eval on fresh repos, where judges found flush-left
  excerpts hard to attach to their files. Rows stay nested under their
  file.
- **o200k charges for leading spaces only in steps:** a run of two or
  more spaces before a digit costs two tokens whatever its length, and
  ` …\n` costs the same one token as `\n`. Indent width is therefore a
  character cost, not a token cost — which is also why line numbers are
  not right-aligned.
- **`(submodule)` has no `--help` legend line.** An empty directory the
  root `.gitmodules` names renders `(submodule)` rather than `(empty)`,
  which read as "nothing here" where the content lives in another
  repository. `--help`'s legend rides in every plugin session as the
  `summarize` tool's description, while the marker shows in 11 of the
  236 breadth and robustness repos' plugin output; the word already
  tells an agent where the content is, so the legend is left to the
  README.

## Code engine (`walker::code`)

Source languages share one declaration ladder: a language module's
`extract` returns a `FileModel` (contract in `walker/code/model.rs`),
and the engine alone builds batches from it. Decisions a new port
must not undo:

- A `CodeKey` is identified by `(rung, file, decl index, chunk)`, never
  by source line (a container and its first member can share a row), and
  row ownership is a ledger that drops a conflicting row, not an
  assertion that fails the run.
- **One value table:** `value::code_rung_value` per rung and one chunk
  exponent. `Names` sits well below `Decl`, or a roster in every file
  outranks entry-file declarations, docs and manifests. A roster is
  priced per entry, and an entry is a roster row. A `Whole`
  declaration's `Decl` is a roster too (a struct's fields, a class's
  member names): it scales by `roster_mass` of its body entries, or a
  large class ranks below its own members' docs. A re-export-only
  roster stays at the `Names` tier, or barrels outrank root listings at
  small budgets, and its re-export rows stop adding value past
  `MAX_REEXPORT_ENTRIES`: counting every row of a hundreds-of-names
  barrel ranked each of its chunks like a declaration roster, ahead of
  the modules it re-exports. Counting a statement as one entry instead
  cost 3000 −.0024 (answer keys rank short export blocks early). A
  Rust re-export's attribute rows count inside the cap: counting them
  outside it changed neither the grid nor any of 236 real-world renders.
- **Per-language pricing enters only through `is_entrypoint`** (a depth
  pin), `file_weight` and what `extract` hides. Entry-file,
  private-declaration, member and front-door file factors, a roster head
  premium and a chunk tail decay were each removed at flat or better
  score, as were extraction refinements; re-adding one needs a fresh
  measurement:
  - the TS/JS module doc and JSDoc paragraph splits;
  - unexported declarations in TS/JS entry files;
  - Rust badge-paragraph skipping and rustdoc fence-aware paragraphs;
  - hiding impls of hidden types;
  - C decoration-row paragraph splits and the C banner cutoff on
    declaration docs;
  - rostering a Python `__init__`'s third-party imports spelled
    `X as X` or listed in `__all__` (0 of 572 real-world renders used
    it);
  - keeping Go methods on an unexported type an exported function
    returns (0 of 572 real-world renders changed);
  - AMD/UMD factory unwrapping, Python `@overload` stub hiding, Rust
    declaring-macro invocations (`bitflags!`, `cfg_*!`), Go
    `Deprecated:`, and C recovery for all-caps macro invocations (each grid ±0.0002 avg7, at most three
    plugin-mode renders of 236 changed).
- **Measured again and kept** (2026-09-26): the sibling-reference roster
  chain (size-only ordering cost 3000 −.0069); the Lua identity table
  (3000 −.0025); TS one-hop publishing of factory callees and signature
  types, and object-argument containers (grid-flat, but without them
  axios loses `createInstance`, React components lose their local props
  types, and `defineComponent({…})` / hereby `task({…})` render as raw
  code); the Go methods-only-file listing (without it such a file lists
  only its `//go:build` row); C parse-debris skipping (stb and
  miniaudio roster their guard `#define`s) and the gate-doc walk; the
  `#if !defined(X)` header-guard spelling (grid-flat, but without it
  every header in a project using that spelling rosters its guard `#if`
  and `#define`, and a header that also holds an implementation section
  becomes one opaque gate that hides its whole API); C recovery for
  prototypes ending in an attribute macro (`int f(void) NOEXCEPT;`;
  grid-flat, but without it one such prototype makes its enclosing
  feature gate opaque, hiding every other declaration in it); Go
  directive comments in the head rather than the doc (as doc paragraphs,
  `//nolint:x` became a file's package doc at doc priority, the failure
  the TS/JS directive skip below exists for; avg7 −.0001).
- **TS/JS docs skip linter / coverage directives** (`// @ts-ignore`,
  `/* istanbul ignore next */`): without the skip, a directive that is a
  declaration's only comment became its whole doc, at doc priority.
- **Lua file-local functions are listed**: hiding `local function`
  declarations measured 3000 −.0020.
- **Rows that condition or define a file's exports join its roster**:
  a Go `//go:build` constraint, a Lua module's top-level `return` and
  `setmetatable(…)` call.
- **Program flow is an extraction decision.** A program's `main` (and
  the file's other functions when `main` has at most two top-level
  statements) and an export-free TS/JS entry script's top-level control
  flow are `Whole` declarations, priced at the `Decl` tier. As a
  `ModuleDoc` they outranked library code at the default budget.
- **Signals that rank every batch of a big module higher** (line-count
  weights, class members as roster entries) buy the module's
  declaration dive, not its roster, and lose.
- **A directory's rosters open in a chain.** A roster's ratio is
  `value / (tokens per row)^k`, so unchained, a directory's rosters sit
  in a narrow band and open shortest-rows first, whatever each file's
  role. Each non-entry file's `Names` head chunk is instead gated on the
  previous file's: most sibling references first (Python imports, Go
  names another file of the package declares), then largest, with
  non-essential files last: by path, or by content when the language
  says so (`FileModel::non_essential`: a Go file whose only exports are
  methods on unexported types; ranked by its sibling references, it
  opened ahead of the package's API files). Values are untouched: every
  value-model fix tried (a prior for sibling mentions, a steeper roster
  exponent, a depth pin beside entry files) lifted code over README and
  manifest batches and lost. Reference signals for C `#include`, Rust
  `crate::`/`mod` and TS/JS relative imports ranked no better than size
  (C's most-included headers are utility headers) and were dropped.
- **A barrel opens the chain of the modules it re-exports.** Beside an
  entry file that only re-exports (no declarations of its own), the
  siblings its re-export rows name lead the chain, and the first one's
  roster head is gated on the barrel's last roster chunk and priced at
  the barrel's pinned depth. Priced as an entry file, the barrel alone
  outranked every module under it, so a monorepo's packages showed only
  their `src/index.ts` (8,000-token real-world renders: 96 barrel-only
  directories in 17 repos → 35 in 15; plugin: 16 in 9 → 12 in 7; grid
  3000 +.0018, avg7 +.0005). The ordering alone was worth +.0015 at 3000
  but fixed none of those directories. Measured and rejected: extending
  the rule to entry files that also declare (answer keys read a package
  `__init__`'s full re-export list before its core module: 3000 −.0014
  to −.0032); gating the barrel's second chunk on the module instead
  (the barrel shrank but the module still didn't open, and the budget
  went to test listings); lifting the module's whole roster rather than
  its head (a type-definition module filled the budget).

## Copies are named, not listed

A directory whose entries repeat names kept elsewhere appears in its
parent's listing but is never expanded: a translated mirror
(`pages.ar/` beside `pages/`), an unpacked upstream release
(`prism-master/` with its own license), a documentation generator's
HTML output, and each project under a third-party directory. So is a
directory the root `.gitattributes` declares not the repository's own
code (`lib/libc/** linguist-vendored`), unless a later line may
un-vendor something under it (`lib/libc/src/** -linguist-vendored`,
`=false`, `!`); a single-star pattern (`lib/*`) marks only entries, not
a subtree, and is ignored. Only the run root's `.gitattributes` is read,
matching the other root-relative rules, and through `read_source`, so a
link out of the tree or to a FIFO declares nothing. A declared vendored directory
that is itself a third-party directory keeps its listing, which names
its projects. A license of its own does not mark a directory as an
embedded upstream: on the robustness corpus most such directories are
the repository's own packages (Dart, Erlang and Racket packages, LLVM's
subprojects) that no workspace manifest declares, and neither a
manifest or README beside the license nor license text differing from
the root's separated them from vendored copies. A generated doc site is
keyed on an `index.html` beside a generator's support file (`odoc.css`,
Dokka's `navigation.html`, Javadoc's `package-list`, Jazzy's
`docsets/`, …), not on a directory name: a hand-written `docs/` holding
a Doxygen stylesheet template has no `index.html`. Listing a
page-per-declaration tree of thousands of directories fills big budgets
with names that restate the API, and pricing those listings slows the
walk. Wide siblings that repeat an earlier sibling's
three or more entry names are deferred rather than cut; a repeated
`Cargo.toml` + `src/` pair is a crate, and deferring those left a
toolchain's standard library unlisted while an embedded upstream beside
it was listed and parsed (20 MB of generated source). Declared workspace members
are exempt from the shape deferral and the unpacked-release cut, and
package modules (a directory with its own entry file) from the shape
deferral, because a workspace's crates or a Django project's apps share
a layout but not their code, and a listing gates discovery of the
source under it. A leaf of non-source files is deferred however few
its entries, with its own name matched as a wildcard (`aws/` holding
`aws.plugin.zsh` and `README.md`, a docs page's `index.md`). Extending
the wildcard to shapes holding source or subdirectories scored +0.0005
at 3000 but deferred source packages (rails' `actionpack/`, Go
packages, engine modules) whose code is what the listing gates. A
single-child listing run stops at a third-party directory so that its
key, not a vendored child's, is what expansion checks. These rules came
from the robustness corpus; the grid was neutral or better for each
once workspace members were exempt.

## The source spine's listings are priced up

A listing's value does not grow with the source under it, while its
cost grows with its entries, so a central directory of a few dozen
entries over a huge subtree (a monorepo's main package, a framework's
module tree) lost to small peripheral listings and stayed a bare name
even at 8000 tokens. The directories that each hold more than half of
the survey's essential source bytes form one chain down from the root,
and each one's listing head is valued twice (`fs::dir_listing_batches`).
Alternatives tried on the robustness and eval corpora and the grid:
- Weighing by file count instead of bytes made test playgrounds and
  board-support trees the spine (3000 −0.0044).
- Boosting every directory in proportion to its share of the files, or
  every directory holding 30% of the bytes, bought breadth the answer
  keys don't reward (3000 −0.0076 and −0.0021).
- Boosting a split listing's tail too spent huge spine directories'
  budget on names.
- 2× to 5× opened the same directories; 1.5× opened fewer.

The survey does not enter asset folders (`www/`, `static/`, `public/`,
`assets/`) or weigh derived artifacts (`*.min.js`), so a bundled
browser library does not become the spine, or the primary language, of
a repository written in something else. Restricting the spine to the
primary language was tried and dropped: in a mixed C/Python tree it
left no directory with a majority and unlisted the Python library.

Past the survey's entry cap there is no spine. Opening a spine
directory also opens its subdirectories' listings and its files at their
plain values, so a repository whose spine was bare trades some peripheral
rows for its names, and parses more. In a large tree those sub-listings
are many and cheap, and they outranked the root manifest and the root
build file until the budget ran out, at every budget from the plugin's
up. So until a root identity batch (a root manifest's identity block or
head, or the head of a root file named `build` with any extension, such
as `build.zig` or `build.sh`) has been
read, the best eligible one outranks any listing below the spine
(`Scheduler::top_ranked`). The rule reads only the schedule, never the
budget, so a smaller budget's output stays a subset of a larger one's.
It is bounded to the first identity batch: promoting every root
manifest and build file ahead of the spine's sub-listings cost 3000
−0.007, since the answer keys of smaller repositories want those
sub-listings early; even the first costs 1000 −0.0023 where a
workspace's long root manifest now comes before the member listings.
An identity that doesn't fit ends the schedule with its affordable
prefix, so at the plugin's budget a large workspace's `members` roster
can displace the README's build section; capping the promoted batch, or
splitting a long `members` list out of the identity block, is deferred.
A README command block does not count: it satisfied
the rule in repositories whose build file then went unread. Nor does a
`Dockerfile` or compose file. A root Makefile does since a long one
shows its build and test rules; while it rendered as its `.PHONY`
lines, promoting that roster displaced a runtime's library listing and
its build instructions. This
replaced a promotion of every root identity batch once the spine's
listings had spent 5000 tokens, which the plugin's budget never reached;
without it a very large tree at 8000 tokens spends more on names under
its spine, and less on its secondary build files. Pricing each
sub-listing by its share of its parent's source cost 3000 −0.023, and a
breadth pressure on them after 1000 to 4000 spine tokens 3000 −0.004 to
−0.007.

## Threads and resource bounds

- **Only parsing is parallel.** Everything that decides output runs on
  the main thread in walk order, so output is independent of thread
  timing only while a parse stays a pure function of the file.
  Tokenizing on workers costs about twice the CPU and doesn't pay.
- **A parse has no deadline**: a timeout would make which files extract
  depend on machine load. Inputs a grammar parses superlinearly are
  refused before the parse by a count over the source instead, as
  `python::has_costly_comment_runs` refuses long runs of `#` rows below
  a statement, which tree-sitter-python's scanner rereads at every row.
- **precis counts o200k tokens itself** (`src/tokenizer.rs`, OpenAI's
  rank file vendored) rather than through tiktoken-rs, whose `CoreBPE`
  took ~70 ms of CPU to build per run (a decoder map and a sorted token
  list precis never reads), more than the whole walk of a small repo,
  and whose backtracking pre-tokenizer made counting the main thread's
  largest cost. Tests pin the counts to tiktoken-rs.
- **The probe budget is per probe, not per run**, so a directory's
  inventory answer depends only on that directory; an answer the budget
  cut short is not cached. `hides_everything_in` is uncapped on purpose:
  it only descends through directories with nothing visible, and a
  capped answer would list each of them as `(empty)`. A run-wide cap
  was tried: the rows it keeps expose the subtree to
  listings and inventory probes, which doubled user time on 0.3M- and
  1.2M-entry trees of ignored build objects.

## The Claude Code plugin

`plugins/precis` is a hooks module (`hooks/precis.ts`), tested with
`claude plugin test plugins/precis` and checked with
`claude plugin validate plugins/precis`. It ships only as the
`precis-<target>` marketplace entries, archives that
`scripts/plugin-archives.py` builds (ported from alignment-hive's) with
the release's binary for that target at `bin/`, so plugin and binary
always match. `plugins/precis-legacy` is the plain `precis` entry: the
0.2 shell hooks, frozen, plus a band row offering this machine's entry.
The two share `hooks/notice-band.tsx` (alignment-hive's, verbatim) and
`hooks/switch.tsx`, kept identical by `plugin_shared_files_match`. What
the API leaves implicit, as observed on Claude Code 2.1.301 to 2.1.327:

- **The overview is `prompt.submit` context on a session's first
  prompt**, and on the first after `/clear`, computed in that hook so it
  is never stale and its run is the hook's own `$` call (another hook's
  pending call doesn't stop the 10 s hook budget). A flag arms it:
  `session.start` sets it when `$.session.turns()` is 0, so a resume or a
  reloaded plugin doesn't send it again, and `session.end` sets it only
  for reason `clear`, since neither `/clear` nor an in-process `/resume`
  is followed by a `session.start`. Not after a compaction. Subagents
  submit no prompts, so they don't get it. Subagents sometimes need not
  to know the repo, and a compaction summary already carries the paths
  the conversation used. A slash command's submission (or a prompt a hook
  drops, or one interrupted before it entered) leaves it for the next
  plain prompt, so a session that only runs
  a skill gets none; whether context attaches to a command's submission
  is undocumented. On an interrupt (checked headless on 2.1.332) the
  engine cuts the overview's precis run, which rejects `aborted` with
  `next.signal` already aborted, so the hook logs nothing then; an
  interrupt while the prompt is beneath makes `next` reject
  `remote-cancel`. Either way the hook re-arms. Rewinding past the first prompt drops it for good. Until 0.2.2 it was a `classic.SessionStart`
  answer, but where an organization manages Claude Code (Team and
  Enterprise plans, any machine with managed settings) the built-in
  `cc-plugin-sec-default` continues past every `classic.*` hook of a
  plugin the person installed, and past their `prompt.context`,
  `prompt.section` and `prompt.attachment` hooks too, while `prompt.submit`
  and its context stay theirs. A `prompt.context` block would also reach
  every subagent and come back after each compaction. The wrong-platform
  and legacy switch rows are set from `session.start` for the same
  reason. Prompt context isn't held to a command hook's 10,000-character
  cap, but the model reads only a head of an entry past 100,000
  characters (about a 25,000-token budget). Tested by seating
  sec-default's own source (`anthropics/claude-code` `mods/sec-default`)
  with `--plugin-dir` and user-settings `prependPlugins:
  ["sec-default@inline"]` under a scratch `CLAUDE_CONFIG_DIR`.
  The built-in id doesn't seat that way on a machine with no managed
  settings, and `CLAUDE_CODE_MANAGED_SETTINGS_PATH` isn't read. Under
  sec-default, a refused `tool.register` (an `allowedMcpServers` policy)
  leaves the overview, labelled as precis's own output.
- **The tool follows Read's decision on its path, and serves an ask at
  `tool.run`** (2.1.326 and later, hence `engines` `>=2.1.326`). Its
  `tool.call` hook asks `$.tool.check` for a Read of the resolved path:
  an allow runs precis there, without `next`, a deny refuses, and an ask
  goes on through `next` to the mode's decider (dialog, auto-mode
  classifier, headless refusal). A call the mode allows comes back at
  `tool.run`, on the input as allowed (a PreToolUse or PermissionRequest
  hook's rewrite included), where Read is asked again and precis runs.
  Through `next`, the dialog is the ordinary MCP one ("precis —
  Summarize", with "don't ask again"). An allow skips `next` because a
  registered tool can't be marked read-only, and headless plan mode
  refuses such a call that reaches the check (interactive plan mode, on
  2.1.327, asks). Until 0.2.3 the tool told a granted call from a refused
  one by core's error text for an unserved call, recorded the input its
  own `tool.check` hook saw to catch a PreToolUse rewrite, and missed a
  PermissionRequest one; 2.1.326 reworded that error, so every granted
  ask failed. An earlier version still put Read's ask to the user with
  `$.ui.ask`, which raised AskUserQuestion even in auto mode. Only the
  given path is checked: the walker knows nothing of Claude Code's
  rules, so a Read deny rule on a file under a summarized directory (or
  under the working directory, for the overview) doesn't hide it. The
  shell-hook plugin checked no rules at all, and an exclusion input to
  the CLI fed from per-file Read decisions was judged not needed.
- **Code Mode** (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`, where the model
  calls tools from scripts in one `REPL` tool): up to 2.1.326 it refused
  to start while any installed mod hooked `tool.call`, `tool.check`,
  `tool.judge`, `tool.run`, PreToolUse and other per-call events, by event
  name alone, so no way of serving a tool avoided it. 2.1.327 dropped
  that refusal. A script's calls of `mcp__precis__summarize` go through
  the same `tool.call` and `tool.run` hooks and the same dialog or
  classifier, and the overview still arrives as the first prompt's
  context (checked live on 2.1.327, interactive, in default, plan and
  auto modes). A hook on the tool turns off Code Mode's wait for a
  stopped result for that tool, which a call this short doesn't need.
  Code Mode isn't offered under `-p`, background jobs, Remote Control or
  the Agent SDK.
- **The bundled binary unpacks to
  `${XDG_CACHE_HOME:-~/.cache}/precis/v<version>/`**, as model-router's
  does, leaving the plugin's own directory to Claude Code; nothing
  removes older versions' directories.
  Children of `$.process.run` carry no `CLAUDE_PLUGIN_ROOT`, so the
  legacy manifest check never caps the module's runs. A plugin loaded
  from source has no bundle: `PRECIS_DEV` names the binary it runs.
- **Both plugins are named `precis`**, so the tool keeps its name and
  they share `$.state`: a switch takes its band row down before
  `/reload-plugins` hands the state to the plugin it installed. A local
  uninstall clears the local `enabledPlugins` entry a local disable
  writes, so the switch disables last.
- **Archive urls must be `https://` on a public host**, so an archive
  install can't be tried before the release publishes it; unzipping a
  built archive into a path-source marketplace entry tests the same
  files.
- **The rolling `plugin-archives` release is never "latest"**: the
  legacy plugin's updater installs the binary from GitHub's latest
  release.
- **The archive urls 404 until a first release publishes them**, and
  each release's push reaches the marketplace before its archives job
  runs; past the first release, that window serves the previous
  release's archives.

## Open items

- **Ellipsis atoms are credited on schedule content, not rendered
  output.** An NS Ellipsis atom can earn its 1-byte credit while the
  renderer emits one shared gap marker, or nothing for a blank-only
  gap. Aligning atomization with rendered deltas would re-price every
  frozen NS; revisit at the next re-freeze.
- **The answer key favours complete listings more than eval judges do.**
  Judges on fresh repos most often fault budget spent on inventories of
  test files, media and CI directories, but every listing demotion tried
  lost on the grid because NS authors rank those listings early.
  Moving that trade needs an answer-key revision, not a walker tweak.
  The exception is size-gated: pricing a listing by its non-media share
  cost the grid while it reached a three-file `media/`, and was neutral
  once it applied only from eleven media files up. Catalogs (eleven or
  more files sharing a name prefix and extension, none of them source,
  declaration or script files) share that pricing: keying them on name
  homogeneity rather than directory names moved the grid by +0.0001 at
  3000. Source files and the declarative source-text formats
  (`plaintext::SOURCE_TEXT_DECLARATIVE_EXTENSIONS`: `.tf`, `.proto`,
  `.graphql`, `.nix`, …) are exempt because a module's files and its
  declarations share a prefix by convention (`kubelet_*.go`,
  `aws_*.tf`), and scripts because a script roster names the project's
  commands.
  No answer key ranks a listing past the split size, so the long-listing
  split (`fs::listing_parts`) is invisible to the grid; it is judged on
  real repositories, where a big source directory delivered whole
  (`Lib/`, `drivers/`, `src/`) is never bought and its files never open.
  Whole listings of huge test directories still cost a render probe
  apiece.
- **The char cap serves the plain `precis` plugin only.** Its session
  hook (0.2 and later) sets `PRECIS_SESSION_HOOK`, and pre-0.2 hooks are
  recognized by their 0.1 plugin manifest (`run_by_session_hook` in
  `src/main.rs`); both keep installing the latest binary, whose uncapped
  output would overflow the hook cap. `HOOK_WRAPPER`,
  `plugin_char_budget`, `plugins/precis-legacy` and its tests
  (`tests/integration/plugin_legacy.rs`) exist for them. Drop the lot
  once those installs have switched to the per-platform plugins.
- **Very large budgets are slow.** Runs at 3000 tokens and in the
  plugin stay under 1.5 s on the largest corpus repositories, but zig
  takes 12 s at 100k tokens, llvm 14 s and TypeScript 13 s at 1M.
  Ranking is incremental (an ordered set re-ranking only the batches
  whose ratio inputs changed, and only when the ratio moved: rust at 1M
  re-ranks 200 batches per pick, and skipping the unmoved ones is what
  keeps the set at the heap's speed), so what remains is parsing every
  file of each expanded directory (nearly all of zig's time) and
  re-costing: scheduling a batch drops the cached cost of every other
  batch on its file, so a file with hundreds of batches is re-costed per
  pick (more than half of TypeScript's time at 1M). Only the CLI reaches
  these budgets.
