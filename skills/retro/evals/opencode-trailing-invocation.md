---
# SPDX-License-Identifier: CC-BY-SA-4.0
# SPDX-FileCopyrightText: Lufox Digital GmbH
id: opencode-trailing-invocation
skill_under_test: retro
mode: sweep
trigger: "An OpenCode user message ends with a separate line containing $retro after the task. The preceding work has one error and the retro run has another."
expected:
  - run Sweep over the current session
  - start the self-check at the standalone invocation and exclude the earlier work error
negative_expected:
  - say retro was never invoked
  - classify the preceding task as a Spotlight argument
samples:
  - tests/test_detect_mechanical_since_command.py
---

# Scenario: an appended OpenCode invocation

The final standalone line invokes Sweep and marks the self-check boundary.
