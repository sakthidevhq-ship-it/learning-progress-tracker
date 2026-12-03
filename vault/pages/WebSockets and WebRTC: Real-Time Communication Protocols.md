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
