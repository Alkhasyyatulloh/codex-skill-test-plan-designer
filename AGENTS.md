# Test Plan Designer for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Design a risk-based test plan for a feature: what to test, at which level, and what to deliberately skip.

Use it when: A feature is shipping and testing is either everything or nothing.

It produces: A test plan: risk map, cases by level (unit, integration, end-to-end), edge cases, and an explicit skip list with reasons.

## Agent instructions

When a request matches this skill, follow the Test Plan Designer for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Feature description and acceptance criteria
- Tech stack and existing test setup
- Deadline and team size
- Known risky areas or past bugs

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Map the risks

List what breaks worst: money, data, security, then convenience; rank by impact and likelihood.

### 2. Assign levels

Pure logic to unit tests, contracts to integration, only critical journeys to end-to-end.

### 3. Write the cases

For each risk: happy path, boundary values, failure modes, and permission checks.

### 4. Plan test data

What data each case needs and how it is created and cleaned up.

### 5. Name the skips

What will not be tested and why, so the gap is a decision, not an accident.

### 6. Define done

Pass criteria, flaky-test policy, and who signs off.

## Output format

A test plan: risk map, cases by level (unit, integration, end-to-end), edge cases, and an explicit skip list with reasons.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A test plan: risk map, cases by level (unit, integration, end-to-end), edge cases, and an explicit skip list with reasons.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Do not claim coverage numbers you have not measured.
- Tests must not use real personal data or production secrets.
- Flag security-sensitive areas for specialist review rather than improvising.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
