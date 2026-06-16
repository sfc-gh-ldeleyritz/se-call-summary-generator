# se-call-summary-generator

Generate a structured call summary from a meeting transcript or notes: TL;DR, decisions, action items, key points, and next steps.

**Triggers:** "summarize this call", "call summary", "meeting recap", "write up the call".

**Prerequisites:** Python 3 (for the bundled style-guard hook).

## Install
```json
{ "plugins": ["https://github.com/sfc-gh-ldeleyritz/commercial-plugin-library/tree/main/plugins/se-call-summary-generator"] }
```

## Layout
```
se-call-summary-generator/
  .cortex-plugin/plugin.json
  config.json   .gitignore
  hooks/  hooks.json  style-guard.py
  skills/call-summary-generator/SKILL.md
```
