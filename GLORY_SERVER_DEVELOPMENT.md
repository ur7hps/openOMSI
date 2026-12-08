# GLORY OMSI — Server Development

A server-focused development fork of [openOMSI](https://github.com/openOMSI-org/openOMSI).
The goal is to extend the dedicated-server runtime while keeping the unmodified OpenOMSI
client compatible wherever the existing protocol permits it.

## Upstream baseline

- Upstream: https://github.com/openOMSI-org/openOMSI
- Development baseline: upstream `main`
- Baseline commit: `46c72671646c97af9e57d2753406ab72efbfed0f`
- Reference release used by the existing GLORY deployment: `v0.3.59`
- License: AGPL-3.0-only; retain upstream copyright notices and comply with the license
  when distributing modified server binaries or making them available over a network.

The fork intentionally follows the newer upstream development line rather than pinning
its working branch to `v0.3.59`. The release tag remains a comparison point for regression
and compatibility checks. The upstream development line was 957 commits ahead of that
release when this baseline was selected.

## Project boundaries

- This repository is separate from GLORY Command Center.
- The initial target is the dedicated server, started with `openomsi --server server.cfg`.
- Do not deploy experimental builds to the production GLORY servers.
- Keep the client protocol unchanged unless a documented compatibility analysis proves
  that a server-only implementation is impossible.
- Keep the upstream source tree and attribution intact. The game and dedicated-server
  runtime share crates; removing client code before mapping those dependencies would
  break builds and is not part of the initial work.
- Use `main` as the only working branch.

## Voice research: clean spatial announcements

### Existing upstream components

- `crates/omsi-net/src/voice_net.rs`: authenticated session voice datagrams and host relay.
- `crates/omsi-voice/src/codec.rs`: Opus encoder/decoder, 48 kHz mono, 20 ms frames.
- `crates/omsi-voice/src/engine.rs` and `jitter.rs`: voice decoding, jitter buffering and
  loss recovery.
- `crates/omsi-app/src/voice_chat.rs`: client-side voice playback, proximity attenuation,
  spatial placement and the muffling applied when a bus body separates speaker and listener.
- `crates/omsi-app/src/server.rs`: dedicated-server setup and runtime.

### Important findings

1. The protocol already has two channels: `NEARBY` (spatial voice) and `RADIO` (session-wide
   radio voice). The nearby channel is the intended route for a natural, non-radio voice.
2. The dedicated server is headless and has no audio device. Its current voice path is a
   relay for authenticated player-originated frames; it does not generate or decode speech.
3. The host checks a voice datagram against the authenticated peer that sent it. A server
   announcement must therefore be an explicit server-originated source, not a forged
   player packet.
4. Nearby routing requires a source position. On the receiving client, the nearby voice
   playback also looks up the speaker's position from the session's known peers. A
   dedicated-server voice source needs a compatible, client-visible spatial identity.
5. The client must have multiplayer voice chat enabled. A server-only change cannot force
   the client to enable its local voice playback setting.

### Proposed implementation sequence

1. Trace how the latest upstream dedicated server creates its LAN host session, identifies
   the host, builds player poses and dispatches outgoing session datagrams.
2. Build a minimal server-originated nearby-voice proof of concept without changing the
   client protocol. Verify that an unmodified client accepts and spatially renders it.
3. If the existing peer/pose model cannot represent a server announcement source, document
   the exact protocol/client limitation before considering any alternative. Do not silently
   fall back to radio or claim that pure server-side spatial audio is solved.
4. Reuse the existing Opus encoder and packet shape. Generate TTS PCM ahead of playback,
   then queue complete 20 ms frames and pace them independently of TTS generation.
5. Test loss, jitter, reconnects, simultaneous speakers, voice-disabled clients and multiple
   listeners. Confirm that the announcement has no radio filter or radio start/end cue.
6. Only after a successful test, add server configuration and a join-announcement trigger.

### Anti-stutter requirements

- Never run Piper synthesis in the network receive/send loop.
- Synthesize the complete announcement before playback (including the player's sanitized
  display name).
- Feed a bounded PCM/frame queue from a dedicated worker.
- Encode and send at the codec's expected 48 kHz / 20 ms cadence.
- Handle underruns, cancellation on disconnect, duplicate joins and per-player rate limits.
- Do not log or persist voice audio.

## Initial validation checklist

- [ ] Build the upstream dedicated server from this fork.
- [ ] Verify the server binary starts with an existing GLORY `server.cfg` on a separate test
      instance.
- [ ] Capture a baseline test with an unmodified client and voice chat enabled.
- [ ] Prove that a server-originated `NEARBY` stream is accepted and positioned correctly.
- [ ] Confirm clean playback without radio DSP, click cues or stutter.
- [ ] Run multiple-client tests before considering production deployment.
