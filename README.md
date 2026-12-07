# SENTINEL — LLM Security Gateway

A distinct hackathon MVP for inspecting prompts and LLM interaction surfaces before content is forwarded to a model. Built with Next.js, React and TypeScript.

## What is included

- **Multi-surface inspection:** user input, retrieved/RAG context, tool requests and model output.
- **Explainable rule engine:** detects instruction overrides, prompt extraction, jailbreak language, indirect injection, secret-transfer requests, role escalation, suspicious tool execution, credential-like output and selected PII patterns.
- **Risk scoring:** severity-weighted 0–100 score with CLEAR / GUARDED / ELEVATED / CRITICAL bands.
- **Policy outcomes:** ALLOW, REVIEW, BLOCK and REDACT. PII-like email/phone/payment patterns can be masked in the forwarding preview.
- **Output protection:** blocks configured credential patterns and private-key markers; supports a demo canary marker.
- **Event stream:** stores metadata-only inspection records in browser localStorage. Raw prompt text is not added to the event history.
- **Policy controls UI:** demonstrates a local policy profile and browser-persisted switches. Important: in this MVP the switches are UI preferences; they do not dynamically change server-side rules yet.
- **Adversarial test lab:** six synthetic sample cases for manual evaluation.

## Run locally

Requirements: Node.js 20.9+.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build

```bash
npm run typecheck
npm run build
```

## Architecture

```text
Browser UI
  ├── Overview / Policy controls / Event stream / Test lab
  └── Prompt Inspector
        │ POST /api/inspect
        ▼
     Inspection API
        ▼
     Rule engine (src/lib/engine.ts)
        ├── surface-specific pattern checks
        ├── severity-weighted risk score
        ├── policy verdict
        └── PII redaction preview

Browser localStorage
  └── metadata-only event history + UI policy preferences
```

## Important limitations

This is a deterministic, pattern-based MVP, not a semantic AI classifier. It can miss novel or obfuscated attacks and can flag benign text. A clean result is not proof of safety. The UI demonstrates gateway decisions, but it does not yet proxy requests to a real LLM provider or enforce tool permissions in an external application. The event stream is browser-local and is not shared across users or server instances. Policy toggles are presentation preferences in this version and do not alter the API rule set.

For production, add provider adapters, server-side authentication, a shared persistent database, centrally enforced policy configuration, tenant isolation, rate limiting, structured output validation, and a human approval workflow for sensitive tool calls.

## Safe evaluation

Use synthetic prompts only. Review false positives and false negatives before presenting benchmark claims. Do not enter real credentials or personal data into the demo.
