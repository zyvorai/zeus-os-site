# Policies

## Purpose

See the platform policies in force, turn each one on or off, and read the violations they are raising right now.

## When to use it

- Check which guardrails are enabled before a change window
- Find out why an action was flagged or blocked
- Disable a policy that does not apply to your estate (needs the right role)

## How to get there

- Route: `/cloudos-policies`
- Related: `/admission-control`, `/opa`, `/compliance`

## Operate from the console (UX)

1. Open `/cloudos-policies`. The header shows how many policies exist, how many are enabled and how many are critical.
2. If any are firing, **Live policy violations** lists them at the top; use the link on a violation to jump to the affected page.
3. Each policy card shows its name and severity. Use **Enabled / Disabled** to toggle it; the card updates when the server confirms.
4. With no policies configured, the page says "No policies". Policies appear once they are configured.
