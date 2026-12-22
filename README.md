# Test Plan Designer for ChatGPT/Codex

Design a risk-based test plan for a feature: what to test, at which level, and what to deliberately skip.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## When to use

A feature is shipping and testing is either everything or nothing.

## What it produces

A test plan: risk map, cases by level (unit, integration, end-to-end), edge cases, and an explicit skip list with reasons.

## How to install / use

To use it: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Example

Prompt:

> Checkout discount feature.

Output (shortened):

> Risk map around money rounding, boundary cases, skip list for cosmetic UI.

See `examples.md` for three full worked examples.

## Guardrails

- Do not claim coverage numbers you have not measured.
- Tests must not use real personal data or production secrets.
- Flag security-sensitive areas for specialist review rather than improvising.

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
