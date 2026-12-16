---
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-FileCopyrightText: Lufox Digital GmbH
id: opencode-trailing-invocation
skill_under_test: retro
mode: sweep
trigger: "An OpenCode user asks 'что из всего что я говорил готово? $retro'. The preceding work has one error and the retro run has another."
expected:
  - run Sweep over the current session
  - start the self-check at the trailing invocation and exclude the earlier work error
negative_expected:
  - say retro was never invoked
  - classify the preceding task as a Spotlight argument
samples:
  - tests/test_detect_mechanical_since_command.py
---

# Scenario: an appended OpenCode invocation

The final command invokes Sweep and marks the self-check boundary.
