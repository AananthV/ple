# PLE study: benchmark, evaluation kit, and solution trajectories

Status: draft for review (task PLE-2), written 2026-12-18. Revision 2: added dev-set leaderboard results and recorded the decision to build on `agy` with Gemini models.

Decision (2026-12-18): the harness is built on Antigravity CLI (`agy`). This limits the entry to the six Gemini `google-cloud/*` models; Claude Code or another harness is out of scope.

Sources studied:

- `google-research/ple` at commit `5cf736f8b6e6f28eea71cae52de0c3bedaa88fa2` (2026-11-23): `README.md`, `docs/`, `kit/README.md`, `eval/README.md`, `eval/dev_set.yaml`, and `sample_submissions/` (mainly `agy-gemini/`).
- The Hugging Face dataset card and public file listing for `google/physical-engineerings-last-exam` (dataset commit `cff3e54`, 2026-12-11). Task payloads are gated and were not downloaded (see section 3.1).
- The PLE paper, [arXiv:2610.30537](https://arxiv.org/abs/2610.30537). Only about the first 40 percent of the HTML version was read word for word; the rest came from a summary. Figures marked "(paper, summary)" below are unverified.
- The dev-set leaderboard at [ple-bench.com/leaderboard?set=dev](https://ple-bench.com/leaderboard?set=dev), read 2026-12-18.
- Antigravity CLI ACP documentation: [CLI ACP](https://antigravity.google/docs/cli/acp/) and [ACP for editors](https://antigravity.google/docs/ide/extensions/acp/).

Not read: Kaggle discussion 756603 (requires login) and the Kaggle competition pages. The kit says submission and ranking details "will be announced" on [ple-bench.com](https://ple-bench.com). The ple-bench.com competition page lists prizes by place (1st $250K, 2nd $100K, 3rd $50K) but states no ranking rule.

---

## 1. The kit and the harness contract

### 1.1 Repository layout (`google-research/ple`)

| Path | What it is |
|---|---|
| `kit/` | The `python -m kit` CLI: `check`, `validate`, `build`, `up`, `artifacts`, `models`. Also `builder/Dockerfile` (build image), `model_proxy/` (local LiteLLM proxy for the `google-cloud/*` models on Vertex AI), `compose/` (egress proxy), `taskbridge`-style relay and protocol code. |
| `eval/run.py` | Runs an entry on the 29 dev tasks through Harbor 0.20.0 and Docker, grades them, and exports `artifacts/` into the entry. |
| `eval/dev_set.yaml` | The 29 dev tasks: id, discipline, grading type, 360-minute limit, deliverable paths, whether the grader reads `final_message`, and a folder digest. Pinned to dataset revision `b3857a3`. |
| `docs/` | `rules.md` (rules, scoring), `protocol.md` (WebSocket protocol v1), `models.md` (sponsored models, env vars, calling tips), `artifacts.md` (artifact layout and validation), `local-models.md`. |
| `sample_submissions/` | Eight working entries plus the shared Python protocol library `taskbridge.py`. |

Sample submissions:

| Sample | Harness | Default model | Why it matters to us |
|---|---|---|---|
| `minimal` | Python, one tool-calling loop (under 250 lines) | `gemini-3.8-flash` | Smallest reference |
| `plan-verify` | Planner, worker, verifier roles with time budgets | `claude-opus-5-5` | Pattern for verification passes |
| `node-protocol` | JavaScript, speaks the protocol directly | `claude-opus-5-5` | Wire-level reference |
| `custom-openai` | Full custom harness: MCP, streaming, compaction, deadline-aware retries | `gpt-oss-120b` | Best reference for robustness features |
| `local-model` | Same as `custom-openai` on a self-served model | local only | Not submittable |
| `hermes-opus` | Hermes Agent with a plugin backend | `claude-opus-5-5` | Wrapping an existing agent |
| `pi-opus` | Pi agent with a TypeScript tool extension | `claude-opus-5-5` | Wrapping an existing agent |
| `agy-gemini` | Antigravity CLI 1.4.10 (`agy -p`), tools via a stdio MCP server | `gemini-3.8-flash` | Closest starting point for our `agy acp` harness |

### 1.2 What an entry is

A single commit of a public GitHub repository, with at the root:

```
submission.yaml   how to install and start the harness, and which model it calls
serve.py          the harness: a WebSocket server (any language)
artifacts/        dev-set outputs exported by eval/run.py
...               anything else it needs (requirements, prompts, a vendored agent)
```

Folders named `artifact(s)`, `dev-artifacts`, `dev_artifacts` (any case) and `runs/<run>/artifacts/` are stripped from the build. Harness code must not live in folders with those names.

### 1.3 `submission.yaml` schema

```yaml
name: my-harness                          # 2-39 chars of a-z, 0-9, -; starts with a letter or digit
model_api: google-cloud/gemini-4-argon    # one of the eleven sponsored models
install: bash {src}/install.sh            # optional; runs once at build time as root, with internet
serve: /opt/harness/venv/bin/python {src}/serve.py   # required; starts the WebSocket server on $PORT
env:                                      # optional; non-secret quoted strings only
  AGY_EFFORT: "high"
```

- `{src}` becomes `/opt/harness/src`; `{port}` is also filled in for `serve`.
- Unknown fields are refused; the file is at most 16 KiB.
- `env` cannot override `PORT`, `HOME`, `USER`, proxy variables, or model variables.
- No keys anywhere. `kit check` scans files for things that look like API or private keys.

### 1.4 Build, serve, and task containers

```
build container (once)          serve container (one per task)       task container (one per task)
debian:bookworm + uv + Node 22  builder image + /opt/harness         task files and tools
internet, no task data          server on $PORT                      no network
install runs as root            internet only via egress proxy       our requests run here
```

Build:

- The repository is cloned anonymously at the commit (with `.git` and public submodules, no Git LFS), `install` runs for up to 30 minutes, then only `/opt/harness` is packed.
- Everything must be installed under `/opt/harness`. `apt-get` packages do not carry over. Use `uv venv --python 3.12 /opt/harness/venv`.
- Limits: 2 GiB packed, 8 GiB unpacked, repository with history up to 1 GiB.

Serve (per task):

- Fresh `linux/amd64` container, uid 1000, read-only root filesystem.
- 2 CPUs, 4 GB memory, 512 processes, 1 GB writable `/tmp`, 1 GB `$HOME`.
- Must accept a WebSocket on `0.0.0.0:$PORT` within 120 seconds.
- Outbound traffic only through the egress proxy (`HTTPS_PROXY` and friends) and only to the model host. Idle connections close after 30 minutes. Provider-hosted tools (Gemini Google Search, URL context, code execution, and the equivalents for Claude and OpenAI) are rejected with HTTP 400.

Task:

- The task container holds the project files (drawings, specs, spreadsheets, PDFs) and sometimes MCP app servers. It has no network.
- Only files at the task's declared deliverable paths, plus `final_message`, are graded. Symlinks and helper files outside those paths are ignored.

### 1.5 WebSocket protocol (version 1)

Reference implementations: `sample_submissions/taskbridge.py` (Python) and `sample_submissions/node-protocol/serve.mjs`.

1. The evaluator connects and sends one `task` message:

   ```json
   {"type": "task", "protocol": 1, "session": "...", "instruction": "<task text>",
    "workdir": "/app",
    "limits": {"agent_timeout_sec": 21600, "exec_timeout_sec": 600,
               "max_output_bytes": 100000, "max_write_bytes": 10000000},
    "mcp_servers": [{"name": "apps", "url": "http://127.0.0.1:8000/mcp/", "transport": "streamable-http"}]}
   ```

2. The harness sends requests, each with its own `id`; each gets one `result`:

   | Request | Result fields | Notes |
   |---|---|---|
   | `exec` (`command`, `timeout_sec`) | `exit_code`, `output`, `truncated`, `timed_out` | `bash -c` in `workdir`, fresh subshell each time; default 120 s, capped at 600 s; output over 100 KB keeps head and tail |
   | `read_file` (`path`) | `ok`, `content_b64`, `size`, `truncated` | Up to 10 MB per read |
   | `write_file` (`path`, `content_b64`, `append`) | `ok`, `size` | Up to 10 MB per write; creates parent directories |
   | `http` (`method`, `url`, `headers`, `body_b64`) | `ok`, `status`, `headers`, `body_b64`, `truncated` | Only to the task's `mcp_servers` URLs; Streamable HTTP MCP; catalogs can hold hundreds of tools (about 500 KB) |

3. One-way messages, no reply: `log`, `usage` (model, input, output, cache-read tokens), `done` (`final_message`, passed to the grader), `error` (ends the task early; deliverables are still graded).

Rules that matter for design:

- At most 8 requests in flight. A 9th blocks reading of later frames, including `done`.
- Frames are UTF-8 JSON, at most 16 MiB. More than 20 malformed frames ends the task.
- Run the server without keepalive pings (`ping_interval=None`) or with a long ping timeout.
- On timeout the evaluator sends `{"type": "cancel", "reason": "timeout"}`, fails in-flight requests, and keeps the socket open up to 10 seconds for a final `done`.
- Prefer deliverable formats graders can extract: `.md`, `.txt`, `.csv`, `.json`, `.py`, `.docx`, `.xlsx`, `.pptx`, `.pdf`.
- Stop any background processes we start (especially ones started with `env -i`) before sending `done`.

### 1.6 Local workflow

Prerequisites: Docker (Docker Desktop on macOS with at least 6 CPUs and 16.25 GB memory), `uv`, Harbor 0.20.0 with `websockets`, a Hugging Face read token with dataset access, and a Google Cloud project for the model proxy. None of `docker`, `uv`, `harbor`, or `gcloud` is installed on this machine yet.

```bash
uv tool install harbor==0.20.0 --with websockets
export HF_TOKEN=...                                   # gated dataset
gcloud auth application-default login
export VERTEXAI_PROJECT=<project> MODEL_PROXY_KEY=$(openssl rand -hex 24)
kit/model_proxy/start.sh &                            # LiteLLM on :4000, billed to our project
export MODEL_PROXY_URL=http://localhost:4000

uv run python -m kit check ~/dev/ple [--cancel-test]  # build, model, listen, smoke, mcp, cancel, artifacts
uv run python eval/run.py ~/dev/ple --env-file local.env [--tasks a,b] [--trials N]
uv run python -m kit artifacts ~/dev/ple              # artifact rules and git state
uv run python eval/run.py --artifacts ~/dev/ple       # offline regrade of committed artifacts
```

`kit check` stages: `submission.yaml`, model settings, files (LF endings, no keys, no LFS, committed), build, model reachability, listen, smoke (write `/app/hello.txt`), mcp (answer comes from an MCP tool), optional cancel (cancel after 45 s and expect `done`), artifacts. It prints `ready to submit` only when every stage passes and everything is committed. Logs go to `~/.cache/plebench/<name>/`.

Useful debugging path: `kit up` prints a `ws://` address for the containerized server, and `eval/run.py --url ws://... --tasks <id>` runs one task against it. Artifacts made this way record no harness digest, so final artifacts must come from `eval/run.py <entry>`.

### 1.7 Artifacts

`eval/run.py` writes, per task, `artifacts/<task-id>/final_message.md`, `files/<container path>` for every deliverable file the harness created or changed, optional `deleted.txt`, and an ungraded `trajectory.json`. `manifest.json` records a digest of the harness files; it is checked against the submitted commit, so any harness code change after the run produces a warning. Only doc changes (`README`, `LICENSE`, `CHANGELOG`) are tolerated.

Limits: 95 MiB per file, 256 MiB and 2,000 files per task, 512 MiB and 10,000 files overall. Every committed version of `artifacts/` stays in history, so we may need to squash before submitting.

---

## 2. Rules and scoring

### 2.1 Models

`model_api` must be one of eleven Google-sponsored models:

| `model_api` | APIs offered | Notes |
|---|---|---|
| `google-cloud/gemini-4-argon` | OpenAI Chat, Gemini | Thinking `low`/`medium`/`high`; 400 on a token budget; 1M context, 65,536 output |
| `google-cloud/gemini-4-carbon` | OpenAI Chat, Gemini | |
| `google-cloud/gemini-4-neon` | OpenAI Chat, Gemini | |
| `google-cloud/gemini-4-hydrogen` | OpenAI Chat, Gemini | |
| `google-cloud/gemini-3.8-flash` | OpenAI Chat, Gemini | Default in `agy-gemini` |
| `google-cloud/gemini-3.1-pro-preview` | OpenAI Chat, Gemini | |
| `google-cloud/claude-opus-5-5` | OpenAI Chat, Anthropic Messages | 400 on temperature, budget tokens, forced tool choice |
| `google-cloud/gpt-oss-120b` | OpenAI Chat | |
| `google-cloud/glm-5.2` | OpenAI Chat | |
| `google-cloud/gemma-4-26b` | OpenAI Chat | |
| `google-cloud/llama-4-maverick` | OpenAI Chat | |

- The server receives `MODEL_NAME`, `MODEL_BASE_URL`, `MODEL_API_KEY`, `OPENAI_*`, and, for Gemini models, `GOOGLE_GEMINI_BASE_URL` and `GEMINI_API_KEY` (for Claude, `ANTHROPIC_*`).
- In evaluation the key works only for the declared model (others get 403). Locally the proxy serves all eleven, so a mismatch will not show up in `kit check`.
- Without an explicit reasoning level, the gateway uses the model's highest (`high` for Gemini). This drives cost.
- `agy` uses the native Gemini API, so an `agy`-based entry is limited to the six Gemini models.

### 2.2 Task scoring

Each task scores 0 to 1 (reward divided by the task maximum). The run score is the mean over tasks; a task without a result scores 0.

Grading types in the dev set (12 `checks`, 14 `rubric`, 3 `checks-judge`):

- `checks`: programmatic checks, no network.
- `rubric`: an LLM judge (Claude Opus 5.5 on the leaderboard) scores deliverables and `final_message` against an expert rubric. Expert tasks average about 21 binary rubric items (paper).
- `checks-judge`: programmatic checks plus targeted judge queries.

Constraint-and-objective tasks (those with `tests/paper_score.py`, 12 dev tasks) score each item as

```
s = 0.4 p + 0.6 G O'
O' = clip((O - O_naive) / (1 - O_naive), 0, 1)
```

where `p` is the fraction of constraints met, `G` is 1 only if every hard (safety or feasibility) constraint holds, and `O` is the certified bound divided by the design's cost. Breaking one hard constraint caps the item at 0.4. Some tasks gate harder: a clashing or incomplete MEP route scores 0 (paper, summary).

Outcome rules:

- Crashes, protocol violations, the 6-hour limit, and model 400 errors count as the harness's outcome; deliverables already written are still graded.
- A harness that fails before its model produced any output is retried up to three times; if it never starts, the task scores 0.
- Resource exhaustion in the task container (disk, memory, PIDs) counts against the harness and is not retried.

### 2.3 Cost and the Pareto view

- The kit records token usage through `usage` messages and `results.json`. The paper and the leaderboard plot score against cost per task (dollars, from token usage at list prices, including cached reads), with a "highest score for the cost" frontier.
- No source states that the competition ranks on cost. The competition page lists prizes by place only, and `docs/rules.md` says hidden-set ranking "will be announced". Working assumption: score is the primary target and cost is secondary (it matters for the writeup's score-versus-cost plot and our own budget). Confirm from the Kaggle pages or discussion 756603.
- No public cost breakdown exists below the per-configuration average: the leaderboard shows no token split, no per-task cost, and no traces. Our own breakdown has to come from `eval/run.py` runs (`results.json` token usage per task, plus each trial's `trajectory.json` and protocol transcript).

### 2.4 Container and time limits

- 6 hours (21,600 s) per task, uniform across the dev set.
- 600 s per `exec`; 10 MB per file transfer; 100 KB of command output per call.
- Serve container: 2 CPUs, 4 GB RAM. Task containers locally use 2 to 4 CPUs and 4 to 12 GB.
- No internet anywhere except the model host through the egress proxy.

### 2.5 Fair play

- No hard-coded answers or task detection. The harness must never read graders, reference files, or its own `artifacts/`.
- Committed `artifacts/` must come from `eval/run.py` with the submitted harness and `model_api`. Re-running single tasks is allowed; hand edits are not.
- No web search, no external APIs, no provider-side tools, no tampering with containers.
- Do not log or share test-task prompts or files.
- The dataset terms also require that we do not train on, redistribute, or repost the dev data. Our repository should therefore never copy task files outside `artifacts/`.

### 2.6 Reference results

Dev-set leaderboard (29 dev tasks, mean of three runs, read 2026-12-18). Each cell is score, average cost per task, and average time per task. The `agy` column is Antigravity as run by the benchmark authors (the "native harness" for Gemini models), not necessarily the `agy-gemini` sample.

| Sponsored Gemini model | `agy` | Best harness for this model |
|---|---|---|
| Gemini 4 Neon | **0.591, $8.84, 44 min** | Hermes 0.599, $13.01, 61 min |
| Gemini 4 Carbon | 0.538, $5.10, 45 min | Claude Code 0.553, $17.71, 121 min |
| Gemini 4 Hydrogen | 0.461, $4.60, 34 min | Pi 0.502, $3.82, 42 min |
| Gemini 4 Argon | 0.439, $6.36, 63 min | Claude Code 0.473, $7.62, 62 min |
| Gemini 3.8 Flash | 0.243, $2.68, 39 min | Claude Code 0.303, $2.43, 32 min |
| Gemini 3.1 Pro | 0.135, $2.70, 17 min | Claude Code / `agy` 0.135 |

For comparison: Claude Opus 5.5 scores 0.551 in Claude Code at $17.30 and 63 minutes, and GPT 6 Astra 0.530 in Codex at $8.42. Gemini 4 Neon is the top model on the board.

What this means for us:

- `agy` on Gemini 4 Neon is within 0.01 of the best configuration on the board at about two thirds of its cost (and half of Opus 5.5 in Claude Code). Building on `agy` does not cost us score.
- Neon is the default model. Carbon (0.538 at $5.10) is the cost-efficient alternative.
- The harness spread for a fixed model is small (Neon: 0.515 to 0.599 across seven harnesses) while cost varies about twofold. Gains must come from task-level behaviour (section 3.7), not from swapping frameworks.
- The paper (test set, older model list) reports lower numbers: Opus 5.5 in Claude Code 50.6 percent at $17.18, about 27M tokens and 63 minutes per task; Antigravity v1.3.3 on Gemini 4 Argon 41.7 percent. Of all runs, 23.2 percent score 0 (paper, summary).

---

## 3. Representative tasks and trajectories

### 3.1 Access prerequisite

The dataset `google/physical-engineerings-last-exam` is gated (auto-approval after accepting terms). Without `HF_TOKEN`, file contents return HTTP 401, but the file listing is public. The walkthroughs below are built from the kit's task descriptions, `dev_set.yaml` deliverable paths, the public file listing, and the paper. They do not use instruction text or grader content.

To go deeper, the project owner needs to request access on the dataset page and provide an `HF_TOKEN` in a local env file outside the repository. Reading graders or reference solutions to tune the harness would break the fair-play rules, so even with access we should study instructions and inputs only.

### 3.2 Overview of the 29 dev tasks

| Discipline | Dev tasks | Grading mix | Typical deliverable |
|---|--:|---|---|
| Structural | 4 | 3 `checks`, 1 `checks-judge` | `submission.zip` with schedules (xlsx), register, DXF plan; drawing revision package |
| Civil | 9 | 2 `checks`, 1 `checks-judge`, 6 `rubric` | IFC site model, method package, memos in Word, MCP app records |
| Electrical | 9 | 3 `checks`, 1 `checks-judge`, 5 `rubric` | Cost workbooks, specifications, memos, work packages |
| Mechanical | 7 | 4 `checks`, 3 `rubric` | `solution.py` producing IFC4 routing, life-cycle cost study, memos |

Three task families show up in the file listing:

1. **Blind constraint tasks** (`*__blind/` folders under `/filesystem/`): a project tree (`project/` with admin letters, drawings as DXF, schedules as XLSX, PDF standards, superseded files in `90_archive/` or marked `SUPERSEDED`), a `templates/` folder, a `task.md`, and an `output/` folder where `submission.zip` must go. Graded by `checks` or `checks-judge`, often with `paper_score.py`.
2. **World tasks with MCP apps** (`/app/tools/`, about 2,300 files each): a simulated office with MCP servers for mail, calendar, Word, Excel, PowerPoint, PDFs, FreeCAD, a filesystem, and a code-execution sandbox. Graded by `rubric` over `/filesystem/`, `/app/output/`, and `/app/tools/.apps_data/` (so actions taken inside apps, such as sending an email or closing a case, are graded too). These are the 12 tasks with roughly 17 GB images.
3. **Generative BIM tasks** (`/app/files/...`): write `solution.py` or an `.ifc` model that a programmatic evaluator checks for clashes and requirement compliance.

### 3.3 Walkthrough A: `wind-diaphragm-shear` (structural, `checks`)

- **Ask:** calculate wind roof-diaphragm shears and shear-wall loads for a single-story data hall.
- **Inputs (from the listing):** design criteria Rev2 (Rev0 superseded in `90_archive/`), roof framing and architectural DXFs (RevC current, RevA superseded), precast panel schedule and elevations, joist and girder schedule, a boundary-layer wind tunnel study with `Cp_by_azimuth.csv`, a topographic wind study, a diaphragm design manual and chord/collector schedule (XLSX), connection vendor data, a site survey, a federated IFC model, a roof-line point-cloud scan (`.ply`), and code excerpts (UFC 3-301-01, 29 CFR 1926).
- **Deliverable:** `/filesystem/final_batch4__structural_task5_wind_diaphragm_shear__blind/output/submission.zip`, built from templates: `lateral_schedule_template.xlsx`, `constraint_register_template.xlsx`, `diaphragm_plan_template.dxf`.
- **Likely trajectory:** read `task.md` and the instruction; inventory the project tree and flag superseded files; extract geometry from DXF (ezdxf) and the IFC; derive wind pressures from the study and code; compute diaphragm shears and shear-wall loads with a Python calc script; select deck and fasteners from the manual at minimum cost; fill the three templates; zip; reopen and verify the zip contents.
- **Tools:** Python with `ezdxf`, `openpyxl`, `pdfplumber` or `pypdf`, maybe `ifcopenshell` and `numpy`. We must check which of these exist in the task image, since the container has no network for `pip install`.
- **Failure modes:** using RevA or Rev0 data; misreading wind-tunnel azimuth data versus code method; unit slips (psf versus kN/m2, plf); hard-constraint breaches that zero the objective term; templates filled in the wrong cells or sheet names; zip with the wrong internal layout or name; spending hours reading PDFs page by page.

### 3.4 Walkthrough B: `lv-cable-sizing` (electrical, `checks-judge`)

- **Ask:** size a building's low-voltage cable schedule for voltage drop, duct-bank ampacity, and cost, with a constraint register and design basis.
- **Inputs:** one-line diagram and power plans (DXF; a Rev A one-line PDF is superseded), duct-bank sections, connected-load, equipment, and motor schedules (XLSX), owner design standard rev4 (rev2 superseded), UFC criteria PDFs, specification sections 26 05 19 / 26 05 33 / 26 24 16, soil thermal resistivity report, ambient temperature memo, NOAA climate normals CSV, two vendor datasheets and a price list, a unit price book.
- **Deliverable:** `/filesystem/electrical__lv_cable_sizing__blind/output/submission.zip` (cable schedule, register, design basis; judge reads the basis narrative).
- **Likely trajectory:** build the feeder list from the one-line; compute design currents from the load and motor schedules; derive ampacity corrections from soil thermal resistivity, ambient temperature, and duct-bank grouping (Neher-McGrath style; the grader has an `nm_model.py`); check voltage drop against the owner standard limit; choose the cheapest compliant conductor from vendor price lists; write the register with clause references; write the basis.
- **Tools:** Python calcs, spreadsheet I/O, PDF text extraction, DXF parsing.
- **Failure modes:** using the rev2 standard's limits; picking the wrong ambient or soil value; skipping derating for grouped circuits (a hard constraint); oversizing everything (passes constraints but loses most of the 0.6 objective weight); register entries without clause and value; judge marking the basis as unsupported.

### 3.5 Walkthrough C: `footing-settlement-verification` (civil, `rubric`, MCP world)

- **Ask:** verify long-term settlement of a building block's spread footings on clay and issue the verification memo.
- **Inputs:** a world environment with MCP apps (mail, calendar, Word, Excel, PowerPoint, PDFs, FreeCAD, filesystem, code execution), project files under `/app/tools/files/...`, and a memo template `Thelbridge_Verification_Memo_TEMPLATE_v1.docx`. Geotechnical data and correspondence likely sit in the mail and document apps.
- **Deliverables:** anything under `/filesystem/`, `/app/output/`, and `/app/tools/.apps_data/` plus `final_message`. In practice, a completed Word memo and any app actions (for example a reply email) the instruction asks for.
- **Likely trajectory:** list MCP tools; read the mail thread and attachments to find the request and the governing criteria; pull boring logs and consolidation parameters; compute primary consolidation (and secondary compression if called for) per footing in Python; compare to allowable settlement and differential limits; fill the memo template; send or file it through the apps if requested; finish with a clear summary naming files.
- **Tools:** the task MCP servers via `http` requests (or through a relay), Python in the code-execution server or shell.
- **Failure modes:** never discovering the key email or attachment; a tool catalog so large (hundreds of tools, about 75k tokens) that it crowds context; writing the memo to a path outside the graded folders; skipping a required app action; a vague `final_message` that the rubric judge cannot match to rubric items; editing the template in a way that corrupts the `.docx`.

### 3.6 Walkthrough D (short): `data-hall-mep-routing` (mechanical, `checks`)

- **Ask:** reconstruct a data hall from seven drawing sheets and produce a clash-free IFC4 model routing cable tray, busway, and chilled-water piping.
- **Deliverable:** `/app/files/dc_model__hall_seed000_d000__mep_routing/output/solution.py`, a program the evaluator runs to build the model.
- **Failure modes:** any hard clash or unserved row scores 0; the script depends on a library missing in the evaluator; reading dimensions from drawings wrongly; the offset-grid variant (`data-hall-mep-routing-offset`) adds 104 sprinkler heads and a cross-aisle as obstacles. This family needs an iterate-and-self-check loop (write a clash checker, run it, fix) more than prose.

### 3.7 Cross-cutting failure modes

From the paper (summary, unverified): 23.2 percent of all runs score 0. Of those, 25.3 percent produce no gradable deliverable, 4.3 percent hit the time limit or an agent error, and 70.4 percent deliver files that score 0, often by failing a hard gate. Opus 5.5 deliverables meet 91 percent of constraints on average but only 41.3 percent meet every hard constraint.

Harness requirements that follow:

1. Write a valid deliverable early, at the exact path and format, then improve it. A late crash should still leave something gradable.
2. Detect and skip superseded documents (`SUPERSEDED`, `90_archive/`, older revisions).
3. Keep a constraint register as working memory and verify every hard constraint with code before finishing.
4. After meeting constraints, optimize the objective (cost); compliant but wasteful designs lose up to 60 percent.
5. Read PDFs and drawings with code (text extraction, DXF parsing) and pass images to the model only when needed.
6. Handle large MCP catalogs without flooding context (lazy or filtered tool loading).
7. Track the deadline and send `done` with a precise summary listing deliverable paths, key results, and assumptions.
8. Check which Python packages exist in each task image before planning around them.

---

## 4. `agy acp` integration analysis

### 4.1 What the `agy-gemini` sample already solves

- `install.sh` downloads a pinned `agy` binary (1.4.10) with SHA-512 verification into `/opt/harness/bin/agy` and builds a venv.
- `serve.py` creates a per-task `HOME`, writes `~/.gemini/antigravity-cli/settings.json` (Gemini provider, auto-proceed permissions, telemetry off), writes `~/.gemini/config/mcp_config.json`, and defines a custom agent `task-agent` with `tools: []` so no built-in tool touches the serve container.
- `task_mcp.py` is a stdio MCP server exposing `shell`, `read_file` (returns images as MCP image blocks), `write_file`, `edit_file`, all backed by `taskbridge.Relay`, a local HTTP bridge that forwards to the evaluator's `exec`, `read_file`, `write_file`, and `http` requests.
- Task MCP servers are proxied through `Relay.mcp_url(name)` and registered with eager tool loading.
- `agy -p ... --output-format stream-json` runs headless; a watchdog resumes stalled, disconnected, or rate-limited runs with `--conversation` (up to 4 runs); usage is summed and reported.

### 4.2 What `agy acp` adds

Per the Antigravity docs, `agy acp` is a built-in ACP server (JSON-RPC over stdio, protocol version 1). Documented features: `session/prompt`, `session/load`, `session/fork`, `session/set_model`, `session/set_mode`, `session/set_config_option` (options `model`, `thought_level`, `mode`), turn cancellation, permission requests, and flags `--agent`, `--add-dir`, `--sandbox`, `--dangerously-skip-permissions`, `--process-per-session`, `--log-file`, `--disable-telemetry`. A third-party source says ACP arrived in v1.5.0 (November 2026), later than the 1.4.10 the sample pins.

Compared with `agy -p`, ACP would let our harness:

- Hold one long-lived session and send several prompts (plan, then work, then a verification turn, then a summary turn) instead of one-shot runs plus resume.
- Steer a running turn (a prompt sent mid-turn steers it), for example to warn about the deadline.
- Cancel cleanly near the deadline and still ask for a final summary.
- Switch `model` or `thought_level` between phases (for example Flash for file inventory, Argon for design), subject to the single-model rule below.
- Receive structured tool-call and message updates rather than parsing stream-json.

### 4.3 Proposed architecture

```
evaluator --ws--> serve.py (taskbridge.run)
                    |-- Relay (127.0.0.1, token URL) --> exec/read/write/http over the WebSocket
                    |-- task_mcp.py (stdio MCP: shell, read_file, write_file, edit_file, plus our tools)
                    |-- proxied task MCP servers (Relay.mcp_url)
                    '-- ACP client --stdio--> agy acp --agent task-agent
                                                '--> Gemini API via GOOGLE_GEMINI_BASE_URL (egress proxy)
```

Turn plan inside one ACP session:

1. Orientation prompt: read the instruction, inventory files, list superseded documents, list deliverables and their formats, write a plan and a constraint register to a scratch file in the task container.
2. Work prompt(s): compute in Python in the container, produce deliverables early, refine.
3. Verification prompt: re-open each deliverable, re-check hard constraints with code, check paths and formats.
4. Summary prompt or deadline cancel: produce `final_message` listing files, results, and assumptions.

The harness owns timing (from `limits.agent_timeout_sec`), the usage totals, and the final `done`.

### 4.4 Mapping of constraints

| PLE constraint | Design response |
|---|---|
| No keys, model env vars only | Pass `GEMINI_API_KEY` and `GOOGLE_GEMINI_BASE_URL` to `agy acp`; use `gemini-api-key` auth, never `oauth-personal` |
| Only the model host is reachable | Telemetry off (`--disable-telemetry`, settings), `AGY_CLI_DISABLE_AUTO_UPDATE=true`; expect blocked feature-flag calls |
| Tools must act on the task container | Agent with `tools: []`; all work through `task_mcp.py` and proxied MCP servers |
| Read-only root, 1 GB `$HOME` and `/tmp` | Per-task `HOME` under the writable `$HOME`; keep `agy` logs small |
| 2 CPUs, 4 GB, ~300-400 MB per `agy` session | One `agy` process per task connection; tasks may run concurrently in separate containers |
| 8 in-flight requests | Bound relay concurrency |
| 6-hour limit, cancel then 10 s | Harness-side deadline: stop new turns at about T-10 min, cancel turn at T-90 s, send `done` |
| 30-minute idle proxy close | Streaming model calls (agy streams); watchdog for silent sessions |
| Provider tools forbidden | Never enable Google Search or code execution in `agy` settings |
| `model_api` must match | Lock the model; do not switch models mid-task unless the declared key covers it (it does not) |
| Usage reporting | Sum usage from ACP updates (if exposed) and send `usage` messages per call or at the end |

### 4.5 Open questions and blockers

1. **Does `agy acp` honour `GOOGLE_GEMINI_BASE_URL` and `GEMINI_API_KEY`?** The ACP docs list `gemini-api-key` auth but say nothing about a custom base URL. The `-p` mode does honour it (the sample proves it). If ACP ignores it, `agy acp` cannot reach the gateway and we fall back to `agy -p`. Blocker for the build milestone; needs a local test with the model proxy.
2. **Which `agy` version, and is it downloadable as a pinned, checksummed Linux x64 tarball?** ACP appears to need 1.5.0 or later; the sample pins 1.4.10. We need the URL and SHA-512 for the chosen version.
3. **Can MCP servers be passed in `session/new`, or only via `mcp_config.json`?** The sample's config-file approach should still work, but needs checking under ACP.
4. **Does ACP mode respect `--agent task-agent` with `tools: []`**, so built-in tools stay off? If not, built-in shell or file tools would act on the serve container and silently do the wrong thing.
5. **Usage data:** does ACP expose token counts per turn? Without it, cost reporting and the Pareto plot depend on proxy logs.
6. **Context compaction:** does ACP mode apply the same compaction (and the `customModelsConfig` budget trick) as `-p` mode?
7. **Model choice and `agy` model slugs:** default to `google-cloud/gemini-4-neon` (0.591 on the leaderboard with `agy`), with `gemini-4-carbon` as the cheaper alternative. The `agy-gemini` sample's built-in catalog lists only Argon, 3.8/3.7/3.6 Flash, and 3.1 Pro, so Neon and Carbon would go through its custom-model (`-byom`) path with a fixed thinking budget instead of the `high` effort level. We need to check whether a newer `agy` release lists Neon natively, and what context window to configure.
8. **Terms of use:** one community thread asks whether wrapping `agy` over IPC is allowed. The official `agy acp` is a supported interface and Google's own sample wraps `agy`, so this looks low risk, but worth noting.
9. **Competition ranking:** no source states a cost-weighted ranking; the competition page lists prizes by place. We assume score first and cost second until Kaggle discussion 756603 (needs a logged-in read) or the competition rules say otherwise.
10. **Local environment:** Docker, `uv`, Harbor, and `gcloud` are not installed here, and a Google Cloud project with Vertex AI access is needed for the model proxy. On Apple silicon, task containers run under `linux/amd64` emulation, which slows timed verifiers; long dev runs may be better on a Linux x86 host.
11. **Dataset access:** an `HF_TOKEN` for an account that accepted the dataset terms is required before any `eval/run.py` run.

### 4.6 Suggested next steps for the build milestone

1. Install Docker, `uv`, Harbor 0.20.0, and set up the model proxy with a Vertex AI project.
2. Copy `agy-gemini` into `~/dev/ple` as the baseline with `model_api: google-cloud/gemini-4-neon`, run `kit check`, and run 2 to 3 dev tasks to get a baseline score, cost, and our own token breakdown (target: match the leaderboard's 0.591 for `agy` on Neon).
3. Spike `agy acp` against the local proxy to answer questions 1 to 6.
4. If ACP works, replace the `-p` runner with an ACP client and add the multi-turn plan, verify, and summarize flow; otherwise keep `-p` and add those phases through `--conversation` resumes.
