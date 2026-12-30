# Rob McElvenny

**Senior Platform & AI Infrastructure Engineer · Founder at [Hyper](https://usehyper.ai)**

I build production Kubernetes, cloud security, and AI agent infrastructure for teams that need deterministic control, strict permission boundaries, and reliable execution—not fragile demos.

### Selected Work (What I Built & Why)
- **[cheenobi/realtime-voice-sdk](https://github.com/cheenobi/realtime-voice-sdk)** *(TypeScript · Bun · SIP / Twilio · Kubernetes · BSL-1.1)* — Off-the-shelf voice wrappers break on real phone calls (sluggish barge-in, colliding audio streams, false cancellations). Built a pluggable STT/LLM/TTS streaming runtime with a deterministic turn-taking engine (`turn-controller`, `interruption-classifier`, `backchannel-manager`, `response-lock`, `tool-confirmation-guard`, `latency-metrics`) and Helm deployment.
- **[usehyper/agent-harness](https://github.com/usehyper/agent-harness)** *(TypeScript)* — Most agent frameworks hide control flow behind bloated abstractions that fail unpredictably in production. Built a minimal, deterministic execution loop with fixed turn budgets, explicit tool registration, swappable model adapters, and read-only workspace QA.
- **[usehyper/grid](https://github.com/usehyper/grid)** *(TypeScript · Bun · Kubernetes · ArgoCD · Helm)* — Built to move multi-channel AI agents (webhooks, chat, email, SMS, vision) from local scripts to production infrastructure, separating observation, reasoning, and execution with full GitOps delivery.
- **[usehyper/core-macos](https://github.com/usehyper/core-macos) & [usehyper/hyper](https://github.com/usehyper/hyper)** *(Swift 6 · AppKit · SwiftUI)* — Autonomous agents still need fast, low-friction human approval gates. Built a native, notch-integrated macOS surface (`CoreIsland` / `CoreIslandKit`) for real-time voice, mission status, and approval workflows right on the desktop.
- **[usehyper/matoken](https://github.com/usehyper/matoken)** *(JavaScript CLI)* — Built to eliminate manual design-system drift between engineering and design: a zero-dependency CLI that converts multi-theme CSS custom properties directly into Figma Tokens Studio JSON.

### Background
- **Hyper, Inc.** — Founder & Lead Engineer ([usehyper.ai](https://usehyper.ai)). AI workflow security reviews, agent permission harnesses, and managed AI infrastructure.
- **Defense Unicorns** — Platform Engineer (2023–2025). Production Kubernetes (RKE2, EKS, AKS), GitOps (ArgoCD, Flux, Helm), and air-gapped cloud security for high-compliance defense environments.
- **OPSWAT** — SRE / DevOps & ML Engineering (2021–2023). Critical-infrastructure cybersecurity, deployment automation, and MLOps.

### Links
[usehyper.ai](https://usehyper.ai) · [LinkedIn](https://www.linkedin.com/in/robertmcelvenny/) · [Wellfound](https://www.wellfound.com/u/cheenobi) · [hello@usehyper.ai](mailto:hello@usehyper.ai)
