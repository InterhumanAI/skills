---
name: interhuman-stream-analyze
description: Analyze live or chunked video or audio as it arrives over the Interhuman API WebSocket (wss://api.interhuman.ai/v2/stream/analyze) through the official TypeScript (@interhumanai/sdk) or Python (interhumanai) SDK, with apiVersion "v2" passed explicitly. Covers the Inter-2 (video) and Inter-2 Audio (audio, including raw PCM) models. Use for live streams, MediaRecorder chunks, microphone or telephony audio, WebSocket, or /v2/stream/analyze. Returns each JSON event envelope without modification.
---

# Interhuman Stream Analyze

Analyze live media with an Inter-2 model over a WebSocket. You send binary media chunks, and the server sends back typed JSON event envelopes as analysis progresses.

- **Endpoint**: `wss://api.interhuman.ai/v2/stream/analyze`
- **Client**: the official SDK for the user's environment, with **`apiVersion: "v2"` passed explicitly**. Use a raw WebSocket only as a fallback (see [Raw WebSocket fallback](#raw-websocket-fallback)).

## When to Use

Use this skill when:
- Analyzing live or ongoing media, such as a camera or microphone in a browser, a capture pipeline, or a telephony or speech pipeline
- Sending media in pieces as it is produced, such as `MediaRecorder` timeslices or PCM frames
- You need incremental events (`signal.detected`, `engagement.updated`, ...) while the session runs

Do NOT use this skill for:
- A complete recorded file you want analyzed as a whole. Use **interhuman-post-processing** (`POST /v2/upload/analyze`) instead. That is also the only way to use Inter-2 Deep, which the stream does not serve.

## Choose the Model

| Model | Reads | Send | Signals |
|-------|-------|------|---------|
| `inter-2` (default) | Video: picture and sound together | One continuous WebM or fragmented-MP4 stream with **both** a video and an audio track | The ten published types |
| `inter-2-audio` (Inter-2 Audio) | Audio alone | The same WebM or fragmented-MP4 stream, with or without video, **or** raw PCM once `audio_format` is declared | `agreement`, `confidence`, `frustration`, `hesitation`, `interest`, `uncertainty` |

Both models need the `interhumanai.stream` scope and send the same envelope types. Name the model with the `model` query parameter (SDK: `model` option), or with `model` in a session config sent before the first media frame.

## Choose the Client

| Environment | Use | Install |
|-------------|-----|---------|
| Browser, or Node (Node 22+ has a global `WebSocket`; on Node 18/20, pass a `ws` factory) | [`@interhumanai/sdk`](https://docs.interhuman.ai/sdk-reference/typescript-sdk) | `npm install @interhumanai/sdk` |
| Python 3.10+ (server-side) | [`interhumanai`](https://docs.interhuman.ai/sdk-reference/python-sdk) | `pip install interhumanai` |
| Any other language, or an environment where neither SDK can be installed | [Raw WebSocket fallback](#raw-websocket-fallback) | a WebSocket library |

Use **SDK 5.1.0 or later**: 5.1.0 is the first to mint client tokens on `/v2/client_tokens`, and older SDKs mint on deprecated routes that stop working after 2027-03-31 (UTC). Open the session with `client.stream({ apiVersion: "v2" })` in TypeScript, or `client.stream(api_version="v2")` in Python. `"v2"` is the SDK default; passing it explicitly keeps the code independent of that default.

## Credentials

- The credential needs the **`interhumanai.stream`** scope, which covers both models.
- **Server-side** (Node or Python): keep the API key in the environment, for example `INTERHUMAN_API_KEY`, and pass it as `accessToken` / `access_token`.
- **Browser**: never ship the API key, and never put it in a `NEXT_PUBLIC_`, `VITE_`, or `REACT_APP_` variable. Your backend mints a short-lived, capped client token with [`POST /v2/client_tokens`](https://docs.interhuman.ai/api-reference/client-tokens) (SDK: `client.auth.createClientToken({ apiKey, ... })` / `await client.auth.create_client_token(api_key=..., ...)`, which sends the API key in the request body). Mint it with `scopes: ["interhumanai.stream"]`, the default, and caps such as an expiry, a maximum duration, a `max_video_seconds` budget, and `allowed_origins`, then return only the token to the browser. Revoke a token early with `POST /v2/client_tokens/revoke` (SDK: `client.auth.revokeClientToken({ apiKey, token })` / `await client.auth.revoke_client_token(api_key=..., token=...)`).
- **Transport**: browsers cannot set headers on a WebSocket, so the credential travels as the subprotocol pair `Sec-WebSocket-Protocol: access_token, <credential>`, as in `new WebSocket(url, ["access_token", token])`. The TypeScript SDK does this for you. Server-side clients may send `Authorization: Bearer <credential>` instead, which the Python SDK does.

See [Authentication](https://docs.interhuman.ai/api-reference/authentication) and [Build with the stream endpoint](https://docs.interhuman.ai/how-to/build-with-the-stream-endpoint).

## Session Lifecycle

1. **Connect** to `/v2/stream/analyze`, optionally with `?model=inter-2-audio`. An invalid model is refused with `ih4005` and close `1008`. A credential that fails at connect is refused right after the connection opens, with an `error` envelope and close `4001` (`4029` when throttled).
2. **Wait for `session.ready`** before sending media. It carries the session limits: `session_idle_timeout_seconds`, `session_max_duration_seconds`, `min_segment_size_bytes`, `max_segment_size_bytes`, and `max_segment_duration_seconds`. It also carries `supported_session_config_options`: the `include` flags and the `model` values this credential may select. A session refused after the handshake gets an `error` envelope and a close **without** `session.ready`. For example, `ih1002` or `ih1003` with close `1013` means no backend can take the session now. Nothing is analyzed or billed, so reconnect after a wait. The SDKs' `waitForSessionReady()` / `wait_for_session_ready()` reject or raise in that case.
3. **Configure (optional)** with a JSON text frame. The server acknowledges it with `session.updated`:
   ```json
   { "include": ["conversation_quality_overall", "conversation_quality_timeline"], "model": "inter-2" }
   ```
   - `include` opts in to `conversation_quality.updated` sections. Each config frame fully replaces the previous `include`.
   - `model` and `audio_format` are session state. A frame that omits them keeps the values in force, and they can change only before the first media frame. Put `audio_format` in the same frame as the `include` you want.
4. **Send media** as binary frames.
   - **Container media** (either model): one continuous WebM or fragmented-MP4 stream, in order, exactly as the recorder produced it. The first chunk carries the container header. A browser can use `MediaRecorder` with `video/webm;codecs=vp9,opus` and `recorder.start(3000)`. Keep each frame small (1–3 s of media). The hard limit is 32 MB per WebSocket message (`ih6002`), which `session.ready` reports as `max_segment_size_bytes`. Do not re-slice, re-mux, or concatenate the recorder's output (`ih5004`), and do not send a later chunk on a new session without the chunks before it.
   - **Raw PCM** (`inter-2-audio` only): send `{"audio_format": {"encoding": "pcm_s16le", "sample_rate": 16000, "channels": 1}}` (8000, 16000 or 24000 Hz, mono; the API resamples 8000 and 24000 Hz to the 16 kHz the model hears, so send telephony audio at its native 8 kHz, and declaring 8000 through an SDK needs SDK 6.1.0 or later), wait for `session.updated`, then send signed 16-bit little-endian samples with `sendAudio()` / `send_audio()`. Frames can be any size and cut at any byte boundary, such as 100 ms each.
5. **Read events** as they arrive, and keep them client-side. There is no end-of-session summary.
6. **Close gracefully**: send `{"type": "session.close"}` (SDK: `requestClose()` / `request_close()`) *after* the last media frame. The server answers `session.closing` with `data.max_drain_seconds`, rejects further media, and finishes the accepted analysis, including `signal.ended` for still-active signals. It then sends `session.ended` and closes with code `1000`. Wait for `session.ended` or the close rather than closing the socket yourself. An immediate `close()` discards the trailing analysis.
7. **Reconnect, don't resume.** A refused or closed session is not resumed. Open a new session with a fresh recorder, so the stream begins with its header again.

The SDKs send an `X-Client-Request-Id` header or an `ih_request_id` query parameter on each handshake. Pass `clientRequestId` / `client_request_id` to use your own ID. Log it, together with the `correlation_id` that every envelope carries.

## Example: TypeScript SDK (Node, server-side)

```typescript
import { spawn } from "node:child_process";
import { once } from "node:events";
import { IncludeFlag, InterhumanClient } from "@interhumanai/sdk";

const client = new InterhumanClient({
  accessToken: process.env.INTERHUMAN_API_KEY!, // server-side only
  // Node 18/20: webSocket: (url, protocols) => new WebSocket(url, protocols) as any,  (import WebSocket from "ws")
});

const stream = client.stream({ apiVersion: "v2" }); // always explicit; add model: "inter-2-audio" for audio alone

// Every server envelope, verbatim. The SDK passes the parsed JSON through unchanged.
stream.on("message", (event) => console.log(JSON.stringify(event)));
const closed = new Promise<{ code: number; reason: string }>((resolve) => stream.once("close", resolve));

await stream.connect();
await stream.waitForSessionReady(); // rejects if the session is refused (e.g. ih1002, ih1003)
stream.updateConfig({ include: [IncludeFlag.ConversationQualityOverall] });

// Forward each chunk your recorder or pipeline writes, in order, as it arrives.
// Here ffmpeg stands in for the recorder: it plays a file at its natural pace and writes WebM to stdout.
const recorder = spawn(
  "ffmpeg",
  [
    ...["-hide_banner", "-loglevel", "error", "-re", "-i", "/path/to/clip.mp4"],
    ...["-c:v", "libvpx", "-deadline", "good", "-cpu-used", "5", "-b:v", "1M"],
    ...["-c:a", "libopus", "-f", "webm", "pipe:1"],
  ],
  { stdio: ["ignore", "pipe", "inherit"] },
);
const exited = once(recorder, "close");
for await (const chunk of recorder.stdout) stream.sendVideo(chunk as Buffer);
await exited;

stream.requestClose(); // after the last chunk: drain, session.ended, close 1000
const info = await closed;
if (info.code !== 1000) process.exitCode = 1;
```

Typed handlers are available too, such as `stream.on("signal.detected", (e) => ...)`, `"engagement.updated"`, `"error"`, and `"session.ended"`. `"socketError"` reports transport failures, which are separate from the `error` envelope.

## Example: TypeScript SDK (browser, client token)

```typescript
import { InterhumanClient } from "@interhumanai/sdk";

// Your backend route mints the client token with POST /v2/client_tokens.
const clientToken = await fetch("/api/interhuman/stream-token").then((r) => r.text());

const client = new InterhumanClient({ accessToken: clientToken });
const stream = client.stream({ apiVersion: "v2" });
stream.on("message", (event) => console.log(JSON.stringify(event)));

const media = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
const mimeType = ["video/webm;codecs=vp9,opus", "video/webm;codecs=vp8,opus", "video/webm"].find(
  (type) => MediaRecorder.isTypeSupported(type),
);
const recorder = new MediaRecorder(media, mimeType ? { mimeType } : {});

// Keep this handler synchronous so every blob goes out in order before session.close.
recorder.addEventListener("dataavailable", (event) => {
  if (event.data.size > 0) stream.sendVideo(event.data);
  if (recorder.state === "inactive") stream.requestClose(); // after the final blob
});
stream.on("session.ended", () => media.getTracks().forEach((track) => track.stop()));

await stream.connect();
await stream.waitForSessionReady();
recorder.start(3000); // one blob every 3 s
// Later, to stop: recorder.stop(). The handler sends the last blob, then session.close.
```

For a microphone alone, request `{ audio: true }`, record `audio/webm;codecs=opus`, and open the session with `client.stream({ apiVersion: "v2", model: "inter-2-audio" })`.

## Example: Python SDK (server-side)

```python
import asyncio
import json
import os

from interhumanai import IncludeFlag, InterhumanClient, SessionReadyEvent, UnknownEvent


async def forward_recorder(stream, path: str) -> None:
    """Send each chunk the recorder writes, in order, as it arrives; then close gracefully."""
    # ffmpeg stands in for the recorder: it plays a file at its natural pace and writes WebM to stdout.
    recorder = await asyncio.create_subprocess_exec(
        *("ffmpeg", "-hide_banner", "-loglevel", "error", "-re", "-i", path),
        *("-c:v", "libvpx", "-deadline", "good", "-cpu-used", "5", "-b:v", "1M"),
        *("-c:a", "libopus", "-f", "webm", "pipe:1"),
        stdout=asyncio.subprocess.PIPE,
    )
    assert recorder.stdout is not None
    while chunk := await recorder.stdout.read(64 * 1024):
        await stream.send_video(chunk)
    await recorder.wait()
    await stream.request_close()  # after the last chunk: drain, session.ended, close 1000


async def main() -> None:
    client = InterhumanClient(access_token=os.environ["INTERHUMAN_API_KEY"])
    stream = client.stream(api_version="v2")  # always explicit; add model="inter-2-audio" for audio alone
    sender: asyncio.Task[None] | None = None

    async with stream:  # connects; closes on exit
        # Iterate from the start: it yields every envelope in arrival order until the server
        # closes, so a refused session's error envelope is printed too, and then the loop ends.
        async for event in stream:
            payload = (
                event.raw
                if isinstance(event, UnknownEvent)
                else event.model_dump(mode="json", exclude_unset=True)
            )
            print(json.dumps(payload))
            if isinstance(event, SessionReadyEvent):
                await stream.update_config(include=[IncludeFlag.CONVERSATION_QUALITY_OVERALL])
                sender = asyncio.create_task(forward_recorder(stream, "/path/to/clip.mp4"))
        if sender is not None:
            await sender

    if stream.close_info and stream.close_info.code != 1000:
        raise SystemExit(1)


asyncio.run(main())
```

For raw PCM on Inter-2 Audio, open `client.stream(api_version="v2", model=StreamModel.INTER_2_AUDIO)`. Send `audio_format` in the same config as the `include` you want, because each config replaces `include`: `await stream.update_config(include=[IncludeFlag.CONVERSATION_QUALITY_OVERALL], audio_format=RawAudioFormat(encoding="pcm_s16le", sample_rate=16000, channels=1))`. Then wait for `session.updated`. Then send samples with `await stream.send_audio(frame)`. `StreamModel` and `RawAudioFormat` are exported by `interhumanai`.

The Python SDK yields pydantic models. `model_dump(mode="json", exclude_unset=True)` keeps the fields the server sent that this SDK version models, including explicit `null`s. Without it, events would gain `null` fields that the API never sent. Event types this SDK version does not know arrive as `UnknownEvent`, with the original envelope in `.raw`. A field the SDK does not model is dropped, and a value outside its enums ends the iteration with an `InterhumanError`. When every field must pass through, use the raw WebSocket fallback.

## Raw WebSocket Fallback

Use a raw WebSocket only when neither SDK fits. You then own the whole lifecycle above: authentication, waiting for `session.ready`, ordering, `session.close`, and close codes.

```javascript
// Browser: credential via the subprotocol pair; use a client token, never the API key.
const ws = new WebSocket("wss://api.interhuman.ai/v2/stream/analyze", ["access_token", clientToken]);
ws.binaryType = "arraybuffer";
ws.addEventListener("message", (e) => {
  const event = JSON.parse(e.data);
  console.log(e.data); // verbatim envelope
  if (event.type === "session.ready") {
    ws.send(JSON.stringify({ include: ["conversation_quality_overall"] }));
    // start sending recorder chunks with ws.send(blob) ... then:
    // ws.send(JSON.stringify({ type: "session.close" }));
  }
});
```

```python
import asyncio
import json
import os

from websockets.asyncio.client import connect


async def forward_recorder(ws, path: str) -> None:
    """Send each chunk the recorder writes, in order; then ask for a graceful close."""
    recorder = await asyncio.create_subprocess_exec(  # ffmpeg stands in for the recorder
        *("ffmpeg", "-hide_banner", "-loglevel", "error", "-re", "-i", path),
        *("-c:v", "libvpx", "-deadline", "good", "-cpu-used", "5", "-b:v", "1M"),
        *("-c:a", "libopus", "-f", "webm", "pipe:1"),
        stdout=asyncio.subprocess.PIPE,
    )
    assert recorder.stdout is not None
    while chunk := await recorder.stdout.read(64 * 1024):
        await ws.send(chunk)
    await recorder.wait()
    await ws.send(json.dumps({"type": "session.close"}))


async def main() -> None:
    headers = {"Authorization": f"Bearer {os.environ['INTERHUMAN_API_KEY']}"}
    sender: asyncio.Task[None] | None = None
    async with connect(
        "wss://api.interhuman.ai/v2/stream/analyze", additional_headers=headers, max_size=None
    ) as ws:
        async for message in ws:  # ends when the server closes
            print(message)  # verbatim envelope
            if json.loads(message)["type"] == "session.ready":
                await ws.send(json.dumps({"include": ["conversation_quality_overall"]}))
                sender = asyncio.create_task(forward_recorder(ws, "/path/to/clip.mp4"))
    if sender is not None:
        await sender


asyncio.run(main())
```

## Server Messages

Every server message is a JSON text frame with `type`, `timestamp` (ISO 8601), `correlation_id`, and `data`. Branch on `type`. All times in `data` (`start`, `end`, `ranges`) are **absolute, session-cumulative seconds** across every chunk sent on the connection.

| `type` | `data` fields |
|--------|---------------|
| `session.ready` | `session_idle_timeout_seconds`, `session_max_duration_seconds`, `max_segment_duration_seconds` (or `null`), `min_segment_size_bytes`, `max_segment_size_bytes`, `supported_session_config_options` (`include`, `model`) |
| `session.updated` | `include`, `model` (the active model) |
| `signal.detected` | `signal_type`, `start`, `probability`, `rationale`. A signal became active. |
| `signal.updated` | `signal_type`, `start`, `probability`, `rationale`. An active signal's probability or rationale changed. |
| `signal.ended` | `signal_type`, `end`. A signal stopped being active. |
| `engagement.updated` | `state` (`engaged`, `neutral`, or `disengaged`), `start`. Sent when the level changes. |
| `conversation_quality.updated` | `overall` and/or `timeline`, per the session's `include`. Values 0–100: `quality_index`, `clarity`, `authority`, `energy`, `rapport`, `learning`. |
| `coverage.degraded` | `ranges[]`, `reason` (`video_gap`). Analyzed with partial video; informational. |
| `coverage.dropped` | `ranges[]`. Skipped under backpressure or a stream gap; not billed; informational. |
| `session.closing` | `max_drain_seconds` |
| `session.ended` | `reason` (`client_shutdown`). This is the last message; the server then closes with code `1000`. |
| `error` | `code`, `message`, `link` (or `null`), `segment` (or `null`) |

A deployment may send fields beyond the ones listed here. Pass them through untouched, and do not depend on them.

**Signal payloads have no `modality` field**, because the session's `model` names the evidence. Do not read, require, or add `data.modality`.

`signal_type` is one of `agreement`, `confidence`, `confusion`, `disagreement`, `frustration`, `hesitation`, `interest`, `skepticism`, `stress`, or `uncertainty`, or the six-type subset on `inter-2-audio`. These are the published types; see [Social signals](https://docs.interhuman.ai/explanations/social-signals). The SDK `SignalType` unions may list extra values. `probability` is `high`, `medium`, or `low`.

```json
{
  "type": "signal.detected",
  "timestamp": "2026-11-30T10:00:03.000000Z",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "signal_type": "agreement",
    "start": 3.0,
    "probability": "high",
    "rationale": "Subject nodded repeatedly while maintaining eye contact."
  }
}
```

Full schemas: [Stream analysis](https://docs.interhuman.ai/api-reference/stream-analyze) (AsyncAPI channel `stream_analyze_v2`).

## Errors and Close Codes

Errors arrive as `error` envelopes (`data.code`, `data.message`, `data.link`, `data.segment`). An error is either a **notice**, after which the session stays open, or a **refusal**, after which the server closes the connection. Branch on `data.code`.

| Code | Session | What to do |
|------|---------|------------|
| `ih1002`, `ih1003` (close `1013`) | Closed, at connect or after a config that switches the model | No backend can take the session now. Reconnect after a wait plus jitter. |
| `ih1001`, `ih1002` | A notice about one analysis window | Keep sending; later windows are analyzed as usual |
| `ih2003` (close `4003`) | Closed at connect | The credential lacks `interhumanai.stream`. On a later config frame it is a notice, and the session keeps its current model. |
| `ih2013` (close `4003`) | Closed | The browser `Origin` is not in the client token's `allowed_origins` |
| `ih2001`, `ih2002`, `ih2010`, `ih2011`, `ih2014`, `ih2015` (close `4001`) | Closed at connect | The credential is invalid, missing, expired, or revoked. Fix it, or mint a new client token, before reconnecting. `ih2014` also closes a running session whose client token was revoked. |
| `ih3001` (close `4029`) | Closed at connect | Too many failed credentials from your address. The message says how many seconds to wait. |
| `ih3002`, `ih3003`, `ih3006` (close `4029`) | Closed | Too many sessions, quota used up, or the client token's video budget used up |
| `ih4005` (close `1008`) | Closed | Invalid `model`. Use `inter-2` or `inter-2-audio`. |
| `ih4006` (close `1007`) | Closed | A config frame is not well-formed JSON |
| `ih5001`, `ih5002`, `ih5004`, `ih5005` | A notice | The media lacks the track the model reads, or is unreadable or malformed. Send recorder output verbatim, in order, with the right tracks. |
| `ih6001` (close `1008`) | Closed | Invalid session config frame, such as a bad `audio_format`. Fix it and reconnect. |
| `ih6002` (close `1009`) | Closed | Message too large. Send smaller chunks (1–3 s). |
| `ih6003` / `ih6004` (close `1001`) | Closed | Idle timeout / maximum session duration. Open a new session. |
| `ih6005` (close `1001`), `ih6006` | Closed / a warning | The server is restarting. Reconnect when the close arrives. |
| `ih6007` | A notice | A chunk could not be decoded. If it repeats and no analysis arrives, start a new session with a fresh recorder. |
| `ih6011` | A notice | The WebM stream lost alignment: bytes were dropped or reordered between the recorder and the API, so analysis may stop or its timing may be wrong. If it persists, restart the recorder so it sends a new header, or reconnect. |
| `ih6008` (close `1008`) | Closed | The client token's `max_bytes` cap was reached. Mint a new token with a larger `max_bytes` (or none), and start a new session. |
| `ih6010` (close `1008`) | Closed | The stream is not advancing. Send the header first, then chunks that end on a media-unit boundary. |
| `ih6009` | A notice | Media sent after `session.close`. Stop sending, and read until `session.ended`. |

Every refusal at connect arrives right after the connection opens, as an `error` envelope followed by its close code, with either way of sending the credential: a credential that fails (invalid, expired, or revoked) closes with `4001`, too many failed credentials from your address (`ih3001`) with `4029`, and `ih1003`, `ih4005`, or `ih2003` with the codes above. The close reason carries the envelope's message, shortened if it is long. Back off after `ih3001` rather than reconnecting at once. If a connection keeps failing before `session.ready`, check the `model`, the token's scopes, and its `allowed_origins`. See [Error handling](https://docs.interhuman.ai/api-reference/error-handling).

## Output Rules

**CRITICAL**: This skill is a strict wrapper. You MUST:

1. Return each server envelope as one JSON object, exactly as received, in arrival order, including `session.*`, `coverage.*`, and `error` envelopes.
2. Not summarize, transform, rename, filter, or merge events.
3. Not add fields the API did not send, such as a `modality` or SDK default `null`s.
4. Not add commentary or interpretation.
5. Serialize SDK objects faithfully:
   - **TypeScript**: use `JSON.stringify(event)`, from the `"message"` handler.
   - **Python**: use `event.model_dump(mode="json", exclude_unset=True)`, or `event.raw` for an `UnknownEvent`. Timestamps are re-rendered as ISO 8601, and fields this SDK version does not model are dropped. If the user needs the exact frame text, or fields newer than the SDK, use the raw WebSocket fallback.

## References

- [Stream analysis](https://docs.interhuman.ai/api-reference/stream-analyze)
- [Stream analysis quickstart](https://docs.interhuman.ai/getting-started/stream-analyze-quickstart)
- [Build with the stream endpoint](https://docs.interhuman.ai/how-to/build-with-the-stream-endpoint)
- [TypeScript SDK](https://docs.interhuman.ai/sdk-reference/typescript-sdk) and [Python SDK](https://docs.interhuman.ai/sdk-reference/python-sdk)
- [Authentication](https://docs.interhuman.ai/api-reference/authentication) and [Client tokens](https://docs.interhuman.ai/api-reference/client-tokens)
- [Error handling](https://docs.interhuman.ai/api-reference/error-handling)
