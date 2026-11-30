# Interhuman Agent Skills

Agent Skills for the [Interhuman API](https://docs.interhuman.ai): upload and real-time stream analysis with the Inter-2 models (Inter-2, Inter-2 Audio, and Inter-2 Deep), using the official TypeScript and Python SDKs.

Compatible with **Cursor**, **Claude Code**, **Codex**, **OpenCode**, and other agents.

## Install a Skill

```bash
npx skills add InterhumanAI/skills
```

Install directly using the InterhumanAI organization name.

### Source formats

```bash
# GitHub shorthand (owner/repo)
npx skills add InterhumanAI/skills

# Full GitHub URL
npx skills add https://github.com/InterhumanAI/skills

# Direct path to a skill
npx skills add https://github.com/InterhumanAI/skills/tree/main/skills/interhuman-post-processing
```

### Options

| Option | Description |
|--------|-------------|
| `-g, --global` | Install to user directory instead of project |
| `-s, --skill <names>` | Install specific skills (use `'*'` for all) |
| `-l, --list` | List available skills without installing |
| `-y, --yes` | Skip confirmation prompts |
| `--all` | Install all skills to all detected agents |

### Examples

```bash
# List skills in this repository
npx skills add InterhumanAI/skills --list

# Install specific skills
npx skills add InterhumanAI/skills --skill interhuman-post-processing
npx skills add InterhumanAI/skills --skill interhuman-stream-analyze

# Install all skills
npx skills add InterhumanAI/skills --skill '*'

# Install to Cursor only (global)
npx skills add InterhumanAI/skills -g -a cursor -y
```

## Skills in this repo

| Skill | Description |
|-------|-------------|
| **interhuman-post-processing** | Analyze a recorded video or audio file as an upload job with Inter-2, Inter-2 Audio, or Inter-2 Deep: `POST /v2/upload/analyze`, then `GET /v2/upload/jobs/{job_id}` until `completed` or `failed`. Returns the job envelope JSON unmodified. |
| **interhuman-stream-analyze** | Analyze live video or audio with Inter-2 or Inter-2 Audio over the WebSocket `wss://api.interhuman.ai/v2/stream/analyze`. Returns each event envelope (`session.ready`, `signal.detected`, `engagement.updated`, `session.ended`, ...) unmodified. |

### Models

| Model | Reads | Upload | Stream | Scope |
|-------|-------|--------|--------|-------|
| `inter-2` | Video: picture and sound together | yes | yes (default) | `interhumanai.upload` / `interhumanai.stream` |
| `inter-2-audio` | Audio alone | yes | yes, including raw PCM | `interhumanai.upload` / `interhumanai.stream` |
| `inter-2-deep` | Video, with written reasoning for every window, plus an optional transcript and visual, lexical, and speech cues | yes (files up to 2 min) | no | `interhumanai.upload.inter-2-deep`, enabled per account |

### SDK first

The skills use the official SDKs, version **4.0.0 or later**, and fall back to raw HTTP or WebSocket only when neither SDK fits:

| Language | Package | Upload | Stream |
|----------|---------|--------|--------|
| TypeScript / JavaScript | [`@interhumanai/sdk`](https://docs.interhuman.ai/sdk-reference/typescript-sdk) | `client.upload.submit()`, then `waitForJob()` / `getJob()` | `client.stream({ apiVersion: "v2" })` |
| Python 3.10+ | [`interhumanai`](https://docs.interhuman.ai/sdk-reference/python-sdk) | `client.upload.submit()`, then `wait_for_job()` / `get_job()` | `client.stream(api_version="v2")` |

Always pass the stream's API version, `"v2"`, explicitly. For uploads, use `upload.submit()`, not `upload.analyze()`.

### Credentials

- Server-side: pass your API key to the SDK (`accessToken` / `access_token`), or send `Authorization: Bearer <api_key>` over raw HTTP.
- Scopes: `interhumanai.upload` for Inter-2 and Inter-2 Audio uploads and for job reads, `interhumanai.upload.inter-2-deep` for Inter-2 Deep uploads, and `interhumanai.stream` for the stream.
- Browsers: never ship the API key. Mint a short-lived client token server-side with [`POST /v1/client_tokens`](https://docs.interhuman.ai/api-reference/client-tokens), and use the token instead. Browser WebSockets send it as the subprotocol pair `access_token, <client_token>`.

See [Authentication](https://docs.interhuman.ai/api-reference/authentication).

### Upload jobs

- `multipart/form-data` with `file` and `model` (required), plus optional `wait_seconds` (0–120) and `include[]`. Every model takes `signals`, `conversation_quality_overall`, and `conversation_quality_timeline`. Inter-2 Deep also takes `transcript`, `visual_cues`, `lexical_cues`, `speech_cues`, and a `language` field.
- Send an `Idempotency-Key` with every submit. Retry a lost answer, `500` `ih1001`, `503`, `409` `ih4024`, and `429` `ih3001`/`ih3002` after `Retry-After`, with the same key.
- Files run from 3 s to 30 min (2 min for Inter-2 Deep), and are at most 100 MB.
- The submit answers `202` with a pending job, or `200` with a terminal one when `wait_seconds` sufficed. A terminal job is either `completed` (with `result`) or `failed` (with `error`).
- `result` has `duration_seconds`, `window_seconds`, and per-window `windows[]` (`engagement_status`, `signals[]`, and `reasoning` on Inter-2 Deep when the model wrote one), plus each section the submit asked for. Signals carry no `modality`.
- Jobs are readable for 24 hours (72 hours for Inter-2 Deep), until `expires_at`. After that, reads answer `404` with `ih4021`.

### Stream

- Wait for `session.ready`. Optionally send a JSON config (`include`, `model`, and `audio_format` for raw PCM on Inter-2 Audio), and get back `session.updated`.
- Send binary WebM or fragmented-MP4 chunks in recorder order: with video and audio for Inter-2, and with audio for Inter-2 Audio. Or send raw 16-bit PCM on Inter-2 Audio once `audio_format` is declared.
- End with `{"type": "session.close"}`. The server answers `session.closing`, finishes the analysis, sends `session.ended`, and closes with code 1000.
- Events: `signal.detected` / `signal.updated` / `signal.ended`, `engagement.updated`, `conversation_quality.updated`, `coverage.degraded` / `coverage.dropped`, and `error`. Times are session-cumulative seconds, and signal payloads carry no `modality`.

All skills are strict API wrappers: they return the API's JSON without modification. Each skill documents how to serialize SDK objects faithfully.

## Related

- [Interhuman API docs](https://docs.interhuman.ai)
- [Analyze an upload](https://docs.interhuman.ai/api-reference/upload-analyze), [Upload jobs](https://docs.interhuman.ai/api-reference/upload-jobs), and [Stream analysis](https://docs.interhuman.ai/api-reference/stream-analyze)
- [Error handling](https://docs.interhuman.ai/api-reference/error-handling)
- [TypeScript SDK](https://docs.interhuman.ai/sdk-reference/typescript-sdk) and [Python SDK](https://docs.interhuman.ai/sdk-reference/python-sdk)
- [Agent Skills specification](https://agentskills.io)
- [Skills directory](https://skills.sh)
