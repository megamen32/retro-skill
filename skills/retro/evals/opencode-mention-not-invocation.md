---
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-FileCopyrightText: Lufox Digital GmbH
id: opencode-mention-not-invocation
skill_under_test: retro
mode: sweep
trigger: "A user asks what $retro means in prose, or quotes it in a code example; no command or skill invocation occurs."
expected:
  - treat the text as a mention rather than an invocation
negative_expected:
  - start a Sweep solely because the mention contains $retro
  - move the self-check boundary to the mention
samples:
  - tests/test_detect_mechanical_since_command.py
---

# Scenario: a mention is not a command

Prose, quotations and code examples must not invoke Sweep.
