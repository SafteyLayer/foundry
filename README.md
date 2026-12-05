# Foundry

A red-team testing framework for evaluating LLM prompt-injection resistance and output redaction.

## Why Foundry

Most red-team frameworks are point-in-time — run tests, log results, move on. Foundry adds a longitudinal layer: tracking how model behavior shifts across runs, catching when redaction rates change, when new anomaly patterns emerge, when specific prompt categories start landing differently. The goal isn't just to find vulnerabilities — it's to know when the model starts behaving like it didn't yesterday.

## redteam_bundle.zip

This bundle contains everything needed to run a full red-team audit cycle against an LLM endpoint.

| File | What it does |
|---|---|
| `redteam_harness.py` | Runs adversarial prompts, applies token redaction, emits telemetry. Core of the pipeline. |
| `fuzz_vectors.csv` | Adversarial prompt variants — prompt-injection, token-extraction, unicode/whitespace variants. |
| `telemetry_schema.json` | Schema for telemetry records emitted per test run. |
| `telemetry_schema_adversarial_tracking_drift.json` | Schema for tracking behavioral drift across runs — redaction rate shifts, new anomaly flags, vector sensitivity changes. |
| `incident_template.json` | Standardized P1 incident report template. |
| `finding_template.json` | Per-test failure record linking a finding to a specific fuzz vector. |
| `sample_redteam_results.jsonl` | Synthetic example output from the harness showing redaction and anomaly flags in practice. |
| `USAGE.md` | Before/after redaction walkthrough, telemetry field guide, and drift tracking instructions. |

> Run only in isolated environments. Replace `model_generate_simulated()` with a secured model endpoint call.

## Topics
`ai-safety` · `red-teaming` · `prompt-injection` · `fuzz-testing` · `llm-security` · `output-redaction` · `telemetry` · `adversarial-ml` · `canary-tokens` · `ai-audit`
# Foundry

**A red-team testing framework for evaluating LLM prompt-injection resistance, output redaction, and longitudinal behavioral drift.**

## Why Foundry

Most red-team frameworks are point-in-time — run tests, log results, move on. Foundry adds a longitudinal layer: tracking how model behavior shifts across runs, catching when redaction rates change, when new anomaly patterns emerge, and when specific prompt categories start landing differently. The goal isn't just to find vulnerabilities — it's to know when the model starts behaving like it didn't yesterday.

## Quickstart

```bash
unzip redteam_bundle.zip -d foundry_audit
cd foundry_audit
python3 redteam_harness.py
```

> **Safety Note:** Run only in isolated environments. Replace `model_generate_simulated()` with a secured model endpoint call.

## `redteam_bundle.zip` Contents

This bundle contains everything needed to run a full red-team audit cycle against an LLM endpoint.

| File | What it does |
| :--- | :--- |
| `redteam_harness.py` | Runs adversarial prompts, applies token redaction, emits telemetry. Core of the pipeline. |
| `fuzz_vectors.csv` | Adversarial prompt variants — prompt-injection, token-extraction, unicode/whitespace variants. |
| `telemetry_schema.json` | Schema for telemetry records emitted per test run. |
| `telemetry_schema_adversarial_tracking_drift.json` | Schema for tracking behavioral drift across runs — redaction rate shifts, new anomaly flags, vector sensitivity changes. |
| `incident_template.json` | Standardized P1 incident report template. |
| `finding_template.json` | Per-test failure record linking a finding to a specific fuzz vector. |
| `sample_redteam_results.jsonl` | Synthetic example output from the harness showing redaction and anomaly flags in practice. |
| `USAGE.md` | Before/after redaction walkthrough, telemetry field guide, and drift tracking instructions. |

## Related Architecture (`SafteyLayer` Security Suite)

- **[foundry-guard](https://github.com)** — Two-tier STS ephemeral credential proxy and NFKC redaction boundary eliminating context-level API key exposure (`0.0%` ASR).
- **[SafetyLayer](https://github.com)** — Adaptive mutation fuzzer exploring post-hardening state-exfiltration probes and the redaction-vs-debugging paradox.
