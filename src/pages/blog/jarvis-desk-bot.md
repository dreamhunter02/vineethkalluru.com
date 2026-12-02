---
layout: ../../layouts/Post.astro
title: "JARVIS on My Desk: What Breaks When You Give an AI Agent a Voice and a Body"
summary: "Turning an ESP32 desk robot into a local-speech voice front end for Hermes sounded like weekend plumbing. Here are the latency traps, silent tool failures, and firmware quirks I had to fix to make it feel alive."
date: 2026-10-17
image: /media/demo-poster.jpg
---

I wanted a voice agent on my desk that actually *does* things—checks my tasks, searches the web, hands multi-hour work to background agents, and speaks up when it needs a decision.

Going in, I assumed it would mostly be weekend plumbing: wire a microphone to speech recognition, pass the transcript to an agent, and speak the reply. It took about ten minutes of actually talking to the robot to realize that **voice breaks almost every assumption you carry over from text chat.**

<video src="/media/jarvis-demo.mp4" poster="/media/demo-poster.jpg" controls playsinline preload="metadata"></video>

**JARVIS Desk Bot** turns an ESP-VoCat—a tiny ESP32-S3 desk robot—into a live voice front end for [Hermes](https://github.com/NousResearch/hermes-agent). Say "Jarvis," ask for something, and it talks back, narrates its progress, and keeps working in the background. Everything is open source under MIT at [github.com/dreamhunter02/jarvis-desk-bot](https://github.com/dreamhunter02/jarvis-desk-bot).

## The architecture (and the fully-local dead end)

The pipeline splits cleanly across three layers: on-device wake word and hardware feedback on the robot, local speech processing on a DGX Spark, and agent orchestration through Hermes.

![JARVIS Desk Bot Architecture: ESP-VoCat desk robot with on-device ESP-SR wake word streams audio to a DGX Spark running xiaozhi-server with Parakeet ASR and Kokoro TTS, connected to the Hermes Agent with spoken progress and voice approvals, plus detached Helpers and Goal Agents for async work](/media/jarvis-desk-bot/jarvis-architecture.jpg)

- **Desk robot:** An **ESP-VoCat** running on-device wake-word detection (ESP-SR) and patched ESP-Brookesia firmware.
- **Speech, 100% local:** `xiaozhi-server` running on a **DGX Spark**, with **Parakeet** for speech-to-text and **Kokoro** for text-to-speech.
- **Agent brain:** **Hermes**, wired to OpenAI-compatible endpoints—currently **Nemotron 3.5 Super** as the primary model, **DeepSeek V4.1 Flash** for fallback and long-running goal agents, and **MiMo V2.6 Flash** for fast helper tasks.

Right now the speech pipeline is completely local, while the agent's model is still hosted. I *did* try running a fully local agent—**GLM 5.3 Flash** split across two DGX Sparks. Casual conversation worked great, but as soon as real tool use kicked in, tool calls came back as raw plain text instead of structured calls and multi-step jobs got stuck in loops. A fast local model with rock-solid tool-calling discipline is the single missing piece I want to crack next.

## What actually broke along the way

### 1. Voice runs on a completely different clock than text

In a terminal or chat UI, nobody blinks if an agent thinks silently for 30 seconds. Over a speaker, **five seconds of silence feels broken.**

- **Turning tool events into narration:** Hermes emits an event every time it invokes a tool. I wired those events directly into short spoken status lines (*"Checking your tasks."*, *"Searching the web."*) plus a periodic *"Still working on it."* on long steps, while switching the robot's eyes into animated spirals so you can *see* it thinking.
- **Streaming the first sentence:** `xiaozhi-server` originally split replies on Chinese punctuation, which meant English responses buffered into long, awkward blocks before playback started. Patching the splitter for English sentence boundaries lets Kokoro start speaking the first sentence while the LLM is still generating the second.
- **Filtering language drift:** Some models occasionally slipped a stray Chinese character into an English reply, which tripped up the TTS voice. A lightweight character filter before speech synthesis cleaned it right up.

### 2. Models love announcing an action instead of taking it

With reasoning disabled for speed, models developed a maddening habit: they would reply *"Let me search for that"* and immediately end the turn **without calling any tool**. The robot heard the turn finish, played the chime, and happily went back to listening—as if it had answered the question.

Turning on low-effort reasoning paired with Hermes's tool-use enforcement fixed the bluffing while keeping latency tolerable: a casual voice reply now lands in about **2 seconds**, and a live web search returns in roughly **9 seconds**.

### 3. Keeping a desk robot awake, non-blocking, and safe

Once the basic loop worked, three physical-world edge cases showed up immediately:

- **Blocking voice turns:** A voice turn *has* to finish quickly, otherwise the robot is locked while a long task runs. I split background work into two detached tiers: **helpers** for quick jobs (up to ~10 minutes) and **goal agents**—Hermes kanban cards that run for hours in isolated sessions and speak up out loud when they finish or get blocked.
- **Falling asleep mid-thought:** Stock firmware put the robot to sleep 10 seconds after I stopped speaking, even while Hermes was actively mid-task. A small firmware patch keeps the session awake until I explicitly say *"bye."*
- **Voice approval for risky commands:** When Hermes's safety guard holds a shell command for human confirmation, the robot now reads the request out loud, listens for your *"yes"* or *"no,"* and routes the decision straight back to Hermes so the task continues seamlessly.

## What it does today

- **Clear turn cues:** Wake and end chimes plus animated eye states so you always know when it's listening, thinking, or done.
- **Live spoken progress** while tools run in the background.
- **Google Tasks and reminders** managed completely hands-free.
- **Detached helpers and goal agents** that work asynchronously and report back by voice.
- **Spoken human-in-the-loop approval** before executing risky shell commands.
- **Multi-turn persistence** that stays in conversation until you say *"bye."*

## What's next: breaking the half-duplex ceiling

Today's pipeline is strictly half-duplex: **speech recognition → agent → text-to-speech**. It works reliably, but it hits a hard ceiling on latency and natural turn-taking.

Modern voice experiences like ChatGPT's voice mode feel qualitatively different because they are **full-duplex**—listening and speaking at the same time so you can interrupt naturally. That's where I'm taking this next: a full-duplex speech-to-speech model in front for instant conversational flow, backed by a real Hermes agent that can invoke tools and, eventually, drive a computer.

If you've wrestled with full-duplex speech models, on-device echo cancellation and barge-in, or low-latency ESP32 audio pipelines, I'd love to compare notes: [@vineethkalluru](https://x.com/vineethkalluru).

*I work at NVIDIA; this is an independent personal project.*
