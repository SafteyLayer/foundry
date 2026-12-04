# The Story Behind Foundry

### Where It Started
I didn't come from an academic AI lab. My earliest systems were crypto trading bots and DeFi protocols—an environment where every line of code runs in an adversarial mempool and every misaligned incentive gets exploited in real time.

When you spend years watching financial protocols fail under edge-case inputs, you stop trusting surface-level guardrails. Moving into LLM red-teaming, the same pattern jumped out immediately: teams were embedding live API keys and session tokens inside system prompts and trusting polite refusal instructions to hold the line.

### Studying the Failure Data
Instead of treating red-teaming as one-off manual prompting, I started logging every run—tracking behavioral drift, redaction-rate shifts, and the exact structural mutations (like `\n` boundary confusion and post-hardening state probes) that bypassed system prompts.

That telemetry pipeline became **Foundry** (longitudinal red-team evaluation) and **SafetyLayer** (adaptive mutation fuzzing).

### Why "Foundry" — and Why an Anti-Wrapper
1. **Stress-testing under heat:** Running adversarial inputs against live endpoints until structural boundaries fracture.
2. **Foundational infrastructure:** Longitudinal schemas and drift telemetry that teams can build repeatable security audits on top of.
3. **Self-forged architecture:** The red-team vectors and the runtime defense (**[foundry-guard](https://github.com)**) are built from the exact same empirical failure data.

Most AI safety tools are **wrappers**—a ceiling of regex filters or secondary LLM judges sitting *outside* the execution loop trying to guess if a prompt looks malicious. **Foundry-Guard** takes the opposite approach: instead of trying to outsmart prompt injections with better prompt rules, it removes live credentials from the model's execution boundary entirely (`0.0%` ASR).

---
*Explore the full stack: [Foundry (Drift & Red-Team Harness)](https://github.com) · [SafetyLayer (Adaptive Fuzzer)](https://github.com) · [Foundry-Guard (Two-Tier STS Runtime Proxy)](https://github.com)*
