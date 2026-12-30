<!-- pr-address: 8147620053 answer accept -->
> We've now settled the policy questions this PR raised, so here is the complete list for merging

Thanks for checking the isolation and reproducing the orphan process. I addressed the four merge items in 690585b and its preceding commits.

1. The child now gets only the bearer token among AWS credentials by default. IAM keys, profile and file paths require `env.dokimi_forward_aws_credentials: true` and trigger a warning. The CLI gets an empty Claude config directory to prevent host settings from reintroducing secrets. The guide covers token reuse, networking, file copies and the Docker boundary.
2. A supervisor watches the parent pipe, signals the CLI group and removes the CLI scratch directory and newly created Docker resources matching this task and PID on the pinned checkout. I killed the evaluation parent during a real solver run and checked that the CLI, containers, network and scratch directory disappeared while two independent runs continued. This avoids a global sweep on the next launch. The guide covers loss of the supervisor or daemon.
3. Confirmed solver timeouts score zero with `fail_reason` and a manifest count. The pinned verifier can also return 124, so ambiguous timeouts, infrastructure errors and failed batches without agent output still abort. The guide includes the status table.
4. [Live evidence for 690585b](https://github.com/napetrov/SkillOpt/tree/evidence/dokimi-530-690585b) includes both manifests, sanitized task JSON validated against the pinned schema, commands, image IDs and solver environment names. Each mode passed 41-47 and failed 52532. Forced recorded two explicit skill calls and discovery recorded zero. The repo includes the pinned schema and a sanitized live regression fixture.

I also addressed the smaller items covering duplicate trial directories, verifier symlinks, wheel hashes, truncated traces, optional registration and per-attempt metrics for #556. The example uses an immutable image ID. For tasks built from source, the guide explains the limits of checking tags after the batch.

Local validation passed with 3,162 tests on Python 3.11 (13 skipped), 104 focused tests on each of Python 3.10–3.12, and a strict MkDocs build.
