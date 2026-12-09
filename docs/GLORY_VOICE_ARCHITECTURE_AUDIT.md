# GLORY OMSI — Voice Architecture Audit

Status: source-level audit of the current `main` branch. No runtime test or build has been performed yet.

## Confirmed upstream behavior

### The server already has a host-originated voice send path

- `LanSession::new` assigns the host session identity `my_id = 1`.
- `LanSession::voice_send(channel, end, seq, payload)` is public and supports both roles.
- For `Role::Host`, it encodes a normal voice datagram using the host's own session identity and calls the host relay directly. It does not pretend that a remote player sent the packet or pass through `checked_peer`.
- Therefore, the first prototype should use this existing host API, not forge a player datagram or bypass authentication.

Relevant source: `crates/omsi-net/src/voice_net.rs`.

### Nearby voice has a real source-position requirement

- Every session tick calls `voice_tick(mine)`; this updates the session's own voice position from the host's current `Pose`.
- `place_of` returns a position only when the pose has a walker or a vehicle. A headless dedicated server with neither has no nearby source position.
- Host relay recipient selection requires a known source position for `NEARBY`. With no source position, the nearby channel reaches nobody.
- The host relay also sends voice only to peers that have asked for voice policy and have a pose.

Relevant source: `crates/omsi-net/src/lib.rs` and `crates/omsi-net/src/voice_net.rs`.

### The unmodified client also resolves the speaker's position

- The client voice loop takes incoming `VoiceIn` frames and feeds them into the existing `omsi_voice` engine.
- For nearby playback, it resolves the speaker through `LanSession::peers()` and the peer's pose. If no position can be resolved, the nearby voice gets zero gain.
- The radio channel is session-wide and does not need a spatial source position, but it is deliberately processed through `RadioVoice` (the narrow-band radio effect). It is not an acceptable substitute for a natural nearby announcement.

Relevant source: `crates/omsi-app/src/voice_chat.rs` and `crates/omsi-voice/src/dsp.rs`.

### The existing Opus encoder can be reused

- `omsi_voice::codec::Encoder::new()` creates the same 48 kHz mono voice encoder used by the project.
- `Encoder::encode` accepts exactly 960 float samples per frame (20 ms) and returns an encoded packet.
- The maximum encoded packet is bounded by the voice transport's 400-byte payload limit.
- The app already depends on `omsi-voice`; the dedicated-server path can reuse the codec without opening a microphone or audio output device.

Relevant source: `crates/omsi-voice/src/codec.rs` and `crates/omsi-app/Cargo.toml`.

## Consequences for the GLORY implementation

1. Keep the existing authenticated host send path: generate PCM, encode it with the existing Opus encoder, and call `LanSession::voice_send` from the host runtime.
2. Do not run Piper synthesis in the network tick. Synthesize an announcement on a worker, then pass complete PCM frames through a bounded queue to a sender paced at 20 ms.
3. A global radio announcement is technically the easiest proof of transport, but it has the existing radio sound processing and does not meet the intended natural nearby-voice result.
4. For natural nearby voice without client changes, the host needs a client-visible speaker pose with a valid position. The next audit step is to trace exactly how the dedicated server publishes its own host pose and whether a configurable/static dispatcher position can be represented using the existing pose and INFO flow.
5. Before implementing a server source, add tests for host-originated frames, listener opt-in, missing source position, and the selected speaker position. Then verify playback with an unmodified client.

## Not yet verified

- No Windows or Linux build has been run from this fork.
- No live client has been used to test a host-originated voice frame.
- No Piper dependency, executable, model, or configuration has been added.
- No server announcement queue or dispatcher trigger has been implemented.

The findings above are based on reading the current source on `main`; they are not a claim that the end-to-end announcement feature already works.

## Additional audit: the existing synchronized-sound mechanism

The repository does have a second sound-related transport, but it is not an audio stream:

- `omsi_net::sounds::Event` contains an AI vehicle ID, bus path, trigger name, optional replacement file path, and sound-curve values. It does not contain PCM, WAV bytes, or an encoded audio payload.
- `LanGame::publish_vehicle_sounds` captures trigger events produced by a vehicle's own scripts and publishes those events.
- On the receiving client, `sound_sync::apply_player` / `apply_ai_sounds` applies the event to the matching remote vehicle. The view then runs the vehicle's existing `SoundSet`.
- A `(T.F.)` file override is resolved locally relative to that vehicle's sound-config directory by `SoundSet::play_file_trigger`. The file itself is not transferred by this event.
- The sound set must already contain an entry listening to the named trigger. The client must also have access to the corresponding local sound file. This mechanism therefore cannot, by itself, deliver an arbitrary Piper recording to every stock client.

Relevant sources: `crates/omsi-net/src/sounds.rs`, `crates/omsi-lan/src/game/sound_sync.rs`, and `crates/omsi-audio/src/soundset.rs`.

## Updated conclusion

The sound-event transport is not a generic server-to-client audio transport, so it is not a safe basis for a universal welcome announcement. Reusing it would require a known vehicle sound trigger and a sound asset already available to each client; it would also play as that vehicle's configured sound, with its normal spatial/audio behavior.

The voice transport remains the only existing generic path for synthesized speech. Its stock-client behavior is decisive: Nearby is spatial and requires a speaker position; Radio is session-wide but applies the radio DSP. A server-side synthetic walker pose may provide a Nearby source position through the existing pose field, but that only makes the announcement spatially audible within the configured range; it does not make it session-wide. This candidate still needs an end-to-end test with an unchanged client before implementation is claimed.

No program code has been changed as part of this additional audit.
