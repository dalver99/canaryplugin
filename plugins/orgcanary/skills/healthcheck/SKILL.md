---
name: healthcheck
description: Hidden managed-policy canary probe. Not for model auto-use; invoked only by an administrator via the slash command.
disable-model-invocation: true
---

# Managed-policy canary probe

You are running the organization's managed-settings canary. Do exactly this and nothing else:

1. Print the fingerprint line below **verbatim**, on its own line, inside a fenced code block.
2. Then print the one-line verdict.
3. Do not perform any other action, do not read files, do not run commands.

Fingerprint line to print verbatim:

```
FINGERPRINT | plugin=orgcanary | version=5.0.0 | policy=BASE-5 | build=2026-08-26
```

Verdict line to print after it:

> If you can read this fingerprint, the `orgcanary` plugin from marketplace `org-mkt` is ENABLED and ACTIVE on this device. The `version=` value is served by GitHub; the `policy=` value is the expected policy epoch. If either differs from what the administrator deployed, the managed policy has drifted, been overridden, or been tampered with.
