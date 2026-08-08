# AIManim Architecture

AIManim is a Python CLI application that converts a plain-language math prompt into a short Manim video. The implementation is organized as a staged pipeline:

1. resolve CLI configuration, provider, model, and API key
2. ask an LLM to produce a validated scene plan
3. ask an LLM to produce Manim `construct()` bodies for each scene
4. render each scene with Manim
5. repair failed scene code with the LLM when the failure is code-related
6. stitch successfully rendered scene videos into a final MP4 with FFmpeg

The package name is still `math2manim`, while the distributed CLI commands are `aimanim` and `math2manim`.

## Runtime Entry Points

The project is packaged by `pyproject.toml`.

- Python requirement: `>=3.10`
- Runtime dependencies: `pydantic`, `typer`, `langgraph`, `keyring`, `manim`
- Development dependency: `pytest`
- Console scripts:
  - `aimanim = math2manim.cli.main:cli`
  - `math2manim = math2manim.cli.main:cli`

The CLI is implemented in `math2manim/cli/main.py` with Typer. If the first argument is not a known subcommand and is not an option, the CLI rewrites it to `generate`, so both commands are equivalent:

```text
aimanim "Explain derivatives"
aimanim generate "Explain derivatives"
```

Supported subcommands are:

- `generate`
- `setup`
- `providers`
- `config`
- `doctor`

## High-Level Module Map

```text
math2manim/
  cli/
    main.py                  Typer CLI, setup, config resolution, dry-run path
  workflows/
    langgraph_flow.py        Main pipeline orchestration
  schemas/
    scene.py                 Pydantic scene and plan contracts
  providers/
    base.py                  LLMProvider interface
    factory.py               Provider registry
    openrouter_provider.py   OpenRouter HTTP client
    openai_provider.py       OpenAI HTTP client
    gemini_provider.py       Gemini HTTP client
  core/
    planner/
      scene_planner.py       LLM scene planning and plan regeneration
    codegen/
      manim_codegen.py       LLM code generation, normalization, AST validation
    renderer/
      render.py              Per-scene render and repair retry loop
    repair/
      fixer.py               LLM code repair
    executor/
      runner.py              Manim subprocess wrapper
    stitcher/
      stitch.py              FFmpeg concat stitching
    utils/
      config.py              User config file handling
      secrets.py             API key env/keyring handling
      paths.py               Manim/FFmpeg discovery and temp workspaces
  templates/
    manim_template.py        Full Manim scene source wrapper
  prompts/
    planner.txt              Planner instructions
    codegen.txt              Codegen constraints
    repair.txt               Repair constraints
    manim_skill.md           Stricter Manim generation guidance reference
```

## Core Data Contracts

Scene planning and cross-stage handoff are built around `math2manim/schemas/scene.py`.

`Scene` fields:

- `id`: positive integer, unique within a plan
- `goal`: non-empty scene objective
- `narration`: optional narration text, currently stored and passed to prompts but not rendered as audio
- `duration_sec`: must be greater than `0` and no more than `5`
- `visual_elements`: at least `1`, at most `4`
- `animation_count`: integer from `0` to `3`, default `3`

`ScenePlan` contains `scenes: list[Scene]` and enforces unique scene IDs.

These Pydantic models are the main validation boundary between probabilistic LLM output and deterministic pipeline stages.

## Provider Boundary

All LLM integrations implement `LLMProvider`:

```python
generate(prompt: str, *, model: str | None = None, system_prompt: str | None = None) -> str
```

The rest of the code only depends on this interface. Provider-specific details are isolated in `math2manim/providers/`.

Supported providers:

- `openrouter`
- `openai`
- `gemini`

Provider behavior:

- OpenRouter uses `https://openrouter.ai/api/v1/chat/completions`, requires an explicit model, and reads `OPENROUTER_API_KEY`.
- OpenAI uses `https://api.openai.com/v1/chat/completions`, defaults to `gpt-4.1-mini`, and reads `OPENAI_API_KEY`.
- Gemini uses `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`, defaults to `gemini-1.5-flash`, and reads `GEMINI_API_KEY`.

The provider factory in `providers/factory.py` maps the user-facing provider name to a provider instance.

## Configuration And Secrets

Persistent CLI configuration is stored at:

```text
~/.aimanim/config.json
```

The config shape is:

```json
{
  "default_provider": "openrouter",
  "models": {
    "openrouter": "provider/model-id"
  },
  "output_dir": "outputs",
  "temp_dir": "temp"
}
```

API keys are resolved in this order:

1. provider-specific environment variable
2. OS keyring under service name `aimanim`
3. legacy OS keyring service name `strugglemath`

The `setup` command prompts for provider, model, and API key. Keys are stored in keyring when available; otherwise they are used only for the current process. During generation, a resolved key is copied into `os.environ` so provider constructors can read it.

## Generation Pipeline

The production pipeline lives in `math2manim/workflows/langgraph_flow.py` as `run_pipeline(...)`.

Despite the filename and `langgraph` dependency, the current production flow is direct Python orchestration. `build_graph()` only creates a small placeholder graph skeleton for future stateful extensions.

The pipeline performs these steps:

1. Create or resolve a workspace directory.
2. Write `prompt.txt`.
3. Check that Manim and FFmpeg are available.
4. Instantiate `ScenePlanner`, `ManimCodeGenerator`, and `CodeFixer`.
5. Generate and validate a `ScenePlan`.
6. Write `plan.json`.
7. Generate initial construct bodies for all scenes, in parallel when configured.
8. Render scenes one by one through `render_scene_with_retries(...)`.
9. Skip individual failed or missing scene videos.
10. Fail if no scenes rendered successfully.
11. Stitch successful scene videos into the requested output file.
12. Return `PipelineResult`.

`PipelineResult` contains:

- `scene_videos`: list of successfully rendered scene video paths
- `final_video`: final output path, or `None` in failure paths before stitching
- `workspace`: run artifact directory
- `skipped_scene_ids`: scene IDs skipped because rendering failed or output video was missing

## Planning Stage

`ScenePlanner` builds a prompt from `prompts/planner.txt`, the user prompt, and CLI planning constraints:

- `min_scenes`
- `max_scenes`
- `target_total_duration_sec`

The planner requires the LLM response to be JSON with top-level key `scenes`. It strips markdown fences, parses JSON, validates the result with `ScenePlan`, and verifies that the scene count is within bounds.

If the output is invalid JSON, schema-invalid, or outside the scene-count range, the planner sends a regeneration prompt that includes the previous validation error. It makes up to `max_regeneration_attempts`, default `4`, before raising `RuntimeError`.

## Code Generation Stage

`ManimCodeGenerator` asks the LLM for code that is valid only inside `Scene.construct`.

The codegen stage intentionally does not accept whole scene scripts as final output. Instead, it normalizes common LLM response shapes into a construct body:

- strips markdown fences
- extracts the body from a returned class with `construct`
- extracts the body from a returned standalone `construct`
- drops accidental imports, classes, and function definitions when possible

After normalization, `validate_construct_body(...)` parses the body with Python `ast` inside a synthetic function and rejects:

- invalid Python
- imports
- class definitions
- nested function definitions
- `MathTex`
- `Tex`
- `.add_coordinates()`
- `.get_axis_labels()`

The LaTeX-dependent helpers are banned so generated scenes are more likely to run on systems without a LaTeX installation. The prompts steer the model toward `Text()` for labels and equations.

Each call to `generate_construct_body(...)` makes up to 3 internal attempts. The bulk codegen helper `generate_construct_bodies_parallel(...)` can run initial scene generation concurrently with `ThreadPoolExecutor`, bounded by `--codegen-workers` and the number of scenes. Each scene can also be regenerated at that layer before failing the stage.

## Scene Source Template

The final scene script is built by `templates/manim_template.py`.

Generated body:

```python
from manim import *

class SceneN(Scene):
    def construct(self):
        ...
```

The class name is `Scene{scene.id}`. Rendered script files are named `scene_{id}.py` under an attempt directory.

## Rendering And Repair

`render_scene_with_retries(...)` owns the per-scene render loop.

For each scene:

1. Write `scene.json`.
2. Write `construct_initial.py`.
3. For each attempt, build a full Manim script.
4. Run Manim through `execute_manim_script(...)`.
5. Write stdout and stderr logs for the attempt.
6. Return the rendered video path on success.
7. If the failure is classified as environmental, stop without LLM repair.
8. Otherwise, ask `CodeFixer` to repair the construct body and retry.

Environment failures are treated as non-repairable when stderr contains snippets such as:

- blocked application policy
- DLL load failure
- missing `manim`
- missing `av`

The repair prompt includes:

- the Manim stderr
- the current construct body
- the scene goal

Repairs go through the same normalization and AST validation as initial codegen. `CodeFixer.fix(...)` makes up to 3 attempts to produce valid construct body code.

Rendering is intentionally sequential, even though initial code generation can be parallel. This keeps Manim media output and per-scene retry logs predictable.

## Manim Execution

`execute_manim_script(...)` runs Manim as a subprocess:

```text
python -m manim -q <quality> <script_path> <scene_name> --media_dir <media_dir>
```

If the `manim` Python package is importable, the command uses the active Python executable with `-m manim`. If not, it falls back to a `manim` executable found on `PATH`.

The pipeline currently passes quality `l`, which maps to Manim's `480p15` output folder. The renderer also knows these expected quality folders:

- `l`: `480p15`
- `m`: `720p30`
- `h`: `1080p60`

The expected rendered path is:

```text
<media_dir>/videos/<script_stem>/<quality_folder>/<class_name>.mp4
```

## Stitching

`stitch_videos(...)` concatenates rendered scenes with FFmpeg's concat demuxer.

It writes:

```text
concat_list.txt
ffmpeg_stdout.log
ffmpeg_stderr.log
```

Only existing scene files are included. The FFmpeg command uses stream copy:

```text
ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy <output_file>
```

The pipeline supports partial output: failed scenes are skipped, and successful scenes are stitched in scene-plan order. If all scenes fail or all expected video files are missing, the pipeline raises `RuntimeError`.

## Workspace And Artifacts

Normal CLI runs create timestamped workspaces under the configured temp directory:

```text
temp/<YYYYMMDD_HHMMSS>/
```

If a generated timestamp already exists, a numeric suffix is appended.

Typical artifact layout:

```text
temp/<run>/
  prompt.txt
  plan.json
  concat_list.txt
  ffmpeg_stdout.log
  ffmpeg_stderr.log
  scenes/
    scene_001/
      scene.json
      construct_initial.py
      repair_1.py
      attempt_1/
        construct_body.py
        scene_1.py
        stdout.log
        stderr.log
      attempt_2/
        construct_body.py
        scene_1.py
        stdout.log
        stderr.log
  media/
    videos/
      scene_1/
        480p15/
          Scene1.mp4
```

If `run_pipeline(...)` is called without an explicit workspace and without `keep_scenes`, it uses a temporary directory that is cleaned up automatically. The CLI always passes a timestamped workspace, so CLI artifacts are retained.

## Dry Run Path

The CLI has a separate dry-run path inside `_run_generate(...)`.

Dry run:

1. resolves provider, model, and API key like a real run
2. plans scenes
3. writes `prompt.txt` and `plan.json`
4. generates construct bodies in parallel
5. writes per-scene `scene.json`, `construct_body.py`, and full scene source
6. prints the scene plan and generated construct bodies

Dry run skips tool preflight, Manim rendering, repair, and FFmpeg stitching.

## Reliability Boundaries

The implementation has several explicit reliability boundaries:

- Scene plans are schema-validated before use.
- Planner output can be regenerated after invalid JSON or schema failure.
- Generated code is reduced to construct-body scope before rendering.
- Generated and repaired code are AST-validated before execution.
- LaTeX-dependent helpers are rejected.
- Initial scene codegen can be parallelized but render/repair remains sequential.
- Non-repairable environment errors are separated from LLM-repairable code errors.
- Partial render success is preserved by stitching successful scenes in order.

## Current Implementation Gaps And Constraints

These are important details when extending the project:

- Voiceover flags are documented in the README, but the current CLI and pipeline do not implement a voiceover stage.
- `Scene.narration` is used as LLM context but is not turned into audio.
- `langgraph_flow.py` does not currently run the production pipeline through a LangGraph graph; `build_graph()` is a placeholder.
- The provider clients use `urllib` directly and do not currently implement streaming, structured-output APIs, or provider-specific retry/backoff.
- Code validation checks syntax and a small forbidden API list; it does not prove Manim semantic correctness before subprocess execution.
- `prompts/manim_skill.md` is a stricter reference document, but the current codegen and repair classes load only `codegen.txt` and `repair.txt`.
- The renderer assumes known Manim quality output folder names for `l`, `m`, and `h`.
- FFmpeg stitching uses `-c copy`, so all scene clips must be concat-compatible.

## Test Coverage

The tests focus on pipeline contracts rather than full Manim rendering:

- CLI root prompt argument rewriting
- configuration load/save behavior
- provider factory behavior
- secret environment/keyring resolution
- scene schema validation
- planner regeneration after invalid output
- construct-body normalization and validation
- pipeline preflight failures for missing render tools
- dry-run planner/codegen smoke behavior
- partial stitching when some scenes fail or output files are missing

Most tests use fake providers and monkeypatching. They avoid network calls and avoid requiring an actual Manim render.
