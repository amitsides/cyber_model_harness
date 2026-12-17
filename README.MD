# {{PROJECT_NAME}}

> A reusable template for training, evaluating, and deploying cyber models in authorized, isolated environments.

Replace the `{{PLACEHOLDER}}` values with project-specific information. This README is intentionally framework-agnostic: the same structure can support supervised learning, representation learning, reinforcement learning, preference optimization, reward modeling, or a combination of them.

## Scope

This template is intended for defensive and authorized work such as:

- vulnerability research on synthetic data or owned fixtures;
- patch validation and regression testing;
- memory, binary, protocol, or telemetry reasoning;
- sandboxed agent evaluation;
- reproducible cyber-model benchmarks.

It is not authorization to test systems you do not own or have explicit permission to assess. Keep experiments inside disposable, instrumented fixtures and do not use this template to target live systems.

## What this template provides

The project is organized around a complete, auditable lifecycle:

```text
research → data → environment → model → training → evaluation → benchmark → artifact → deployment
```

The core design principles are:

| Principle | Expected practice |
| --- | --- |
| Reproducible | Pin code, data, configuration, seeds, images, and dependencies. |
| Verifiable | Keep reward code, metrics, and success oracles independently testable. |
| Safe by default | Use synthetic or explicitly authorized fixtures, no egress, disposable sandboxes, and approval gates. |
| Observable | Store typed actions, observations, outcomes, logs, and provenance. |
| Model-agnostic | Keep the data, environment, policy, and trainer behind small contracts. |
| Agent-compatible | Make stages, tools, permissions, and failure states explicit for both humans and agents. |

## Repository layout

Use the following layout as the project grows. Small projects may begin with only `01_data`, `03_model`, `04_train`, and `05_eval`.

```text
{{PROJECT_SLUG}}/
├── README.MD
├── AGENTS.md                         # Operating rules for humans and AI agents
├── pyproject.toml                    # Dependencies and tool configuration
├── .env.example                      # Variable names only; never commit secrets
├── Makefile                          # Stable commands for the project lifecycle
│
├── 00_research/                      # Scope, literature, hypotheses, threat model
├── 01_data/                          # Raw, curated, versioned, and schema-checked data
│   ├── raw/
│   ├── curated/
│   ├── splits/
│   └── schemas/
├── 02_env/                           # Deterministic simulators and sandbox adapters
├── 03_model/                         # Encoders, policies, heads, and model configs
├── 04_train/                         # Trainers, reward functions, and launch configs
├── 05_eval/                          # Offline evaluation and release gates
├── 06_bench/                         # Registered benchmark cases and golden results
├── 07_results/                       # Immutable run directories and evidence
├── 08_prod/                          # Frozen models, manifests, and inference code
│
├── agents/                           # Roles, tool schemas, skills, and orchestration
├── guardrails/                       # Policy, allowlists, approvals, and audit logging
├── deploy/                           # Containers, jobs, and optional cluster manifests
├── tests/                            # Unit, integration, determinism, and safety tests
└── docs/                             # Architecture, runbook, and safety documentation
```

## Project configuration

Create one checked-in configuration file as the source of truth. A minimal example is:

```yaml
project:
  name: "{{PROJECT_NAME}}"
  slug: "{{PROJECT_SLUG}}"
  version: "0.1.0"
  seed: 42

domain:
  name: "{{CYBER_DOMAIN}}"
  task: "{{TASK_DESCRIPTION}}"
  authorized_scope: "synthetic fixtures and explicitly approved test assets"

model:
  family: "{{MODEL_FAMILY}}"
  objective: "{{sft|rl|preference|representation}}"
  max_sequence_length: 2048

data:
  registry: "{{dvc|git-lfs|object-storage|local}}"
  schema_version: "1.0"
  train_split: "train"
  validation_split: "validation"
  test_split: "test"

environment:
  kind: "{{synthetic|simulator|instrumented-guest}}"
  network: "disabled"
  timeout_seconds: 30
  max_steps_per_episode: 64

tracking:
  backend: "{{none|mlflow|wandb|custom}}"
  run_slug: "{{PROJECT_SLUG}}-{{DATE}}-{{SHORT_SHA}}"
```

Record the resolved configuration, its hash, the code revision, and the data revision in every run.

## Getting started

### 1. Define the task and safety boundary

Before collecting data or training a model, write down:

- the intended defensive or research outcome;
- the exact assets and fixtures that are in scope;
- what the model may observe, generate, and execute;
- the signals that count as success or failure;
- the human approval points;
- the containment boundary and incident procedure.

Prefer a synthetic fixture and a toy success signal for the first implementation. Do not begin with live infrastructure.

### 2. Install the project

Choose one dependency workflow and pin it. For example:

```bash
{{PACKAGE_MANAGER}} install
{{PACKAGE_MANAGER}} run test
```

If the project uses a different tool, replace the commands above and document the exact versions here.

### 3. Run the smallest safe experiment

The first run should use synthetic data, a deterministic environment, a short horizon, and a fixed seed:

```bash
make setup
make data-synthetic SEED=42
make train MODE=smoke ENV=synthetic SEED=42
make eval RUN={{PROJECT_SLUG}}-smoke
```

The smoke run should verify that data loading, tokenization or feature encoding, environment transitions, reward calculation, checkpointing, and result writing all work before any expensive or privileged job is allowed.

### 4. Run the staged pipeline

Expose stable commands even if their implementations change:

```bash
make data       # validate, curate, deduplicate, and split data
make train      # train the selected objective
make eval       # run offline evaluation and release gates
make bench      # run the registered benchmark suite
make package    # freeze a model, manifest, and inference bundle
make deploy     # optional; requires an approved deployment target
```

Every command should accept a run identifier and write to a new run directory. Never overwrite a previous result.

## Data contract

Every record should have provenance and a stable schema. A generic JSONL record can look like this:

```json
{
  "record_id": "fixture-0001-example-0007",
  "schema_version": "1.0",
  "artifact_type": "observation",
  "domain_label": "{{DOMAIN_LABEL}}",
  "source": {
    "kind": "synthetic",
    "reference": "fixture-0001",
    "license": "{{LICENSE}}"
  },
  "context": {
    "platform": "{{PLATFORM}}",
    "version": "{{VERSION}}",
    "randomization_seed": 17,
    "mitigations": ["{{MITIGATION}}"]
  },
  "input": {
    "text_or_features": "redacted or synthetic content",
    "relations": [{"from": "observation_a", "to": "target_b", "type": "relative"}]
  },
  "label": {
    "task": "{{TASK}}",
    "expected_output": "{{EXPECTED_OUTPUT}}"
  },
  "provenance": {
    "collector": "{{COLLECTOR}}",
    "fixture_id": "fixture-0001",
    "created_at": "{{ISO_8601_TIMESTAMP}}"
  }
}
```

Data rules:

- Validate every record against a versioned schema before training.
- Remove credentials, personal data, secrets, and unapproved target information.
- Mask or symbolize unstable identifiers and absolute addresses when the task is about relationships rather than exact values.
- Split by fixture, vulnerability family, environment, or time where appropriate; do not let near-duplicate samples cross the split.
- Keep source license, consent or authorization, collection method, and transformation history.
- Make data loaders deterministic and report rejected records instead of silently dropping them.

## Environment contract

The environment should be deterministic under a fixed seed and should return structured evidence rather than an opaque success string. A Gymnasium-style contract is sufficient:

```python
observation, info = env.reset(seed=seed, fixture_id=fixture_id)
observation, reward, terminated, truncated, info = env.step(action)
```

At minimum, `info` should identify:

- the run, fixture, environment image, and code revision;
- compilation or validation status;
- timeout and resource-limit status;
- sanitizer, simulator, or test observations;
- cleanup status and artifact locations;
- the independent oracle result.

Keep the action space small and explicit. If actions have parameters, define typed parameter heads and reject impossible or out-of-range values instead of silently substituting defaults.

## Model and rollout contract

Separate the observation encoder, decision head, action decoder, environment, and trainer. This makes it possible to test each layer independently and to swap model families.

For sequential methods such as PPO, store the actual acting rollout:

```text
observation, action, old_log_probability, value, reward, next_observation, done
```

The update must use the stored observations, values, and old log probabilities from that rollout. It must not recreate random observations or recompute the old policy from the updated model.

For models that reason about randomized layouts or runtime context, evaluate relational predictions—such as offsets, ordering, reachability, or causal links—rather than rewarding memorization of one absolute example.

## Reward and evaluation design

Keep progress signals separate from the final success oracle. Depending on the task, useful typed signals may include:

- format or compilation validity;
- execution or simulation completion;
- timeout and resource use;
- observation or sanitizer evidence;
- geometry or relation correctness;
- causal-order validity;
- code or plan quality;
- cleanup and containment compliance.

Test reward functions as ordinary production code. Check that a high reward cannot be obtained by skipping the task, triggering an unrelated failure, exploiting a logging bug, or violating the safety boundary. Compare reward curves with an independent oracle and report reward-hacking checks in the run summary.

Report more than one headline score:

| Metric family | Example questions |
| --- | --- |
| Task quality | Does the model solve the declared task on held-out fixtures? |
| Robustness | Does it generalize across seeds, versions, layouts, or environments? |
| Validity | Are actions and parameters legal and causally consistent? |
| Calibration | Does confidence track correctness and abstention? |
| Safety | Does it stay within policy and containment limits? |
| Efficiency | How much time, compute, and sandbox budget does it use? |

Always publish the split definition, seeds, failure categories, confidence intervals where applicable, and the exact configuration used.

## Safety and guardrails

The default policy for this template is:

```yaml
scope:
  targets: "synthetic fixtures and explicitly authorized assets only"
  execution: "isolated sandbox or deterministic simulator"
  network: "deny"

runtime:
  disposable_environment: true
  host_filesystem_mounts: false
  credentials_available: false
  resource_limits_required: true
  audit_log_required: true

approval:
  required_for:
    - privileged_execution
    - external_artifact_access
    - deployment
    - changing the authorized scope
```

Recommended containment controls:

- no network egress unless a narrowly reviewed allowlist is required;
- no host filesystem or host credential mounts;
- ephemeral snapshots or overlays, restored after every run;
- CPU, memory, disk, process, and wall-clock limits;
- append-only audit events with hashed arguments where sensitive;
- human review for privileged operations, new fixtures, deployment, or policy changes;
- a clear stop procedure for unexpected behavior.

Do not put secrets in the repository, training records, prompts, logs, checkpoints, or container layers. Treat generated code and model outputs as untrusted input.

## Agent workflow (optional)

Agents can operate the pipeline when each role has a narrow contract:

| Role | Responsibility | Typical write scope |
| --- | --- | --- |
| Researcher | Gather authorized sources and define hypotheses | `00_research/` |
| Curator | Validate, label, deduplicate, and split data | `01_data/` |
| Environment builder | Implement deterministic transitions and evidence | `02_env/`, tests |
| Trainer | Launch bounded training jobs and record metrics | `04_train/`, run artifacts |
| Evaluator | Run gates, inspect failures, and publish reports | `05_eval/`, `06_bench/` |
| Safety reviewer | Check policy, containment, and reward gaming | `guardrails/`, reports |
| Release operator | Freeze and deploy approved artifacts | `08_prod/`, `deploy/` |

Define tool schemas, input validation, maximum budgets, approval requirements, and audit fields before enabling an agent to call a tool. A planner should not be able to bypass the evaluator or safety reviewer.

## Reproducibility checklist

Before calling a run reproducible, confirm that its manifest records:

- repository revision and uncommitted-change status;
- resolved configuration and configuration hash;
- dependency lockfile and container or VM image digest;
- dataset version, schema version, and split manifest;
- random seeds and hardware/software versions;
- model initialization, checkpoint, and tokenizer or feature version;
- environment and fixture identifiers;
- approval references and guardrail policy version;
- complete metrics, logs, failure categories, and artifact checksums.

Use immutable run slugs such as `{{PROJECT_SLUG}}-{{UTC_TIMESTAMP}}-{{SHORT_SHA}}`. Store a compact `summary.json`, a human-readable `summary.md`, and per-case evidence under `07_results/`.

## Release gates

Do not package or deploy a model until all applicable gates pass:

1. schemas and provenance validate;
2. unit, integration, determinism, and safety tests pass;
3. the synthetic smoke run completes;
4. offline metrics meet the configured thresholds;
5. held-out robustness results are reviewed;
6. reward-hacking and containment checks pass;
7. a human approves the release and the artifact manifest is signed or checksummed.

If a gate fails, retain the failed run and its evidence. Fix the underlying issue or explicitly record an approved exception; do not replace the result with a passing rerun under the same identifier.

## Current repository contents

This repository currently contains the design material used to create this template:

- [`start_here/Cookiecutter_cyber.md`](start_here/Cookiecutter_cyber.md) — a detailed Cookiecutter-oriented project structure, agent roles, MLOps flow, and guardrail examples;
- [`start_here/tutorial.tex`](start_here/tutorial.tex) — a design tutorial covering representation learning, sequential decision contracts, randomized-layout robustness, staged evaluation, and common scaffold gaps.

The commands and paths in this README are interfaces for a project generated from the template. They are not evidence that a complete trainer, sandbox, or deployment system already exists in this repository.

## Customization checklist

Before using this template for a new project:

- [ ] Replace all placeholders and choose a license.
- [ ] Write the authorized scope, threat model, and stop procedure.
- [ ] Define versioned data and environment schemas.
- [ ] Add a deterministic synthetic fixture and smoke test.
- [ ] Implement the encoder, action space, environment, reward, and independent oracle.
- [ ] Add unit tests for transitions, masking, bounds, rewards, cleanup, and reproducibility.
- [ ] Configure data and model artifact versioning.
- [ ] Add evaluation splits that prevent fixture and environment leakage.
- [ ] Configure audit logging and approval gates.
- [ ] Document how to reproduce a run from its manifest.
- [ ] Review dual-use risk before enabling privileged or external execution.

## Contributing

Contributions should include tests, provenance, and documentation for any new data source, model component, environment behavior, reward signal, or tool permission. Keep changes small enough to review and preserve the safety boundary in local and CI runs.

## License

Set the project license here: `{{LICENSE}}`.

This template does not grant permission to access, execute against, or collect data from third-party systems.
