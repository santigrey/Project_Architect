# Self-Hosted Voice AI Agent on Edge Hardware

## Overview

This project implements a fully local, voice-driven AI agent controlling a physical robot (Anki Vector) using the open-source **Wire-Pod (Vector Escape Pod)** platform.

The system replaces vendor-hosted cloud dependencies with a **self-managed AI stack** running on local servers. The agent supports wake-word detection, real-time speech recognition, LLM-based dialogue, and intent-driven physical actions, all operating continuously as a background service.

This project was built to explore **edge AI**, **always-on services**, and **LLM integration with physical systems**.

---

## System Architecture

**Voice Input → AI Reasoning → Physical Action**

1. Robot microphone streams audio
2. Local speech-to-text engine performs transcription
3. LLM processes intent and generates responses
4. Wire-Pod maps responses to robotic behaviors or scripts
5. Service runs persistently via `systemd`

The entire pipeline operates locally, without reliance on vendor cloud services.

---

## Key Technical Challenges Solved

### Persistent Service Design
- Converted an interactive AI service into a resilient, always-on Linux daemon using `systemd`
- Implemented restart handling, logging, and health validation

### Edge AI Constraints
- Evaluated Whisper vs. VOSK for CPU-only inference
- Tuned model selection for accuracy, memory usage, and latency on non-GPU hardware

### Networking & Device Discovery
- Debugged mDNS / Avahi discovery failures
- Resolved IPv4 / IPv6 conflicts and port binding collisions
- Diagnosed service interference from existing web servers (Apache / Snap services)

### Browser & Bluetooth Limitations
- Identified Chrome Web Bluetooth limitations across macOS and Linux
- Adjusted pairing and provisioning workflow to avoid browser-level blockers

### State & Credential Migration
- Migrated Vector authentication material and certificates across hosts
- Avoided device re-pairing failures during infrastructure changes

---

## Technologies Used

- **Speech-to-Text:** Whisper (local inference), VOSK
- **LLM:** OpenAI-compatible API (LLM-agnostic)
- **Platform:** Wire-Pod (Vector Escape Pod)
- **OS / Infra:** Ubuntu Linux, systemd
- **Networking:** mDNS, Avahi, SSH tunnels
- **Hardware:** Edge servers (CPU-only)

---

## Why This Project Matters

This project demonstrates:
- Applied AI beyond chat interfaces
- End-to-end ownership of infrastructure, networking, and inference
- Practical deployment of LLMs into real-world, stateful systems
- Debugging complex failures across hardware, OS, and application layers

It reflects real-world engineering conditions rather than controlled demos.

---

## Status

✅ Fully operational  
🚧 Ongoing enhancements planned (dialog quality, memory, behavior orchestration)

---

## Author

**James**  
Senior Infrastructure Engineer → Applied AI / AI Platform Engineering