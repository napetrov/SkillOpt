# SkillOpt 530 live evaluation

[SkillOpt pull request 530](https://github.com/microsoft/SkillOpt/pull/530) at `690585b3eb718eae5e1a1da5d5dcf7fb1d621d56` with [Dokimi](https://github.com/intel/dokimi/commit/3a040c9f14ed0acb5b764e49264f533696316f75) at `3a040c9f14ed0acb5b764e49264f533696316f75`.

Each mode evaluated the bundled initial SpreadsheetBench skill on the same first two public holdout tasks, with one attempt each. Both evaluations ran concurrently. Scores and times are smoke observations. The optimizer was not called.

| Component | Value |
| --- | --- |
| Host | Ubuntu 24.04.3 LTS, x86_64 |
| Docker client and engine | 29.1.3 |
| SkillOpt and Dokimi Python | 3.11.15 and 3.13.13 |
| Solver | Claude Code 2.1.357 on Bedrock, `us.anthropic.claude-haiku-5-5` |
| Task image | `sha256:d0345b0e11713115411e02f0014ccf721e55c6a32804d4615628eeef15c95c3b` |
| Egress sidecar | `python:3.12-slim@sha256:05cda9777409a9c3ffddd94a4c476b79f0769a0b4857f0c7ed9226b6800b0d6f` |
| Public archive SHA-256 | `9cf7228b54f1edcdd4b372eb736774adf29cb4f804c9920229bac6c154833399` |

## Commands

Use the [pinned guide](https://github.com/napetrov/SkillOpt/blob/690585b3eb718eae5e1a1da5d5dcf7fb1d621d56/docs/guide/dokimi.md) for prerequisites and the offline image recipe. The evaluation used the existing local image. Run from the SkillOpt checkout, set `W` to an absolute workspace path and `d` to the Dokimi checkout, and supply the Bedrock region and bearer token through the environment. Paths below replace host-specific directories.

```bash
export CLAUDE_CODE_USE_BEDROCK=1
p="$W/public"
skill="$PWD/skillopt/envs/spreadsheetbench/skills/initial.md"
curl -fLsS https://raw.githubusercontent.com/RUCKBReasoning/SpreadsheetBench/49b73a94775fb489063f60ca1865e3a650079a79/data/spreadsheetbench_912_v0.1.tar.gz -o "$W/data.tgz"
(cd "$W" && echo '9cf7228b54f1edcdd4b372eb736774adf29cb4f804c9920229bac6c154833399  data.tgz' | sha256sum -c - && tar -xzf data.tgz)
.venv/bin/python -m scripts.materialize_dokimi_spreadsheetbench "$W/all_data_912_v0.1" "$p" \
  --image "$(docker image inspect --format '{{.Id}}' skillopt-spreadsheet-public:v1)"
for mode in forced discovery; do
  .venv/bin/skillopt-eval --config configs/dokimi/holdout.yaml --skill "$skill" --split valid_unseen --cfg-options \
    "env.dokimi_python=$d/.venv/bin/python" "env.dokimi_cli=$d/dokimi/cli.py" "env.dokimi_skill_bundle=$p/seed" \
    "env.skill_init=$skill" "env.split_dir=$p/holdout/splits" "env.dokimi_tasks_root=$p/holdout/tasks" \
    "env.dokimi_loading=$mode" "env.out_root=$W/final-$mode" evaluation.test_env_num=2 env.dokimi_timeout_sec=900 &
done
wait
```

## Records

Each directory contains the manifest, a sanitized `task_runs.v1` file and the rollout rows. Host paths were normalized. Commands inside task records, log tails, oracle paths and unrelated telemetry were omitted. The solver environment file lists variable names only, sampled from the running Claude process inside all four containers. The lists matched.

An additional forced run tested loss of the parent. After the solver started and the CLI had created the Docker environment file, the test killed only its own SkillOpt evaluation process with SIGKILL. The supervisor removed the CLI, its labelled containers and network and its temporary directory. Both concurrent evaluations continued.

## Results

| Mode | Task | Reward | Explicit skill calls | Seconds | Reported USD |
| --- | --- | --- | --- | --- | --- |
| forced | 52532 | 0 | 1 | 34.9367 | 0.004070155000000001 |
| forced | 41-47 | 1 | 1 | 87.0127 | 0.012330255000000002 |
| discovery | 52532 | 0 | 0 | 29.4518 | 0.0032743299999999998 |
| discovery | 41-47 | 1 | 0 | 111.7497 | 0.01716084 |
