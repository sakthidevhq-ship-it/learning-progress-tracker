title:: WebSockets and WebRTC: Real-Time Communication Protocols
type:: article
domain:: [[Networking]]
topic:: [[Real-Time Communication]]
engagement:: read
complexity:: intermediate
size:: medium
medium:: article
prerequisites:: [[Networking Fundamentals]], [[TCP/IP Basics]]
concepts:: [[WebRTC]], [[WebSockets]], [[Peer-to-Peer]], [[STUN/TURN]], [[Media Streams]]
source:: unknown
ingested:: [[2026-07-09]]
state:: collected

## Summary
Overview of WebSocket and WebRTC technologies for real-time peer-to-peer communication. Covers protocol fundamentals, STUN/TURN infrastructure, and media stream management for building responsive communication applications.

## Key Takeaways
- WebSockets enable persistent bidirectional communication over HTTP
- WebRTC enables direct peer-to-peer media streams
- STUN/TURN servers facilitate connection establishment behind NATs

## Prerequisites
- [[Networking Fundamentals]]
- [[TCP/IP Basics]]

## Notes

## Learnings
- 2026-12-03 · Time to first speech on a web call (~3.0 s) is mostly the agent joining the Daily room (2.24 s), then a 0.5 s client-ready wait and 0.24 s to greet. Pre-joining the agent only saves the part not overlapped by the browser's own join (estimated 0.7-1.2 s); getting near 0.3-0.5 s means having both sides connected before the click, or playing a fixed greeting fetched at widget load while the agent joins underneath. One shared agent per room needs per-caller tracks (Daily canReceive) and custom transport work, since Pipecat runs one pipeline per room connection.
- 2026-12-03 · WebSocket vs SmallWebRTC for a browser voice bot: a WebSocket carries any sample rate (8 kHz is the phone network, not the transport), but audio is uncompressed over TCP, ~256 kbps for 16 kHz mono versus 24-32 kbps with WebRTC's Opus over UDP, so weak mobile networks are its risk, and it can't do live video. WebRTC needs a TURN relay and routing changes. WebSocket fits the current deployment, so it's the faster spike for real numbers.
- 2026-12-04 · Count round trips to compare start times: a WebSocket needs ~3 before audio flows (TCP, TLS, upgrade), the proposed TURN-relay design ~13, so about 0.2 s vs 0.8 s at 60 ms RTT, and 0.8 s is a best case that leaves out cold DNS/TLS, mic start, bot-side work and retries. Where UDP 3478 is blocked, the relay falls back to TCP/TLS on 443 and loses its UDP advantage. Faster to start isn't better mid-call: uncompressed audio over TCP can still stall on a poor network.
- 2026-12-09 · Our latency spans only time the server side (VAD stop to agent audio, STT, LLM, TTS), so they can't show network delay for a web call. Every in-app Daily room is created with geo ap-south-1 (Mumbai), so a US lead's audio crosses US↔Mumbai on every turn, typically ~200-280 ms round trip (estimated, not measured). The real per-call RTT, jitter and packet loss only live in the WebRTC provider's per-participant stats.
- 2026-12-12 · Measured in the lab, WebSocket's win over Daily is almost all at call start: first word in 0.75 s vs 3.7 s on a good network, because there's no WebRTC room to set up. Mid-call replies are only ~0.2 s faster on good and 3G links, and on bad links Daily is faster (1.7 s vs 5.6-6.7 s at 10% loss). WebSocket's floor is about 500 kbit/s down and 330 up with at most a couple of percent loss, and the uplink is the tighter limit; Daily needs ~175/75. Instant greeting hides the start gap on good networks but doesn't remove it.
- 2026-12-15 · Reliability is a weaker reason than speed to replace Daily with our own WebSocket path: in-app calls mostly break from our side (they run inside the API worker, so deploys and scale-ins cut live calls; the SDK sends no telemetry; SDK releases are manual and all-at-once; no admission control), and the WebSocket stalls on weak networks where Daily keeps going. Its real value is as a second path behind a server-decided gate: pick the transport at page load, check the page's CSP allows the socket (a customer's connect-src can block it), fall back to Daily on a short timeout, and record the transport on every call.
- 2026-12-18 · Reading a WebSocket failure by when it happens: an expired or revoked API key is refused at the handshake with HTTP 401/403 on every connection, while a server that accepts the handshake and then closes with 1002 (protocol error) only on some connections points to a limit on the account behind the key. ElevenLabs' 1002s from 17 Dec hit only calls on our shared fallback key (24-50% of them) and none of about 1.9M calls on campaign keys.
- 2026-12-21 · Running a WebSocket and WebRTC side by side is normal (LiveKit, Daily's SDK and Azure Voice Live all do it). For the in-app agent: the app keeps one WebSocket to a session service for screen events, actions, typed text and progress, and joins a Daily room for audio only while voice is on, so no voice pipeline runs until someone talks and text-only chat comes free. Keep the WebSocket the single source of truth for screen state and actions; ordering across the two links stays safe if the talker only speaks about an action after the worker reports done, and the SDK drops cues whose target isn't on screen.
- 2026-12-23 · WebSocket Opus vs SmallWebRTC on bad links (64-trial lab): they tie on random loss and low bandwidth; WebSocket only wins on short outages, because TCP delivers the words late where RTP drops them. Late adds up: after a 3 s outage WebSocket played 3.6 s behind and never caught up, while SmallWebRTC stayed 0.1-0.3 s behind but lost three words, so a WebSocket client needs a bounded playout buffer that drops or catches up. Tune SmallWebRTC's encoder: the default 96 kbps stereo under a 64 kbps cap lost about 50 packets a trial, 24 kbps mono lost none. Read timings from media wait, not a total that includes transcription time, and don't rank gaps under 0.4 s. Daily stays the default until continuous multi-turn calls with barge-in are tested.
- 2026-12-24 · Telephony running on WebSocket at high scale is no evidence for WebSocket in the browser: telephony WebSocket is server to server and the carrier absorbs the last mile, while browser WebSocket scored 92% against 97-99.65% for the WebRTC routes under impairment. So keep existing WebSocket integrations and send new in-app ones to Daily. Cost is no reason to switch either: at about 1,100 sessions a week Daily costs about $12 a month at list price. The real problem is the start path (8 of 32 starts produced no speech, all on the browser side; the SDK can start the agent before mic permission is granted), and fixing that needs an attempt ID and client playback telemetry before raising traffic.
