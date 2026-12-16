# Huddle: interview prep

> Built up milestone by milestone, finished in M9. Numbers: only from `bench/results/`.
> Anything not yet measured says **not measured yet**.

## Why I built this

I wanted to understand how real-time apps like WhatsApp deliver messages instantly *and*
reliably (never lost, never duplicated, in order, even across reconnects), and how two browsers set
up a direct video call through NATs and firewalls. Huddle is a full social platform built around
those two problems.

## 30-second pitch (draft, M0)

"Huddle is a MERN social platform (profiles, friends, feed, stories) with real-time chat over
Socket.IO and peer-to-peer video calls over WebRTC. The interesting parts are the delivery
guarantees: messages are stored before they're delivered, with client-generated IDs and per-chat
sequence numbers so nothing is lost or shown twice. Also scaling sockets across instances with a
Redis adapter, and load-testing delivery latency." *(Numbers: not measured yet.)*

## 2-minute and 10-minute explanations

To be written as features land (M5–M9).

## 2-minute demo script

To be written in M8 (two browsers: chat with typing and read receipts, then a video call).

## "Design WhatsApp" / "Design a chat system" using this project

To be written in M7–M9.

## Top questions

Collected per milestone in `milestones/MX-summary.md`; the best 50 are gathered here in M9.

## Resume bullets (measured numbers only)

| Claim | Number | Source |
|---|---|---|
| REST endpoints | not measured yet | router script (M7) |
| Concurrent socket connections, p95 delivery latency | not measured yet | `bench/results/` (M7) |
| Call setup time (median / p95) | not measured yet | Playwright runs (M6/M7) |
| Image payload reduction | not measured yet | image benchmark (M7) |
