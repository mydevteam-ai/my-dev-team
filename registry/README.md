# Model registry and shared prompt partials

The single source of truth for the models my-dev-team may route to and for
the prompt partials its agents share. The sync scripts in `scripts/` generate
the app's native files from it.

This folder used to be the separate `my-dev-team-config` repository, shared
with the VS Code extension (my-dev-team-vs-code). It moved here on
2026-12-19, when the VS Code extension and the IntelliJ plugin were frozen.
Its history stays in that repository (last commit `944b4b5`). The VS Code
files can still be generated on demand, so the extension can be brought back
with the current model list (see "Exporting for the VS Code extension").

## Layout

| Path | What it is |
|---|---|
| `registry/models.yaml` | The model registry - every model my-dev-team may route to |
| `registry/partials/*.md` | The shared prompt partials - cross-cutting prompt blocks the agents embed |
| `scripts/sync_models.py` | Generates `llms.yaml` (and on demand the VS Code catalogue) from `models.yaml` |
| `scripts/sync_partials.py` | Copies the partials into the agent config (and on demand into the VS Code extension), GENERATED-marked |

The unified agent config format (TODO 1.3) is converged as of 2026-07-03:
one include syntax (`{{ include <name> [if [not] <flag>] }}`), one capability
vocabulary, shared sampling keys (`temperature`/`top_p`/`top_k`) and
render-or-strip `{{tools}}`/`{{skills}}`/`{{environment}}` placeholders in
both loaders.

## Syncing

```sh
# from the repository root
python scripts/sync_models.py
python scripts/sync_partials.py

# pre-commit guard: writes nothing, exits 1 when generated files drift
python scripts/sync_models.py --check
python scripts/sync_partials.py --check
```

The scripts write:

- `src/devteam/config/tools/llms.yaml`
- `src/devteam/config/agents/partials/*.md` (the shared subset)

**Never edit those generated files by hand** - edit `registry/models.yaml` or
`registry/partials/*.md` and re-run the sync. Every generated file carries a
GENERATED marker; the partials sync only ever overwrites or deletes files
carrying that marker, so each app can keep hand-written app-local partials
(e.g. my-dev-team's `no-ask.md`) in the same directory. Requires Python 3.10+
and PyYAML (`pip install pyyaml`).

### Drift guard

`tests/test_registry_sync.py` fails while any generated file is stale, so the
test suite catches a forgotten sync or a hand-edited generated file. The
committed `.githooks/pre-commit` runs the same `--check` before every commit.
It resolves a Python interpreter itself - preferring the repository venv,
since a bare `python` on PATH may lack PyYAML - and when no interpreter with
PyYAML exists it warns and lets the commit through rather than block it. Git
does not activate committed hooks by itself; enable it once per clone:

```sh
git config core.hooksPath .githooks
```

### Exporting for the VS Code extension

The VS Code extension is frozen, so its checkout is neither written nor
checked by default. To bring it back, export into its checkout:

```sh
python scripts/sync_models.py --vscode ../my-dev-team-vs-code
python scripts/sync_partials.py --vscode ../my-dev-team-vs-code
```

That writes `src/engine/config/models/*.md` (one file per model on a VS Code
provider, stale files deleted) and `src/engine/config/partials/*.md` in that
checkout. The extension's own pre-commit hook still looks for the old
`../my-dev-team-config` checkout; point it at this repository when the
extension is revived. The IntelliJ plugin needs no export: it runs the engine
bundle built by the VS Code extension. The tests keep the export working, which
is why the registry keeps fields only the export reads (`label`, `notes`,
`triage_only` and the unique maximum of `complexity_fit`).

## Registry schema (`models.yaml`)

Each entry under `models:`:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Stable registry id. Becomes the vs-code model id and `<id>.md` file name |
| `label` | yes | User-facing display name (vs-code model picker) |
| `provider` | yes | Primary hosting provider (see the provider matrix below) |
| `also_via` | no | Extra providers serving the same model - the Azure mirrors. Places a copy in those `llms.yaml` sections |
| `via_models` | no | Provider-to-model mapping for an `also_via` backend whose deployment name differs from the primary model id |
| `model` | yes | Provider-specific model name: the Ollama tag or the API model id |
| `context_window` | no | Tokens. Omit when unverified - consumers then skip context-window checks |
| `thinking` | Ollama only | Whether the reasoning stream is enabled (my-dev-team's per-model Ollama flag) |
| `triage_only` | no | VS Code export only: eligible for the internal triage classifier, never real work |
| `auto_route` | no | Defaults to `true`; `false` keeps a model explicitly pinnable while excluding it from Auto/provider routing |
| `capabilities` | yes | Unified vocabulary (below), dense absolute scores in `[0, 1]` |
| `complexity_fit` | yes | Score multiplier per task complexity (`low`/`medium`/`high`), unique maximum required |
| `pricing` | yes | `{input, output}` in USD per million tokens. `null` until seeded from LiteLLM's pricing registry (TODO 3.1); `0` for local models |
| `notes` | yes | Prose note on the model's strengths - becomes the body of the VS Code export's `.md` file |

Top-level, consumed only by my-dev-team's `llms.yaml`:

- `providers` - per-provider runtime defaults such as Groq's `rpm` request
  budget.
- `compound_providers` - pseudo-providers (like `free`) whose members reference
  registry ids; each member is emitted with an explicit `provider:` field so
  the factory dispatches to the real backend.
- `aliases` - LiteLLM model-name aliases for cost tracking, passed through.

## Shared prompt partials (`partials/*.md`)

Cross-cutting prompt rules (TODO 1.4), shared with the VS Code export: each partial is one
`.md` file whose frontmatter carries `name` (must match the file stem) and
`description`, and whose markdown body is the block. An agent prompt embeds it
with the unified `{{ include <name> }}` directive (both loaders normalise the
name - a leading path and a trailing `.md` are stripped); my-dev-team
additionally supports a conditional clause, `{{ include <name> if [not]
<setting> }}`. Bodies must not contain stray `{` or `}` - my-dev-team feeds
the resolved prompt to a LangChain template - and the sync validates this.

The six partials: `untrusted-data` (the prompt-injection guard, embedded by
every agent in both apps), `clarify-guidance` (the "ask sparingly" bar:
vs-code's triage/responder schema guidance, my-dev-team's Product Manager
when `--no-ask` is off), `scope-discipline` (strict scope + the
over-scaffolding ban), `code-style`, `faithful-reporting` and `tdd`.

## Unified capability vocabulary

One superset merged from both apps (TODO 1.2), used **verbatim by both
routers** since vs-code 0.79.0 widened its enum (the sync used to fold the two
code capabilities into `coding` and rename `fast-utility` to `speed`; vs-code
still accepts those legacy names as aliases in hand-written config like
`myDevTeam.customModels`):

`reasoning`, `code-generation`, `code-analysis`, `classification`,
`planning`, `fast-utility`, `structured-output`, `long-context`.

Scores sit on one dense absolute scale (the vs-code convention, kept as the
fresher of the two): 0.9x means frontier-grade, 0.5 middling, 0.3 weak. The old
my-dev-team catalogue used sparse archetype weights instead; those entries were
re-scored onto the dense scale when they moved here.

## Complexity scale

One scale, my-dev-team's `low` / `medium` / `high` naming (TODO 1.2). The
registry keeps the more expressive `complexity_fit` multipliers; the sync
derives vs-code's single `tier` as the argmax of `complexity_fit`
(`low`=`simple`, `medium`=`moderate`, `high`=`complex`), which is why the
maximum must be unique.

## Provider matrix

Each app only receives models on providers it can instantiate. Keep these
lists (in `scripts/sync_models.py`) in sync with my-dev-team's
`LLMFactory._instantiate()` and vs-code's `config/providers.ts`:

| Provider | my-dev-team | vs-code |
|---|---|---|
| ollama | yes | yes |
| groq | yes | yes |
| anthropic | yes | yes |
| openai | yes | yes |
| google | yes | yes |
| deepseek | yes | yes |
| grok (xAI) | yes | not yet (TODO 3.6) |
| mistral | yes | not yet (TODO 3.6) |
| azure-openai / azure-anthropic | yes | not yet (TODO 3.6) |
| zai | yes | yes |
| llamacpp | not yet (TODO 2.11) | yes |

## Adding or changing a model

1. Edit `models.yaml` (new entry, score change, retirement).
2. Run `python scripts/sync_models.py`.
3. Commit the registry and the regenerated `llms.yaml` together, and update
   `docs/llm.md` where the visible model set changed.

Only register models that are actually available (e.g. pulled in Ollama) -
the router assumes every registered model can run.
