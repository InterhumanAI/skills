---
name: interhuman-post-processing
description: Analyze a recorded video or audio file with the Interhuman API as an upload job (POST /v2/upload/analyze, then GET /v2/upload/jobs/{job_id}) through the official TypeScript (@interhumanai/sdk) or Python (interhumanai) SDK. Covers the Inter-2 (video), Inter-2 Audio (audio) and Inter-2 Deep (video with per-window reasoning, transcript and cues) models. Use when the user wants social signals, engagement, conversation quality, reasoning, a transcript or cues for a complete recording. Returns the API's job envelope JSON without modification.
---

# Interhuman Post-Processing Analysis (upload jobs)

Analyze a complete recording with an Inter-2 model. Uploading a file creates an asynchronous **job**. The submit returns a job envelope, and you read the result from the job once it reaches `completed` or `failed`.

- **Endpoints**: `POST /v2/upload/analyze` (submit) and `GET /v2/upload/jobs/{job_id}` (read the job)
- **Client**: the official SDK for the user's environment. Use raw HTTP only as a fallback (see [Raw HTTP fallback](#raw-http-fallback)).

## When to Use

Use this skill when:
- The media is already recorded and complete: a file on disk, a user upload, or a `Blob`
- You need signals, per-window engagement, or the Conversation Quality Index for the whole file
- You need Inter-2 Deep's per-window reasoning, a transcript, or visual, lexical or speech cues

Do NOT use this skill for:
- Live or ongoing media. Use **interhuman-stream-analyze** (`WS /v2/stream/analyze`) instead.

## Choose the Model

One endpoint serves three models. Name one in the `model` field. The field is optional and defaults to `inter-2`, but name the model you mean so the request says what it expects:

| Model | Reads | Accepts | Max length | Scope |
|-------|-------|---------|------------|-------|
| `inter-2` | Video: picture and sound together | mp4, mov, avi, mkv, webm, or mpeg-ts with **both** a video and an audio track | 30 min | `interhumanai.upload` |
| `inter-2-audio` (Inter-2 Audio) | Audio alone | wav, flac, mp3, m4a, or ogg, or a webm or mp4 with an audio track (any video track is ignored) | 30 min | `interhumanai.upload` |
| `inter-2-deep` (Inter-2 Deep) | Video like `inter-2`, plus written reasoning for every window | Same files as `inter-2` | **2 min** | `interhumanai.upload` |

- `inter-2` and `inter-2-deep` report the ten published signal types. `inter-2-audio` reports the six it can hear: `agreement`, `confidence`, `frustration`, `hesitation`, `interest`, and `uncertainty`.
- `interhumanai.upload` covers all three models. Without it, the submit is refused with `403` `ih2003`.
- **Inter-2 Deep**: a window can take a minute or more to analyze, so submit without `wait_seconds` and poll the job.
- Only Inter-2 Deep accepts the `transcript`, `visual_cues`, `lexical_cues`, and `speech_cues` include flags and the `language` field.

## Choose the Client

| Environment | Use | Install |
|-------------|-----|---------|
| TypeScript / JavaScript (Node 18+, or a browser with a client token) | [`@interhumanai/sdk`](https://docs.interhuman.ai/sdk-reference/typescript-sdk) | `npm install @interhumanai/sdk` |
| Python 3.10+ | [`interhumanai`](https://docs.interhuman.ai/sdk-reference/python-sdk) | `pip install interhumanai` |
| Any other language, a shell script, or an environment where neither SDK can be installed | [Raw HTTP fallback](#raw-http-fallback) | none |

Use **SDK 5.1.0 or later**. Both SDKs are versioned together, and 5.1.0 is the first to mint client tokens on `/v2/client_tokens`. Older SDKs mint on deprecated routes that stop working after 2027-03-31 (UTC). Reading an `inter-2-deep` transcript or its cues needs **SDK 6.0.0 or later**: earlier versions expect the old speaker field names, and the Python SDK before 6.0.0 cannot parse such a result.

Submit with `upload.submit()`, then read the job with `waitForJob()` / `getJob()` in TypeScript, or `wait_for_job()` / `get_job()` in Python. Do not use `upload.analyze()`.

## Credentials

- Keep the API key server-side, for example in `INTERHUMAN_API_KEY`. Pass it to the SDK as `accessToken` (TypeScript) or `access_token` (Python). Over raw HTTP, send `Authorization: Bearer <api_key>`.
- The credential needs the **`interhumanai.upload`** scope. It covers submitting with any of the three models and reading jobs back.
- **Never put the API key in browser code.** For a browser upload, your server mints a short-lived client token with [`POST /v2/client_tokens`](https://docs.interhuman.ai/api-reference/client-tokens) (SDK: `client.auth.createClientToken({ apiKey, scopes })` / `await client.auth.create_client_token(api_key=..., scopes=...)`, which sends the API key in the request body) with only the scopes it needs. Pass `scopes: ["interhumanai.upload"]` explicitly, because the default scope is stream only. It hands just the token to the browser, which passes it as `accessToken`. The key that mints the token must hold every scope the token asks for. The token's `max_video_seconds` budget covers both upload and stream. Revoke a token early with `POST /v2/client_tokens/revoke` (SDK: `client.auth.revokeClientToken({ apiKey, token })` / `await client.auth.revoke_client_token(api_key=..., token=...)`).

See [Authentication](https://docs.interhuman.ai/api-reference/authentication).

## Input Requirements

For every model:
- **Length**: at least 3 seconds of media (`ih4007`), and at most 30 minutes, or 2 minutes for `inter-2-deep` (`ih4004`). A deployment can set lower limits.
- **Size**: at most 100 MB (`413` `ih4003`). A deployment can set a lower limit.
- **Tracks**: the track the model reads must be there. A file without audio is refused with `ih5008`. A video model's file without video is refused with `ih5001`, and an empty file with `ih4001`. A container the model does not read is refused with `ih4002`.
- **Content**: real picture and real sound. A black screen or a silent track passes validation but gives meaningless results.

Validation runs at submit, so these problems fail the submit request itself with an HTTP error, not the job. One exception: an `inter-2-deep` job can also end `failed` with `ih5008` (no audio).

## Request Fields

`POST /v2/upload/analyze` takes `multipart/form-data`:

| Field | Required | Values |
|-------|----------|--------|
| `file` | yes | The media file |
| `model` | no | `inter-2` (the default), `inter-2-audio`, or `inter-2-deep`. An unknown value is rejected with `ih4005`. |
| `wait_seconds` | no | `0`–`120`, default `0`. Holds the request open up to this long, waiting for the job to finish. A value above the bound is rejected with `ih4005`. Leave it at `0` for `inter-2-deep`. |
| `include[]` | no, repeatable | `signals`, `conversation_quality_overall`, `conversation_quality_timeline` on any model. `transcript`, `visual_cues`, `lexical_cues`, and `speech_cues` on `inter-2-deep` only. |
| `language` | no | `inter-2-deep` only: the spoken language as a two- or three-letter ISO 639 code, such as `en`. Send it whenever you know the language; without it, the language is detected, which is best-effort. |

And these headers:

| Header | Purpose |
|--------|---------|
| `Idempotency-Key` | **Send one with every submit.** Use a unique value, such as a UUID, made once per submit and sent again with every retry of that submit. A retry then answers with the job the first attempt created, not a second job. SDK: `idempotencyKey` / `idempotency_key`, made with `newIdempotencyKey()` / `new_idempotency_key()`. |
| `X-Client-Request-Id` | Optional. An ID of your own that the API records beside its `correlation_id`. The SDKs send a random one on every request unless you pass `clientRequestId` / `client_request_id`. |

Here is what each `include[]` flag adds to `job.result`. Each section is absent unless its flag was sent:
- `signals` adds `result.signals`: every window's signals in one chronological list, with same-type signals in adjacent windows merged into one span. It is an empty list when nothing was detected.
- `conversation_quality_overall` and `conversation_quality_timeline` add `result.conversation_quality.overall` and `.timeline`.
- `transcript` adds `result.transcript`: every spoken word with its times and speaker, who spoke when (`segments`), and the roster of voices in the file (`speakers`).
- `visual_cues`, `lexical_cues`, and `speech_cues` add timestamped cue lists under the same names: behaviors seen on camera, features of how the words were chosen, and changes in how a speaker sounds.

A deployment that does not serve a requested Deep section refuses the submit with `503` `ih1003`. Retrying will not help, so drop that flag.

## Job Lifecycle

1. **Submit** with an `Idempotency-Key`. The response is a job envelope:
   - `202 Accepted`: the job is pending (`queued` or `running`). Poll it.
   - `200 OK`: only when `wait_seconds > 0` and the job reached a terminal state in time. **Terminal does not mean success**: the job can be `completed` (with `result`) or `failed` (with `error`).
2. **Retry a submit only on transient errors**, with the **same** key:
   - No answer (a timeout or a dropped connection; SDK `status` `0`): send it again. The key makes this safe.
   - `503` `ih1002` or `ih1003`: wait the `Retry-After` seconds plus a few seconds of random jitter, or a couple of seconds when there is no header. `ih1002` sends `Retry-After: 10` (`60` for `inter-2-deep`) when the server is full, and `60` while the model restarts. An `ih1003` that persists on a submit naming an `inter-2-deep` section means the deployment does not serve it: drop the flag rather than retrying.
   - `409` `ih4024`: the first attempt with this key is still being accepted. Wait `Retry-After` and send it again unchanged.
   - `429` `ih3001` or `ih3002`: too many requests or too many in flight. Wait `Retry-After` (or a couple of seconds) and retry. `ih3003` (quota) and `ih3006` (client-token budget) need a plan change or a new token, so don't retry them.
   - `500` `ih1001`: retry after a short wait.
   - Stop after a bounded number of attempts, such as 5. `422` `ih4023` means the key was already used for a different request: make a new key, and don't retry.
   - Run about three submits of one model at a time at most. More in parallel mostly earns `ih1002` refusals.
3. **Poll** `GET /v2/upload/jobs/{job_id}` until `status` is `completed` or `failed`. The status moves `queued` → `running` → `completed` | `failed`. `status_url` in the envelope is a path relative to `https://api.interhuman.ai`, not an absolute URL. A read that answers `503` is retried the same way.
4. **Bound the wait.** For `inter-2` and `inter-2-audio`, poll every 2 seconds with a timeout of about 10 minutes. For `inter-2-deep`, poll every 10 seconds and allow up to an hour or more: a 2-minute file can run for most of an hour when the model is busy. Keep the polling path even when you send `wait_seconds`, because the submit can still return `202`.
5. **Check `status` before reading `result`.** A failed job carries `error` (`error_id`, `message`, and optionally `correlation_id` and `link`). `ih1004` means the job was interrupted, for example a worker restart, or an `inter-2-deep` job that was still queued or running when its record expired: submit the file again as a new submit, with a **new** `Idempotency-Key`.
6. **For Deep sections, check each section's `status` too.** `transcript` and each cue list carry their own `status`. `completed` with an empty list means nothing was found. `failed` carries `error`, and the rest of the job is still whole.
7. **Store the result yourself.** The job is readable until `expires_at`: 24 hours after submission, or 72 hours for `inter-2-deep`. After that, or for an id that does not belong to the account, the read answers `404` with `ih4021`.

The SDKs don't retry on their own. A rejected submit or read throws `InterhumanApiError` (TypeScript) or raises `InterhumanAPIError` (Python) with `status`, `errorId` / `error_id`, `retryAfterSeconds` / `retry_after_seconds`, and the API body in `body`. A failed job is returned, not thrown.

## Example: TypeScript SDK (recommended for JS/TS)

```typescript
import { readFile } from "node:fs/promises";
import { basename } from "node:path";
import {
  InterhumanApiError,
  InterhumanClient,
  UploadJobIncludeFlag,
  UploadJobTimeoutError,
  UploadModel,
  newIdempotencyKey,
} from "@interhumanai/sdk";

const client = new InterhumanClient({
  accessToken: process.env.INTERHUMAN_API_KEY!, // server-side only; a client token in browsers
});

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

// No answer (status 0), 500, 503, 409 ih4024 and 429 ih3001/ih3002 are transient: retry them
// after Retry-After plus jitter, up to 5 attempts. Everything else is final. A 503 ih1003 that
// persists on a submit naming an inter-2-deep section won't clear: drop the flag instead.
const TRANSIENT_STATUSES = [0, 500, 503];
const TRANSIENT_CODES = ["ih4024", "ih3001", "ih3002"];

async function withRetry<T>(call: () => Promise<T>, attempts = 5): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await call();
    } catch (err) {
      const transient =
        err instanceof InterhumanApiError &&
        (TRANSIENT_STATUSES.includes(err.status) || TRANSIENT_CODES.includes(err.errorId ?? ""));
      if (!transient || attempt >= attempts) throw err;
      await sleep(((err.retryAfterSeconds ?? 2) + Math.random() * 3) * 1000);
    }
  }
}

const path = "/path/to/video.mp4";
const idempotencyKey = newIdempotencyKey(); // one key per submit, reused by every retry of it

try {
  // POST /v2/upload/analyze -> job envelope
  const submitted = await withRetry(async () =>
    client.upload.submit({
      file: { data: await readFile(path), filename: basename(path), contentType: "video/mp4" },
      model: UploadModel.Inter2, // or UploadModel.Inter2Audio / UploadModel.Inter2Deep
      include: [UploadJobIncludeFlag.Signals, UploadJobIncludeFlag.ConversationQualityOverall],
      idempotencyKey,
    }),
  );

  // GET /v2/upload/jobs/{job_id} until completed or failed. A failed job is returned, not thrown.
  // For inter-2-deep, use pollIntervalMs: 10_000 and a timeout of an hour or more.
  const job = await withRetry(() =>
    client.upload.waitForJob(submitted.job_id, { timeoutMs: 10 * 60 * 1000, pollIntervalMs: 2000 }),
  );

  // The SDK returns the parsed API JSON unchanged, so this prints the job envelope verbatim.
  console.log(JSON.stringify(job));
  if (job.status === "failed") process.exitCode = 1; // job.error has error_id / message
} catch (err) {
  if (err instanceof UploadJobTimeoutError) {
    // Still pending after timeoutMs. The job keeps running; err.job is the last envelope read.
    console.log(JSON.stringify(err.job));
  } else if (err instanceof InterhumanApiError && err.body) {
    // The submit or a read was rejected: err.body is the API error JSON, verbatim.
    console.log(JSON.stringify(err.body));
  } else {
    // No API body (a network failure, or a non-JSON answer): an error, not API output.
    console.error(err);
  }
  process.exitCode = 1;
}
```

- **Inter-2 Deep**: pass `model: UploadModel.Inter2Deep`, add `language: "en"` when you know the language, and add any of `UploadJobIncludeFlag.Transcript`, `.VisualCues`, `.LexicalCues`, and `.SpeechCues`.
- In a browser, pass the `File` or `Blob` itself as `file`, and build the client with `accessToken: clientToken`.
- `client.upload.getJob(jobId)` reads a job once, which is useful when the job id was stored and you resume later.
- A retried `waitForJob` starts its timeout again from the job id. Five retries suit a short wait. For a long `inter-2-deep` wait, keep your own overall deadline, or read with `getJob` in your own loop.

## Example: Python SDK (recommended for Python)

```python
import asyncio
import json
import os
import random
from collections.abc import Awaitable, Callable
from typing import TypeVar

from interhumanai import (
    InterhumanAPIError,
    InterhumanClient,
    UploadJob,
    UploadJobIncludeFlag,
    UploadJobStatus,
    UploadJobTimeoutError,
    UploadModel,
    new_idempotency_key,
)

T = TypeVar("T")


async def with_retry(call: Callable[[], Awaitable[T]], attempts: int = 5) -> T:
    """Retry what is transient after Retry-After plus jitter, up to `attempts` tries.

    No answer (status 0), 500, 503, 409 ih4024 and 429 ih3001/ih3002 are transient. A 503
    ih1003 that persists on a submit naming an inter-2-deep section won't clear: drop the flag.
    """
    attempt = 1
    while True:
        try:
            return await call()
        except InterhumanAPIError as err:
            transient = err.status in (0, 500, 503) or err.error_id in ("ih4024", "ih3001", "ih3002")
            if not transient or attempt >= attempts:
                raise
            await asyncio.sleep((err.retry_after_seconds or 2) + random.uniform(0, 3))
            attempt += 1


async def main() -> None:
    client = InterhumanClient(access_token=os.environ["INTERHUMAN_API_KEY"])
    idempotency_key = new_idempotency_key()  # one key per submit, reused by every retry of it

    try:
        # POST /v2/upload/analyze -> job envelope
        submitted = await with_retry(
            lambda: client.upload.submit(
                "/path/to/video.mp4",
                model=UploadModel.INTER_2,  # or UploadModel.INTER_2_AUDIO / UploadModel.INTER_2_DEEP
                include=[
                    UploadJobIncludeFlag.SIGNALS,
                    UploadJobIncludeFlag.CONVERSATION_QUALITY_OVERALL,
                ],
                content_type="video/mp4",
                idempotency_key=idempotency_key,
            )
        )
        # GET /v2/upload/jobs/{job_id} until completed or failed. A failed job is returned, not raised.
        # For inter-2-deep, use poll_interval=10 and a timeout of an hour or more.
        job = await with_retry(
            lambda: client.upload.wait_for_job(submitted.job_id, timeout=600, poll_interval=2)
        )
    except UploadJobTimeoutError as err:
        # Still pending after `timeout`. The job keeps running; err.job is the last envelope read.
        assert isinstance(err.job, UploadJob)
        print(json.dumps(err.job.model_dump(mode="json", exclude_unset=True)))
        raise SystemExit(1)
    except InterhumanAPIError as err:
        if err.body is None:
            raise  # No API body (a network failure, or a non-JSON answer): an error, not API output.
        # The submit or a read was rejected: err.body is the API error JSON, verbatim.
        print(json.dumps(err.body))
        raise SystemExit(1)

    # SDK objects are pydantic models. exclude_unset=True keeps the fields the API sent that this SDK knows.
    print(json.dumps(job.model_dump(mode="json", exclude_unset=True)))
    if job.status is UploadJobStatus.FAILED:  # job.error has error_id / message
        raise SystemExit(1)


asyncio.run(main())
```

- **Inter-2 Deep**: pass `model=UploadModel.INTER_2_DEEP`, add `language="en"` when you know the language, and add any of `UploadJobIncludeFlag.TRANSCRIPT`, `.VISUAL_CUES`, `.LEXICAL_CUES`, and `.SPEECH_CUES`.
- `file` also accepts raw `bytes` or an open binary file object. Pass a path or `bytes` when you retry: a file object is read once, so a retry would send it empty.
- `await client.upload.get_job(job_id)` reads a job once.

## Raw HTTP Fallback

Use raw HTTP only when neither SDK fits: another language, a shell script, an environment where you cannot install packages, or when the user needs the exact response bytes. Implement the same lifecycle yourself: an `Idempotency-Key` per submit, retries on `503` and `409` after `Retry-After`, polling with a bound, a `status` check, and handling for `404` `ih4021`.

```bash
# One key per submit. Reuse it only to retry this same submit.
IDEMPOTENCY_KEY="$(uuidgen)"

# Submit. Answers 202 with the job envelope (or 200 if wait_seconds sufficed).
curl -sS -X POST https://api.interhuman.ai/v2/upload/analyze \
  -H "Authorization: Bearer $INTERHUMAN_API_KEY" \
  -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
  -F "file=@/path/to/video.mp4;type=video/mp4" \
  -F "model=inter-2" \
  -F "include[]=signals" \
  -F "include[]=conversation_quality_overall"

# Read the job until status is completed or failed (JOB_ID = job_id from the submit).
curl -sS https://api.interhuman.ai/v2/upload/jobs/$JOB_ID \
  -H "Authorization: Bearer $INTERHUMAN_API_KEY"
```

```python
import os
import random
import time
import uuid
from collections.abc import Callable

import requests

API = "https://api.interhuman.ai"
AUTH = {"Authorization": f"Bearer {os.environ['INTERHUMAN_API_KEY']}"}


TRANSIENT_CODES = {"ih4024", "ih3001", "ih3002"}  # 409 / 429 codes worth a retry


def is_transient(response: requests.Response) -> bool:
    if response.status_code in (500, 503):
        return True
    if response.status_code in (409, 429):
        try:
            return response.json().get("error_id") in TRANSIENT_CODES
        except ValueError:
            return False
    return False


def send(make_request: Callable[[], requests.Response], attempts: int = 5) -> requests.Response:
    """Send a request, retrying no answer and transient statuses after Retry-After plus jitter."""
    attempt = 1
    while True:
        try:
            response = make_request()
        except (requests.ConnectionError, requests.Timeout):
            if attempt >= attempts:
                raise
            response = None
        if response is not None and (not is_transient(response) or attempt >= attempts):
            return response
        retry_after = response.headers.get("Retry-After", "2") if response is not None else "2"
        time.sleep(float(retry_after) + random.uniform(0, 3))
        attempt += 1


path = "/path/to/video.mp4"
submit_headers = {**AUTH, "Idempotency-Key": str(uuid.uuid4())}  # same key on every retry


def submit() -> requests.Response:
    with open(path, "rb") as f:
        return requests.post(
            f"{API}/v2/upload/analyze",
            headers=submit_headers,
            files={"file": (os.path.basename(path), f, "video/mp4")},
            data={"model": "inter-2", "include[]": ["signals", "conversation_quality_overall"]},
            timeout=300,
        )


response = send(submit)
if not response.ok:
    print(response.text)  # the API error body, verbatim
    raise SystemExit(1)
job = response.json()  # 202 pending, or 200 terminal

deadline = time.monotonic() + 600  # an hour or more for inter-2-deep
while job["status"] not in ("completed", "failed"):
    if time.monotonic() > deadline:
        raise TimeoutError(f"job {job['job_id']} still {job['status']}")
    time.sleep(2)  # 10 for inter-2-deep
    response = send(lambda: requests.get(f"{API}{job['status_url']}", headers=AUTH, timeout=30))
    if not response.ok:  # 404 ih4021: unknown or expired job
        print(response.text)
        raise SystemExit(1)
    job = response.json()

print(response.text)  # the terminal job envelope, verbatim
```

## Response Format

Both routes return the same **job envelope** for every model:

| Field | Always | Description |
|-------|--------|-------------|
| `job_id` | yes | 32-character hex id |
| `status` | yes | `queued`, `running`, `completed`, `failed` |
| `model` | yes | The model submitted, such as `inter-2` |
| `created_at`, `expires_at` | yes | ISO 8601 UTC timestamps |
| `status_url` | yes | `/v2/upload/jobs/{job_id}`, relative to the API base URL |
| `result` | when `completed` | The analysis (below) |
| `error` | when `failed` | Standard error body: `error_id`, `message`, `correlation_id`, `link` |

Optional fields and sections are omitted when they do not apply, rather than sent as `null`. The exceptions are the five reasoning sections and the `speaker_id` / `speaker_role` fields, which can be an explicit `null`.

`result` contains:
- `duration_seconds`, `window_seconds`
- `windows[]`, one entry per fixed-length window in file order. Each has `index`, `start_seconds`, `end_seconds`, `engagement_status` (`engaged`, `neutral`, or `disengaged`), and `signals[]`. A window signal's `start`/`end` is the window's span, so a signal that lasts several windows appears in each of them.
  - On `inter-2-deep`, a window also carries `reasoning` whenever the model wrote a trace for it, so check that it is there before reading it. It has `trace`, the whole reasoning as written, and five sections: `baseline_context`, `observable_evidence`, `appraisal_inference`, `mental_state_hypothesis`, and `signal_conclusion`. The five sections are `null` when the trace could not be split into them, and `trace` still carries all of it.
- `signals[]`, only with `include[]=signals`. This is the merged whole-file list. Do not rebuild it by concatenating `windows[].signals[]`, because that gives one entry per window instead of merged spans.
- `conversation_quality`, only with a CQI flag. It has `overall` and/or `timeline`: `quality_index`, `clarity`, `authority`, `energy`, `rapport`, and `learning`, each 0–100. A requested section is present even when nothing was detected, with every dimension at the neutral 50.
- `inter-2-deep` only, each when its flag was sent. Read `status` first: `completed` or `failed` with `error`.
  - `transcript`: `language`, `language_source` (`requested` or `detected`), `language_probability`, `speaker_roles_status` (`mapped`, `unmapped`, `no_face`, or `failed`; treat an unknown value as `unmapped`), `speakers[]` (`speaker_id`, `speaker_role`), `word_timing`, `words[]` (`text`, `start`, `end`, `speaker_id`, `speaker_role`), and `segments[]` (`speaker_id`, `start`, `end`, `speaker_role`). `speaker_role` is `fg_speaker` (on camera), `bg_speaker` (off camera), or `null`.
  - `speaker_id` names one voice in every section: the transcript and all three cue lists. `transcript.speakers` lists every voice with its role, and is there when you asked for `transcript`. When `speaker_roles_status` is `mapped` and each role is held by one voice, 0 is the off-camera voice and 1 is the person on camera, and any other voice is 2 or higher. Otherwise the numbers only tell the voices apart, so read `speaker_role` to know who a speaker is.
  - `visual_cues.cues[]`: `label`, `start`, `end`, `description`, `body_id` (`P1`, `P2`, ...: the person seen), and `speaker_id` and `speaker_role` (the voice that was speaking at that moment, or `null` in silence). The person seen is often listening, so a cue on `P1` can carry the off-camera speaker's `speaker_id`.
  - `lexical_cues.cues[]`: `label` (such as `hedge` or `false start`), `start`, `end`, `quote`, `core_quote`, `description`, `speaker_id`, `speaker_role`, `word_start`, `word_end`.
  - `speech_cues.cues[]`: `label`, `feature` (such as `speech_rate`, `pitch_level`, or `interruption`), `start`, `end`, `value`, `z`, `description`, `quote`, `speaker_id`, `speaker_role`, `word_start`, `word_end`.
  - Earlier results named these fields `speaker`, `visible_participant`, and `context_speaker`. Those names are no longer returned: read `speaker_id`, `body_id`, and a visual cue's `speaker_role`.
  - Cue labels and features are open vocabularies, so treat an unknown value as data and do not reject it.

Each signal has these fields, and no `modality`:
- `type`: `agreement`, `confidence`, `confusion`, `disagreement`, `frustration`, `hesitation`, `interest`, `skepticism`, `stress`, or `uncertainty`, or the six-type subset on `inter-2-audio`. These are the published types. The SDK `SignalType` unions may list extra values. See [Social signals](https://docs.interhuman.ai/explanations/social-signals).
- `start`, `end`: seconds from the start of the file
- `probability`: `high`, `medium`, or `low`. Omitted when the model gave none.
- `rationale`: a short, evidence-based explanation. Omitted when the model gave none.

### Example: completed job

```json
{
  "job_id": "3f1c2b7a9d4e4c8fa1b2c3d4e5f60718",
  "status": "completed",
  "model": "inter-2",
  "created_at": "2026-09-11T10:00:00Z",
  "expires_at": "2026-09-12T10:00:00Z",
  "status_url": "/v2/upload/jobs/3f1c2b7a9d4e4c8fa1b2c3d4e5f60718",
  "result": {
    "duration_seconds": 10.0,
    "window_seconds": 5.0,
    "windows": [
      {
        "index": 0,
        "start_seconds": 0.0,
        "end_seconds": 5.0,
        "engagement_status": "engaged",
        "signals": [
          {
            "type": "confidence",
            "start": 0.0,
            "end": 5.0,
            "probability": "high",
            "rationale": "Steady eye contact, upright posture and a firm, even tone throughout."
          }
        ]
      },
      {
        "index": 1,
        "start_seconds": 5.0,
        "end_seconds": 10.0,
        "engagement_status": "neutral",
        "signals": []
      }
    ],
    "signals": [
      {
        "type": "confidence",
        "start": 0.0,
        "end": 5.0,
        "probability": "high",
        "rationale": "Steady eye contact, upright posture and a firm, even tone throughout."
      }
    ]
  }
}
```

### Example: failed job

```json
{
  "job_id": "3f1c2b7a9d4e4c8fa1b2c3d4e5f60718",
  "status": "failed",
  "model": "inter-2",
  "created_at": "2026-09-11T10:00:00Z",
  "expires_at": "2026-09-12T10:00:00Z",
  "status_url": "/v2/upload/jobs/3f1c2b7a9d4e4c8fa1b2c3d4e5f60718",
  "error": {
    "error_id": "ih5002",
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
    "link": "https://docs.interhuman.ai/api-reference/error-handling#ih5002-corrupted-media",
    "message": "Unable to process the file: it is corrupted or cannot be read."
  }
}
```

## Error Responses

HTTP errors return JSON with `error_id`, `message`, `correlation_id`, and `link`. Branch on `error_id`, not on the status or the message text, and log `correlation_id`.

| Status | Codes | Meaning |
|--------|-------|---------|
| `200` | — | Terminal job within `wait_seconds`. Check `status`. |
| `202` | — | Job accepted and pending. Poll it. |
| `400` | `ih4001`, `ih4002`, `ih4004`, `ih4005`, `ih4007` | No `file` field, container the model does not read, too long, an invalid parameter (`model`, `wait_seconds`, a flag or `language` the model does not take, a malformed `Idempotency-Key`), or too short |
| `401` | `ih2001`, `ih2002`, `ih2010`, `ih2011`, `ih2014` | Invalid or missing API key, or an expired, invalid, or revoked client token |
| `403` | `ih2003` | The credential lacks `interhumanai.upload` |
| `404` | `ih4021` | Job unknown to this account, or expired |
| `409` | `ih4024` | The first submit with this `Idempotency-Key` is still being accepted. Retry after `Retry-After`. |
| `413` | `ih4003` | File over 100 MB |
| `422` | `ih4001`, `ih5001`, `ih5002`, `ih5008`, `ih4023` | An empty file, no video, an unreadable container, no audio, or an `Idempotency-Key` reused for a different request |
| `429` | `ih3001`, `ih3002`, `ih3003`, `ih3006` | Rate limit, concurrency limit, usage quota, or the client token's video budget |
| `503` | `ih1002`, `ih1003` | Temporarily unable to take or read jobs, or a model or section this deployment does not serve. Retry after `Retry-After`. |

A job that fails *after* it was accepted is not an HTTP error. It is a `failed` envelope, with codes such as `ih1004` (interrupted: submit again with a new key), `ih5002`, `ih5004`, or `ih5008` (an `inter-2-deep` file with no audio). See [Error handling](https://docs.interhuman.ai/api-reference/error-handling).

## Output Rules

**CRITICAL**: This skill is a strict wrapper. You MUST:

1. Return the job envelope JSON exactly as the API returned it: the terminal envelope, or the last envelope read if the wait timed out. For an HTTP error, return the API error body.
2. Not summarize, transform, rename, filter, or reorder fields, windows, signals, reasoning, transcript words, or cues.
3. Not add fields the API did not send, such as a `modality` or `null` placeholders.
4. Not add commentary or interpretation.
5. Serialize SDK objects faithfully:
   - **TypeScript**: the SDK returns the parsed API JSON unchanged, so use `JSON.stringify(job)`.
   - **Python**: the SDK returns pydantic models, so use `job.model_dump(mode="json", exclude_unset=True)`. `exclude_unset=True` drops SDK defaults the API never sent, which a plain `model_dump()` would add as `null` fields. Enum values become their strings, and timestamps are re-rendered as ISO 8601. The models keep only the fields this SDK version knows: a field the API added later is dropped, and a value outside the SDK's enums fails validation. When the output must be complete and exact, use the raw HTTP fallback and return the response body.

## References

- [Analyze an upload](https://docs.interhuman.ai/api-reference/upload-analyze) and [Upload jobs](https://docs.interhuman.ai/api-reference/upload-jobs)
- [Video Analysis quickstart](https://docs.interhuman.ai/getting-started/video-upload-quickstart) and [Audio Analysis quickstart](https://docs.interhuman.ai/getting-started/audio-upload-quickstart)
- [TypeScript SDK](https://docs.interhuman.ai/sdk-reference/typescript-sdk) and [Python SDK](https://docs.interhuman.ai/sdk-reference/python-sdk)
- [Authentication](https://docs.interhuman.ai/api-reference/authentication) and [Client tokens](https://docs.interhuman.ai/api-reference/client-tokens)
- [Error handling](https://docs.interhuman.ai/api-reference/error-handling)
