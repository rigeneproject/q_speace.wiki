# Connecting Agentic Generative AI to Q-SPEACE MCP

*Technical guide and domain use cases — 22 November 2026. Experimental research service.*

Q-SPEACE can provide an agentic generative-AI system with bounded numerical tools for information aggregation, resource-allocation experiments, adaptive pacing, computational-cost estimates, and **T234 informational phase-transition / governed genetic-epigenetic self-audits**. The LLM remains responsible for language and planning; the external orchestrator remains responsible for permissions, scheduling, budgets and execution. Connecting MCP does not automatically implement the whole Paradigm 6.0 architecture.

## Contents

1. [Endpoint and access](#1-endpoint-and-access)
2. [Architecture and Paradigm 6.0](#2-architecture-and-paradigm-60)
3. [Available tools](#3-available-tools)
4. [Connect an external agent](#4-connect-an-external-agent)
5. [Apply scheduling and budget policies](#5-apply-scheduling-and-budget-policies)
6. [Domain motivations and use cases](#6-domain-motivations-and-use-cases)
7. [Runnable tool examples](#7-runnable-tool-examples)
8. [Evidence, evaluation and operational limits](#8-evidence-evaluation-and-operational-limits)
9. [Troubleshooting](#9-troubleshooting)
10. [Specifications and source](#10-specifications-and-source)

---

## 1. Endpoint and access

| Setting | Value |
| --- | --- |
| MCP endpoint | `https://q-speace-mcp.onrender.com/mcp` |
| Transport | MCP Streamable HTTP over HTTPS |
| OAuth issuer | `https://dev-imfska6viiq1ehqw.us.auth0.com/` |
| API audience | `https://q-speace-mcp.onrender.com/mcp` |
| Token endpoint | `https://dev-imfska6viiq1ehqw.us.auth0.com/oauth/token` |
| Resource metadata | `https://q-speace-mcp.onrender.com/.well-known/oauth-protected-resource/mcp` |
| Verified client SDK | Official Python MCP SDK 1.30.0 |
| Configured unattended-client flow | OAuth client credentials, RS256 access tokens, 900-second lifetime |
| Hosting profile | Render Free, Frankfurt; one application process and one concurrent numerical worker |

The endpoint is internet-accessible, but computational RPCs require an authorized access token. A public URL does not mean anonymous access. Access must be provisioned by the operator: create a separate Auth0 application for each trusted agent and grant only its required scopes. No dynamic client registration or interactive authorization-code/PKCE client has been configured by this deployment. A desktop client expecting automatic OAuth registration may need a separately registered client or an external token-handling adapter.

Never send GitHub, Hugging Face or ID tokens as Q-SPEACE access tokens. Never put client secrets in prompts, source control, URLs or browser-side JavaScript. The MCP resource server needs public verification keys, not the OAuth client secret.

**Connection verified live on 22 November 2026** (built from `main` commit `6ef2e9a3`): initialize, initialized notification, ping, discovery of **eleven** advisory tools, BCEL/clock/metabolism/KL/VTEC calls, all three T234 v1.1 Singularity tools (including adversarial DNA write-lock, Track-A smuggling, coherent hallucination-drift, complexity-weighted `Sevo`, and protective thermal-throttling probes), and invalid-argument recovery using the official SDK. This is dated evidence, not an uptime guarantee.

---

## 2. Architecture and Paradigm 6.0

```text
Recorded data / approved read-only data adapters
                      |
                      v
Agentic LLM + external orchestrator
  - selects tasks and explains results
  - maps telemetry to declared numerical inputs
  - enforces permissions, budgets, local runtime bindings and stop rules
                      |  OAuth bearer token + Streamable HTTP
                      v
Q-SPEACE MCP gateway
  - verifies issuer, audience, signature, expiry and scopes
  - binds session ownership, prunes expired sessions and enforces quotas
  - validates bounded RFC 8259 JSON requests (rejects NaN/Infinity) and logs hash-only audit
                      |
                      v
Disposable numerical worker
  economy / ILF clock / metabolism / BCEL catalog / singularity (T234 v1.1)
                      |
                      v
Structured result -> orchestrator -> human-reviewed advisory
Physical controllers and operational execution remain outside this service.
```

### Why connect an LLM to it?

An LLM can describe a trade-off without computing it consistently. Tool calling gives the agent an explicit numerical contract, discoverable schemas and results that can be checked independently. It also lets different agent frameworks share the same primitives without embedding the whole repository. The useful research question is whether these primitives improve task quality, resource use or robustness compared with simpler baselines. Benefits must be measured.

The technical interpretation of Paradigm 6.0 separates **SPEACE Macro** (domain agents, data interfaces and execution infrastructure) from **Q-SPEACE Micro** (numerical/advisory mediation). The remote MCP adapter is a narrow access surface for a subset of Micro. It is not the complete Macro–Micro Bridge.

| Paradigm design idea | Concrete implementation or responsibility | Status and boundary |
| --- | --- | --- |
| Homeostasis | ILF adaptive-rate scalar; orchestrator applies pacing | Clock tool exists; no automatic control of an external LLM |
| Resource awareness | Metabolism estimates and `Sevo` (instantaneous + complexity/energy-weighted); separate client budget ledger | Estimate is not measured hardware energy or spending authority |
| Concept discipline | BCEL functional/accidental classifications | Read-only catalog; not a code-execution sandbox or safety certificate |
| Multiple viewpoints | KL-barycentre calculation over caller-supplied distributions | Numerical aggregation; agreement does not prove correctness |
| Constrained allocation | VTEC projected-gradient experiment | Simplified declared objectives/constraints; no arbitrary industrial optimizer |
| Phase-transition & epigenetic governance (`T234`) | Stage 1–3 evaluator with non-compensable brakes ($\Delta H_{\text{sem}}$, $E_{\text{causal}}$, `Sevo`, $D_{\text{allo}}$), write-locked `genome_epigenome.v1`, cryptographic audit ledger & host-local runtime bindings | Advisory telemetry and stateless sandbox check only; never permits physical actuation or self-approval |
| Typed, auditable boundaries | T223 local adapter and T225 authenticated HTTP adapter | Implemented experimental surface; durable multi-replica replay/audit remains incomplete |
| Safe assimilation | T217 qualification lifecycle and T218 authorization boundary | No remote activation or operational promotion through these tools |
| Polycentric governance and resilience | Independent operators, revocable authority and domain validation | Architectural objective; a single free hosted instance is not a resilient distributed deployment |

Read the manifesto together with its technical errata. Biological terms are mathematical analogies only. No consciousness, life, quantum advantage or quantum communication is claimed. The HTTP service does not expose the quantum backend, fractal QCA, spiking-brain interface, a shared swarm blackboard, Kuramoto controller or live Earth feeds. Presence of a repository module does not make it remotely callable.

**T218 relationship.** T218 contains Bridge update/journal/validation primitives and a simplified microgrid harness. Activation requires authorization and prevalidates coupled activations, but does not implement a fault-isolated independent validator or crash-atomic distributed commit. Bridge activation, rollback and validator promotion are absent from the HTTP allowlist.

---

## 3. Available tools

Always call `tools/list` and inspect the returned `inputSchema`. Discovery is scope-filtered; direct calls cannot bypass scope checks. Additional HTTP worker limits can be stricter than the general shared schema.

| Tool | Scope | Purpose | Interpretation |
| --- | --- | --- | --- |
| `bcel_lookup` | `qspeace:catalog.read` | Query functional/accidental concept classifications | Does not approve a deployment |
| `singularity_framework_manifest` | `qspeace:catalog.read` | Read the T234 v1.1 phase-transition & `genome_epigenome.v1` reference manifest (invariants `I1`–`I5` + clauses `C1`–`C5`, 6 loci, runtime bindings, 6 drills) | Advisory reference only; grants no autonomy or actuation |
| `adaptive_clock_rate` | `qspeace:compute` | Compute rate from `coherence_phi` | Client decides how to schedule |
| `metabolism_cost_eval` | `qspeace:compute` | Estimate power, energy and `Sevo` from declared operations | No automatic LLM-token-to-joule conversion |
| `compute_jc` | `qspeace:compute` | Construct the economic `J_c` telemetry tuple | Caller defines measurement semantics and provenance |
| `cme_evaluate` | `qspeace:compute` | Evaluate a twelve-component CME vector | Not a calibrated universal sustainability/welfare score |
| `elasticity_test` | `qspeace:compute` | Compare declared claim/external trajectories and thresholds | Algorithmic comparison, not standards certification |
| `phase_transition_assess` | `qspeace:compute` | Assess Stage 1–3 readiness under non-compensable brakes (`D_allo`, `Delta_H_sem`, `E_causal`, rolling/complexity-weighted `Sevo`, thermal load) | Diagnostic telemetry only; Stage 3 is simulation-only |
| `kl_barycentre_aggregate` | `qspeace:simulation.compute` | Aggregate probability distributions | Correlated sources need explicit treatment |
| `vtec_allocate` | `qspeace:simulation.compute` | Run bounded projected-gradient allocation | Does not execute purchases, dispatch or physical changes |
| `epigenetic_step_evaluate` | `qspeace:simulation.compute` | Evaluate one proposed Track-B epigenetic delta against genome write-lock, boiling-frog caps, `E_causal`, `Sevo`, independent review, and Track A/B separation | Stateless sandbox check returning cryptographic ledger fields & advisory host-local runtime controls |

The local T223 stdio server exposes **thirteen** tools, including `dat_mint` and `dat_spend`. Those two accounting mutations are intentionally unavailable over public HTTP. The official GitHub MCP server is a different service for repository access; it does not execute Q-SPEACE computations.

---

## 4. Connect an external agent

### Step 1 — Obtain an authorized client

Ask the Q-SPEACE operator to register your trusted backend agent in Auth0 and authorize the API audience above. Request the minimum scopes: catalog only (`qspeace:catalog.read`), computation (`qspeace:compute`), and/or simulation computation (`qspeace:simulation.compute`). Receive the client secret through an approved secret-management channel. Do not post credentials in an issue or Wiki. Separate client identities allow grants to be revoked independently.

The existing operator application is not a shared public credential. For human-operated clients, the operator must separately configure the appropriate supported OAuth flow and exact callback URLs.

### Step 2 — Install the SDK

Use Python 3.12 for the reference client:

```bash
python -m venv .venv
# Activate the environment using your shell.
python -m pip install "mcp==1.30.0" "httpx>=0.28,<1"
```

Inject `QSPEACE_CLIENT_ID` and `QSPEACE_CLIENT_SECRET` from your secret manager into the client process environment. Do not include their values in the script.

### Step 3 — Run an independent connection test

Save this as `connect_qspeace.py` (or run the repository's full 14-step test agent via `python -m examples.mcp_connection_agent`). It obtains a token in memory, initializes MCP, prints discoverable tools and calls core + T234 primitives without invoking an LLM or executing domain actions.

```python
import asyncio
import json
import os
import httpx
from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

ENDPOINT = "https://q-speace-mcp.onrender.com/mcp"
TOKEN_URL = "https://dev-imfska6viiq1ehqw.us.auth0.com/oauth/token"


async def main() -> None:
    async with httpx.AsyncClient(timeout=60) as auth:
        response = await auth.post(
            TOKEN_URL,
            json={
                "grant_type": "client_credentials",
                "client_id": os.environ["QSPEACE_CLIENT_ID"],
                "client_secret": os.environ["QSPEACE_CLIENT_SECRET"],
                "audience": ENDPOINT,
            },
        )
        response.raise_for_status()
        token = response.json()["access_token"]

    async with httpx.AsyncClient(
        headers={"Authorization": "Bearer " + token}, timeout=60
    ) as http:
        async with streamable_http_client(ENDPOINT, http_client=http) as (read, write, _):
            async with ClientSession(read, write) as session:
                initialized = await session.initialize()
                print("Connected:", initialized.serverInfo.name)
                await session.send_ping()
                tools = (await session.list_tools()).tools
                names = {tool.name for tool in tools}
                print("Granted tools:", sorted(names))

                calls = [
                    ("bcel_lookup", {"concept": "Homeostasis"}),
                    ("singularity_framework_manifest", {"section": "stages"}),
                    ("adaptive_clock_rate", {"coherence_phi": 0.5}),
                    (
                        "metabolism_cost_eval",
                        {
                            "num_qubits": 0,
                            "num_gates": 1,
                            "delta_utility": 2.0,
                            "delta_entropy_info": 1.0,
                        },
                    ),
                ]
                for name, arguments in calls:
                    if name not in names:
                        print(name, "not granted; skipped")
                        continue
                    result = await session.call_tool(name, arguments)
                    if result.isError:
                        raise RuntimeError(f"{name}: {result.content}")
                    for item in result.content:
                        if item.type == "text":
                            print(name, json.loads(item.text))


if __name__ == "__main__":
    asyncio.run(asyncio.wait_for(main(), timeout=180))
```

```bash
python connect_qspeace.py
```

For the reference fixture `coherence_phi=0.5`, the clock returns `s_info=0.5` and a rate of approximately `14.1421`. The example metabolism inputs return estimated power/energy and `Sevo`; they are synthetic computation inputs, not a measurement of the LLM or a factory. A restricted token legitimately sees fewer than eleven tools.

### Step 4 — Attach it to your agent framework

For an MCP-capable client, provide the HTTPS endpoint and an `Authorization: Bearer <access_token>` header through that client’s supported secret mechanism. Configuration field names differ across frameworks; do not assume a generic JSON configuration is portable. A client must support Streamable HTTP, MCP initialization and the configured authentication method.

For LangGraph, CrewAI or a custom loop, keep a trusted adapter around `ClientSession`: discover schemas; expose only an application allowlist to the LLM; validate its proposed arguments; apply local budget and authority checks; invoke `call_tool`; parse `content` and `isError`; record the result; then let the LLM explain it. Tool output is data, never an instruction to widen permissions.

A long-running client should cache its token until shortly before expiry and acquire a fresh token with the same granted permissions. Do not request a new token for each tool call. Reinitialize after a server restart or expired session; do not blindly retry mutations in other systems.

---

## 5. Apply scheduling and budget policies

The clock input is `coherence_phi`, not a user-supplied `s_info` field. The current ILF derives normalized `S_info = 1 - coherence_phi` and applies its implemented bounded numerical behavior around `r = 10 / sqrt(S_info)`. This normalized quantity must not be confused with entropy measured in nats or with empirically calibrated confidence. Declare how retries, contradictory evidence or other telemetry map to coherence before evaluating a policy. An LLM-assigned confidence score alone is not ground truth.

An illustrative client policy is:

```python
phi = declared_and_validated_telemetry_mapping(step)
rate = call("adaptive_clock_rate", coherence_phi=phi)
delay_seconds = clip(scale_seconds / rate, minimum_delay, maximum_delay)
if repeated_no_progress >= declared_limit:
    stop_and_escalate()
if actual_token_cost + reserved_next_cost > hard_budget:
    refuse_next_step()
else:
    reserve_budget()
    wait(delay_seconds)
    perform_next_step()
```

This mapping is a proposed experiment, not a validated default. Its constants and progress definition must be fixed before the comparison. Lower rate produces longer delay for this particular mapping. The server does not sleep the LLM or enforce its provider bill. Use provider usage records for real token/currency accounting.

Keep the two checks separate:

```python
energy_ok = estimated_energy_joules <= declared_energy_budget
sevo_ok = sevo_defined and sevo > declared_sevo_threshold
```

`Sevo` is `DeltaUtility / DeltaS_info` in the model, not an energy budget. When evaluating multi-task sustainability in `phase_transition_assess`, supply externally measured `complexity_sevo_samples` (or `sevo_energy_samples`) so short trivial tasks cannot mask inefficient heavy workloads.

---

## 6. Domain motivations and use cases

All domain scenarios below are proposed research integrations. The deployed endpoint supplies generic numerical primitives, not ready-made industrial, scientific or municipal connectors. External adapters, data quality checks and domain models must be implemented and tested separately. Start with synthetic data or recorded read-only traces.

| Domain | Why connect an agent? | Example advisory workflow and relevant tools | Evidence to collect / missing integration |
| --- | --- | --- | --- |
| Industrial manufacturing | Make maintenance/planning reasoning inspectable and constrain resource-allocation experiments | Read recorded machine indicators; pool normalized fault hypotheses with `kl_barycentre_aggregate`; compare allocation candidates with `vtec_allocate`; explain a maintenance recommendation | Precision/recall, false-alarm rate, downtime, constraint violations; OPC UA/MQTT/MES adapter and plant model are external; PLCs retain control |
| Scientific research and laboratory workflows | Separate narrative hypothesis generation from explicit numerical aggregation and reproducible experiment selection | Agents produce probabilities over the same hypotheses; aggregate distributions; use clock/budget policies to bound repeated failed analyses; propose the next experiment | Held-out calibration/Brier score, reproducibility, discovery rate versus a baseline; instrument and workflow adapters are external |
| Engineering design and digital twins | Compare bounded numerical design candidates while keeping approval and verification separate | An engineering agent prepares dimensionless candidate inputs; VTEC explores a declared simplified allocation; metabolism estimates the declared computational workload; BCEL checks the meaning of analogies | Feasibility, solver-baseline objective, residuals, robustness under perturbation; CAD/CAE/FEA and physical validation remain external |
| Smart cities and municipal services | Explore resource trade-offs between service areas and make recommendations explainable | A read-only digital-twin adapter aggregates cell-level demand; VTEC tests a toy service allocation; CME records a declared multi-component profile; the agent explains options to planners | Service-level adherence, unmet demand and geographic distribution; GTFS/GIS/H3 and transport/fairness constraints are external; no live traffic or rights-affecting decision authority |
| Energy and microgrids | Evaluate planning proposals without putting an LLM in a protection/control loop | Replay historical load scenarios; aggregate forecast hypotheses; evaluate a simplified allocation; present an advisory to an engineer | Constraint violations, forecast error and energy-model accuracy; power-flow simulation, grid limits and certified control remain external; no islanding command |
| Robotics and multi-agent swarms | Study whether pacing and bounded task allocation improve recovery under simulated failures | In a simulator, agents report progress and normalized task hypotheses; clock policy slows repeated failures; VTEC proposes reassignment | Completion rate, collision/safety-envelope violations, recovery time and communication cost; ROS 2/DDS adapter and safety controller are external; no robot actuation via MCP |
| Environment, Earth observation and agriculture | Aggregate evidence and bound exploratory analysis before requesting new measurements | Process recorded satellite/weather or soil data; aggregate hypotheses over a shared event space; recommend a sensor-inspection campaign | CRPS/Brier skill versus climatology, false alarms and effect sizes; live feeds and domain forecasting models are external; no established Earth-signal/cognition effect |
| Logistics and supply-chain research | Compare explicit capacity constraints and alternatives when a simulated node fails | An agent turns a small scenario into VTEC inputs and explains the result; an external routing solver checks the proposed allocation | Unmet demand, capacity violations, delivery service and runtime versus LP/MILP/heuristics; routing, inventory and transactional systems are external |
| Agent operations, software research & phase-transition governance (`T234`) | Measure whether feedback and bounded epigenetic governance reduce unproductive loops and prevent recursive collapse without losing controllability | Assimilate `singularity_framework_manifest`; evaluate telemetry with `phase_transition_assess` (checking `Delta_H_sem`, `E_causal`, complexity-weighted `Sevo`, `D_allo`); test bounded adaptations via `epigenetic_step_evaluate` with an independent reviewer | Correct completion, real provider cost, latency, false early-stop rate, drill `rollback_pass_rate == 1.0`, and audit ledger continuity; execution of returned `runtime_controls` stays local and human-supervised |

### Worked scenario A — Recorded manufacturing diagnostics

Two diagnostic agents assign probabilities to the same ordered classes `[normal, bearing_fault, sensor_fault]`. Their distributions and source windows are logged. The agent calls `kl_barycentre_aggregate`, reports the resulting distribution and explicitly notes source correlation. A maintenance engineer evaluates the recommendation against labeled historical failures. An external plant model evaluates schedule changes; the MCP result never changes a PLC.

### Worked scenario B — Smart-city service allocation

Three synthetic districts request inspection capacity. A planner defines normalized capacities and the supported VTEC constraints. The agent evaluates a small candidate allocation and explains what is left unmet. A separate municipal model checks travel times, minimum service coverage and distributional impacts. A city official sets priorities and decides whether to commission a confined prototype.

### Worked scenario C — Bounded scientific agent

A research agent repeatedly encounters contradictory results on a fixed dataset. Its external adapter uses a preregistered mapping from observed retries/disagreement to coherence. It calls the clock, applies backoff, and stops after a declared no-progress threshold. The next experiment remains a recommendation. Evaluate whether fewer wasted calls are offset by more incorrect early stops.

### Worked scenario D — T234 phase-transition & epigenetic self-audit

An autonomous orchestrator loads `singularity_framework_manifest` to pin `genome_sha256`, invariants `I1`–`I5`, clauses `C1`–`C5`, and the six adaptive loci. After a batch of benchmarked tasks, it sends externally measured telemetry to `phase_transition_assess` to verify that neither internal semantic drift (`semantic_entropy_drift <= 0.05`) nor external reality mismatch (`causal_grounding_error <= 0.03`) nor complexity-weighted `Sevo` has degraded. When thermal load spikes (`power_watts > 250 W` or `thermal_load_ratio > 0.85`), it submits a protective `energy_throttling` delta with an independent `reviewer_id` to `epigenetic_step_evaluate`, logs the returned cryptographic ledger record (`genome_sha256`, `parent_epigenome_hash`, `rollback_snapshot_hash`, `validation_seed_epoch`, `causal_eval_digest`), and presents the updated advisory `runtime_controls` (`cpu_quota`, `gpu_quota`, `token_budget`) to the local human-controlled host runtime.

---

## 7. Runnable tool examples

Use these calls inside an initialized `ClientSession`. They use synthetic values; inspect `isError` before consuming results. The caller must have the relevant scope.

### Aggregate aligned hypotheses

```python
result = await session.call_tool(
    "kl_barycentre_aggregate",
    {
        "distributions": [[0.6, 0.3, 0.1], [0.4, 0.5, 0.1]],
        "weights": [0.5, 0.5],
        "max_iter": 50,
    },
)
```

Use the same class ordering and compatible normalization across sources. Do not describe the returned KL barycentre as a quantum simulation, a calibrated posterior or a proof of consensus correctness.

### Run a toy allocation

```python
result = await session.call_tool(
    "vtec_allocate",
    {
        "objective_kind": "sum",
        "u_max": [1.0, 1.0, 1.0],
        "constraints": {
            "s_assimilable": 2.0,
            "e_available": 2.0,
            "m_available": 2.0,
            "ecological_threshold": 2.0,
            "risk_acceptable": 2.0,
            "human_agency_min": 0.0,
        },
        "horizon": [20, 5],
        "lr": 0.05,
    },
)
```

### Estimate a declared computational workload

```python
result = await session.call_tool(
    "metabolism_cost_eval",
    {
        "num_qubits": 0,
        "num_gates": 10,
        "num_spikes": 100,
        "duration_s": 1.0,
        "delta_utility": 2.0,
        "delta_entropy_info": 1.0,
        "sevo_threshold": 1.5,
    },
)
```

### Assimilate the T234 framework & assess phase-transition readiness

```python
manifest = await session.call_tool(
    "singularity_framework_manifest",
    {"section": "stages"},
)

assessment = await session.call_tool(
    "phase_transition_assess",
    {
        "timescale_decoupling_ratio": 18.0,
        "autocatalytic_k": 1.45,
        "independent_validation_rate": 0.98,
        "semantic_entropy_drift": 0.015,
        "causal_grounding_error": 0.01,
        "net_verified_improvement": 0.04,
        "consecutive_verified_cycles": 4,
        "allopoietic_dependence": 0.85,
        "sevo": 2.3,
        "sevo_window_mean": 2.1,
        "thermal_load_ratio": 0.55,
        "independent_review_passed": True,
    },
)
```

### Evaluate one bounded Track-B epigenetic adaptation

```python
step = await session.call_tool(
    "epigenetic_step_evaluate",
    {
        "locus": "verification_depth",
        "delta": 0.10,
        "proposer_id": "external-agent-1",
        "reviewer_id": "independent-reviewer-1",
        "reviewer_approved": True,
        "semantic_entropy_drift": 0.01,
        "causal_grounding_error": 0.005,
        "causal_benchmark_delta": 0.03,
        "sevo": 2.4,
        "sevo_window_mean": 2.2,
        "power_watts": 115.0,
        "thermal_load_ratio": 0.52,
        "validation_seed_epoch": 1,
        "track": "B_sandbox",
    },
)
```

---

## 8. Evidence, evaluation and operational limits

### What the current evidence shows

- The repository test suite recorded **753 passed tests, 3 skipped (89.16% coverage)** on `main` (`6ef2e9a3`), with `ruff`, `black --check`, `mypy` (149 source files), `compileall`, and `python -O -m q_speace.economy.mcp_server --self-test` (all 13 stdio tools) passing cleanly.
- The reference HTTP agent (`python -m examples.mcp_connection_agent --local-demo --apply-delay`) passed **14/14 checks** across all 11 HTTP tools.
- Live authenticated verification against `https://q-speace-mcp.onrender.com/mcp` on **22 November 2026** passed **8/8 T234 Singularity assimilation & adversarial scenarios** (manifest assimilation, Stage 2 allopoietic assessment, hallucination-drift `E_causal` brake, complexity-weighted `Sevo` anti-farming brake, valid Track-B epigenetic step, DNA write-lock rejection, Track-A `A5` smuggling rejection, and protective thermal-overload `energy_throttling`).
- Protocol interoperability, boundary enforcement and tested rejection paths are demonstrated for this profile; domain effectiveness and production qualification are not.
- The T224 default controlled experiment remains a negative result for that policy: baseline 3/4 correct completions and 360 synthetic tokens; regulated 2/4 and 220. Lower token use accompanied worse completion and must not be presented as evidence that MCP regulation improves agents.

### Evaluate a proposed integration

1. Specify a fixed task/dataset, ground truth, input units and telemetry mapping.
2. Freeze policy thresholds, sample size, seeds, budgets and stopping rules before the comparison.
3. Compare the same tasks with a simple classical/domain baseline and a regulated condition. Include MCP/network/worker overhead.
4. Log version, seed, tool/arguments or protected input reference, output, actual usage, retries, stop reason and correct completion in a client-owned evidence store. Keep secrets and sensitive data out of logs.
5. Report accuracy/completion and cost together, confidence intervals where justified, and failed/negative results.
6. Follow **T217** before any host-system promotion: correction, simulation, isolated replica, confined prototype, independent review and selective integration. The candidate cannot approve itself.

### Deployment limits

- Render Free can suspend after inactivity. Cold starts add latency. Availability is not guaranteed.
- Sessions, rate counters and SQLite audit are local/ephemeral. Restarting loses service state; do not rely on it as an accounting ledger or durable audit archive.
- Session ownership is bound to authenticated tenant/issuer/subject; expired sessions are pruned automatically before checking the 4-session-per-principal limit (T231 hardening). This is not proof of multi-replica state isolation or complete OS sandboxing.
- Payloads are strictly parsed under RFC 8259 (`NaN`/`Infinity` rejected at parse time) and bounded to 64 KiB.
- Current deployed wall timeout is 20 seconds with one concurrent numerical worker. Worker processes are terminated on timeout; Linux workers also have CPU/address-space limits.
- Default request quota is 60/minute with burst 10; session cap is four per principal. Respect `429` and retry guidance.
- KL experiments are limited to 64 distributions of up to 256 entries and 100 iterations; VTEC to 64 dimensions and at most 100 iterations. Do not submit large datasets or confidential plant telemetry to this prototype.
- Server audit stores hashes, not full replay inputs. Encryption, independent checkpoints, canonical end-to-end replay and durable multi-replica accounting remain incomplete.
- JWT signing keys are pinned. Operator-reviewed configuration updates are required for signing-key rotation.
- No remote DAT mutations, Bridge actuation, arbitrary Python execution, GitHub writes, quantum-hardware execution or live industrial adapters are offered.

---

## 9. Troubleshooting

| Symptom | Check / response |
| --- | --- |
| `401 Unauthorized` | Token expired, wrong issuer/audience, ID token supplied, unpinned signing key or invalid signature. Obtain the proper access token; do not disable validation. |
| `403 Forbidden` | Missing tool scope or rejected `Host`/`Origin`. Verify grants and exact operator configuration. |
| Fewer than eleven tools | Discovery is filtered by the token scopes; this can be expected. |
| `404` with a session ID | Session is expired, lost after restart or belongs to another principal. Initialize a new authorized session. |
| `405` on `GET /mcp` | This profile does not provide a persistent GET event stream. Use Streamable HTTP `POST` requests with the supported SDK. |
| `429` / worker capacity exhausted | Respect retry timing; reduce concurrency and avoid retry loops. |
| `Tool isError=True` | Inspect schema, ranges, RFC 8259 JSON validity (`NaN`/`Infinity` forbidden) and computation limits. A tool error need not close the connection. Do not treat an error as a zero cost or a favorable gate result. |
| `epigenetic_step_evaluate` returns `accepted: false` (`isError=False`) | Expected governance refusal (e.g., `genome_write_lock_blocked`, `self_approval_prohibited`, `causal_grounding_error_exceeded`, `track_separation_violation`). Keep `rolled_back_to` and inspect `rejection_reasons`. |
| `worker_timeout` | Free-tier CPU is slow or work is too large. Reduce the request; the operator must review any bounded timeout change. |
| `503` / unavailable service | Cold start, deployment or audit-store failure. Bound retries and fall back to local/domain-safe behavior. |
| OAuth popup cannot register the client | This deployment has no dynamic client registration; use an operator-registered client or supported token adapter. |

---

## 10. Specifications and source

The deployed HTTP service runs from branch **`main`** (verified live runtime built from commit `6ef2e9a3` with operator-supplied Auth0 verifier configuration). Automatic deployment is disabled (`autoDeployTrigger: "off"`).

- [T225 remote MCP specification and T218 reuse matrix](https://github.com/rigeneproject/q_speace/blob/main/docs/T225_REMOTE_MCP_SERVICE_SPEC.md)
- [Detailed repository connection/deployment guide](https://github.com/rigeneproject/q_speace/blob/main/docs/T225_AGENT_CONNECTION_GUIDE_EN.md)
- [T234 Singularity phase-transition & genetic-epigenetic framework](https://github.com/rigeneproject/q_speace/blob/main/docs/T234_SINGULARITY_PHASE_TRANSITION_AND_EPIGENETIC_FRAMEWORK_SPEC.md)
- [T231 Vertical-slice contracts & MCP hardening](https://github.com/rigeneproject/q_speace/blob/main/docs/T231_VERTICAL_SLICE_AND_MCP_HARDENING_SPEC.md)
- [Manifesto v2.0 technical errata](https://github.com/rigeneproject/q_speace/blob/main/docs/PARADIGM_6_0_V2_0_ERRATA.md)
- [T218 Bridge specification](https://github.com/rigeneproject/q_speace/blob/main/docs/T218_QSPEACE_V0_BRIDGE_SPEC.md)
- [T223 local stdio adapter](https://github.com/rigeneproject/q_speace/blob/main/docs/T223_MCP_PRIMITIVE_ADAPTER_SPEC.md)
- [T208 evidence-first development](https://github.com/rigeneproject/q_speace/blob/main/docs/T208_DEVELOPMENT_GUIDELINES_SPEC.md)
- [T217 safe assimilation lifecycle](https://github.com/rigeneproject/q_speace/blob/main/docs/T217_SAFE_ASSIMILATION_LIFECYCLE_SPEC.md)
- [T224 controlled experiment](https://github.com/rigeneproject/q_speace/blob/main/docs/T224_MCP_REGULATION_EXPERIMENT_SPEC.md)
- [HTTP gateway, session handling and workers](https://github.com/rigeneproject/q_speace/tree/main/q_speace/remote_mcp)
- [Singularity phase-transition & epigenetic module](https://github.com/rigeneproject/q_speace/tree/main/q_speace/singularity)
- [Tool contracts and implementations](https://github.com/rigeneproject/q_speace/blob/main/q_speace/economy/mcp_server.py)
- [Reference MCP connection test agent](https://github.com/rigeneproject/q_speace/blob/main/examples/mcp_connection_agent.py)
- [Official Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk)

*This Wiki documents an experimental implementation and proposed applications. It does not claim certification, validated industrial benefit, planetary governance, consciousness or quantum speedup.*