# pi-qwen4

Autonomous engineering agent harness for [Physical-Engineering’s Last Exam (PLE)](https://www.kaggle.com/competitions/physical-engineerings-last-exam), wrapping the open-source [Pi](https://github.com/badlogic/pi-mono) coding agent (`@earendil-works/pi-coding-agent`, pinned to `1.1.0`) configured for **Qwen4-35B-A3B** over an OpenAI-compatible endpoint.

Based on `sample_submissions/pi-opus` and `sample_submissions/local-model` from [`google-research/ple`](https://github.com/google-research/ple).

> **Note:** `openai-compatible/Qwen/Qwen4-35B-A3B` is for **local/dev evaluation only**. Kaggle submissions to PLE require one of the Google-sponsored `google-cloud/<id>` models (see [Switching to a submittable model](#switching-to-a-submittable-model)).

## How it works

`serve.py` starts the WebSocket server (`taskbridge.run(harness.solve)`) expected by the PLE evaluator. For each task connection, `harness.py`:

1. Starts a local `taskbridge.Relay` so Pi can reach the isolated task container and its local MCP servers over HTTP.
2. Writes per-task Pi config files (`models.json`, `settings.json`, and `mcp.json`) into a temporary scratch directory.
3. Launches `pi --print --mode json` with the task prompt on stdin, enabling Pi's loop, retries, and context compaction.
4. Streams JSON events into `log` and `usage` protocol messages and returns Pi's latest assistant message as `final_message`.

Because Pi runs inside the serve container while project files live in the task container, `task-tools.ts` overrides Pi's `read`, `write`, `edit`, and `bash` tools to execute inside the task container through the relay (relative paths and commands run in the task's `workdir`).

```text
serve.py / harness.py        evaluator              task container
  └─ pi (task-tools.ts) ──► WebSocket ──────────► exec / read / write / MCP
     └─ egress proxy ──► OpenAI-compatible endpoint (Qwen4-35B-A3B)
```

## Repository structure

| Path | Purpose |
|---|---|
| `submission.yaml` | Build/serve spec, `model_api`, placeholder `model_base_url`, and env config |
| `serve.py` | WebSocket entrypoint (`taskbridge.run(harness.solve)`) |
| `harness.py` | Per-task Pi configuration, subprocess management, and event streaming |
| `task-tools.ts` | Pi extension redirecting `read`, `write`, `edit`, and `bash` to the task container |
| `taskbridge.py` | PLE serve protocol client and local HTTP relay |
| `package.json`, `package-lock.json` | Pinned `@earendil-works/pi-coding-agent` (`1.1.0`) dependency |
| `requirements.txt` | Python runtime dependency (`websockets==15.0.1`) |
| `host/Caddyfile` | Optional Bearer-auth reverse proxy gate in front of a local model server |
| `host/cloudflared.yml` | Optional Cloudflare Tunnel config for reaching a remote GPU machine |
| `local.env.example` | Template for `MODEL_API_KEY` (keep actual `.env` files outside this repo) |

## Configuration

`submission.yaml` exposes three environment variables consumed by `harness.py`:

| Variable | Default | Description |
|---|---|---|
| `PI_CONTEXT_WINDOW` | `131072` | Context window registered in Pi's `models.json` (Qwen4-35B-A3B supports up to `1048576` natively) |
| `PI_MAX_TOKENS` | `32768` | Maximum output tokens per generation |
| `PI_THINKING` | `high` | Pi `--thinking` level (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`) |

Match `model_api` (everything after `openai-compatible/`) to the exact model ID served by your endpoint's `/v1/models` route, e.g.:

- vLLM: `openai-compatible/Qwen/Qwen4-35B-A3B`
- Ollama: `openai-compatible/qwen4:35b-a3b`
- OpenRouter / hosted API: `openai-compatible/qwen/qwen4-35b-a3b`

## Local quick start

Prerequisites: Docker, [uv](https://docs.astral.sh/uv/), [Harbor `0.20.0`](https://github.com/google-research/ple#quick-start) (`uv tool install harbor==0.20.0 --with websockets`), a clone of [`google-research/ple`](https://github.com/google-research/ple), and access to the gated Hugging Face dataset [`google/physical-engineerings-last-exam`](https://huggingface.co/datasets/google/physical-engineerings-last-exam).

### 1. Serve Qwen4-35B-A3B

Example with **vLLM** (enable the native `qwen4` parsers so tool calls and reasoning are separated cleanly from prose):

```bash
vllm serve Qwen/Qwen4-35B-A3B \
  --served-model-name Qwen/Qwen4-35B-A3B \
  --host 127.0.0.1 --port 8000 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4
```

Optional Caddy Bearer-auth gate (recommended in front of vLLM/Ollama; see `google-research/ple/docs/local-models.md`):

```bash
export MODEL_API_KEY=$(openssl rand -hex 24)
MODEL_SERVER=127.0.0.1:8000 caddy run --config host/Caddyfile
```

### 2. Configure `local.env` (outside this repository)

In your `google-research/ple` checkout, create `local.env` (gitignored by `*.env`):

```bash
MODEL_API_KEY=<your-key>
# Optional separate judge for rubric / checks-judge tasks:
# JUDGE_BASE_URL=https://<openai-compatible-endpoint>/v1
# JUDGE_API_KEY=<judge-key>
```

### 3. Validate and run

From your `google-research/ple` checkout (assuming this repo is cloned beside it at `../pi-qwen4`):

```bash
# Schema validation (no Docker required)
uv run python -m kit validate ../pi-qwen4

# Build container, verify model connectivity, and run smoke + MCP checks
uv run python -m kit check ../pi-qwen4 --env-file local.env --model-base-url http://localhost:8090/v1

# Run a single dev task
uv run python eval/run.py ../pi-qwen4 --env-file local.env --model-base-url http://localhost:8090/v1 --tasks data-center-site-model

# Run the full 29-task public dev set
uv run python eval/run.py ../pi-qwen4 --env-file local.env --model-base-url http://localhost:8090/v1
```

If using a public HTTPS endpoint directly, put its `/v1` URL in `submission.yaml` under `model_base_url` and omit `--model-base-url`.

## Switching to a submittable model

Before submitting to Kaggle:

1. Change `model_api` in `submission.yaml` to one of the twelve `google-cloud/<id>` models listed by `uv run python -m kit models` (and remove `model_base_url`).
2. Note Pi's native provider routing in `harness.py`: Claude models use `anthropic-messages`, Gemini models use `google-generative-ai`, and other models use `openai-completions`. For Gemini 4 / Gemini Helium models, update `UNKNOWN_MODEL` limits to `1048576` context / `65536` max tokens and leave `reasoning` unset.
3. Run `eval/run.py` to generate `artifacts/`, commit the harness and `artifacts/` together, and confirm `uv run python -m kit check ../pi-qwen4` ends with `ready to submit`.

## Notes

- Only `read`, `bash`, `edit`, and `write` are enabled; Pi's built-in `grep`, `find`, and `ls` tools are disabled because they would inspect the serve container instead of the task container.
- Individual `bash` commands support up to 600 seconds (the protocol maximum).
- `harness.py` injects the task's remaining minutes into Pi's system prompt and stops Pi 90 seconds before the task deadline so `final_message` is flushed cleanly.
- `SETTINGS` in `harness.py` configures up to 8 request retries (~4 min total backoff), a 1-hour HTTP idle timeout for long reasoning streams, and streaming cache warming.
- `npm ci` installs pinned versions from `package-lock.json` for reproducible builds.

## License

Derived from Google's [`ple`](https://github.com/google-research/ple) sample submissions (Apache 2.0).
