# Incident Response Copilot

A multi-agent LLM system for Kubernetes incidents. It reads metrics and logs,
searches runbooks and past incidents for a likely root cause, proposes a fix for
a human to review, and writes a postmortem. It never applies a fix itself.

> **Status: work in progress, not yet functional.** Every stage is wired
> together and the pipeline runs end to end, but in the 11 recorded evaluation
> runs it never identified the fault that had been injected. See
> [Evaluation](#evaluation) and [Known issues](#known-issues).

## How it works

```mermaid
flowchart TD
    chaos["Chaos injector"] -->|breaks| app["Target app: Flask API + MySQL"]
    app -->|metrics and logs| obs["Prometheus + Loki"]
    obs --> triage["1. Triage agent"]
    triage -->|symptom summary| inv["2. Investigator agent"]
    kb[("Knowledge base: runbooks + incidents")] --> inv
    inv --> critic["3. Critic agent"]
    critic -->|"unsupported or low confidence: one retry"| inv
    critic -->|root cause| fix["4. Fix proposer agent"]
    kb --> fix
    fix --> safety{"Safety check in Python"}
    safety -->|safe| report["5. Reporter agent"]
    safety -->|unsafe| stop["Run stops with an error"]
    report --> md["Postmortem in reports/"]
    safety -->|"safe: incident record"| kb
```

| Step | Input | Tools | Output |
|---|---|---|---|
| [Triage](agents/triage/triage_agent.py) | A request to check a namespace | PromQL and LogQL queries | Service, severity, symptom summary |
| [Investigator](agents/investigator/investigator_agent.py) | Symptom summary | Knowledge base search | Up to 3 ranked root causes with confidence |
| [Critic](agents/investigator/critic_agent.py) | Symptom, evidence, top cause | None | Supported or not, plus a better search query |
| [Fix proposer](agents/fix_proposer/fix_proposer_agent.py) | Root cause | Knowledge base search, safety check | Fix steps, optional YAML, rationale |
| [Reporter](agents/reporter/reporter_agent.py) | Results of the earlier steps | None | Markdown postmortem |

Three ideas shape the design:

- **Evidence first.** The investigator is told to rely on retrieved runbooks and
  incidents, and a separate critic checks the top answer. If the critic rejects
  it, or confidence is below 0.6, the investigator gets one more try
  ([reflection_loop.py](agents/investigator/reflection_loop.py)).
- **Propose, never execute.** The model must call a rule-based
  [safety check](agents/fix_proposer/safety_policy.py), and Python runs the same
  check again on the final answer instead of trusting the model.
- **Memory.** Each finished incident is added to the history file and the vector
  store, so later runs can retrieve it
  ([incident_writer.py](agents/reporter/incident_writer.py)).

All agents use Google ADK with `gemini-3.5-flash-lite` through LiteLLM. Search
uses Chroma with `gemini-embedding-001` embeddings.

## Repository layout

| Path | Contents |
|---|---|
| `00-namespaces.yaml` to `03-rolebinding.yaml` | Namespaces and a read-only service account |
| [agents/](agents/) | The five agents, their tools, and the shared decision logger |
| [knowledge_base/](knowledge_base/) | 6 runbooks and the incident history (18 seed incidents, 11 added by evaluation runs) |
| [target-app/](target-app/) | The app that gets broken: a Flask API and MySQL 8.0 |
| [chaos-injector/](chaos-injector/) | Fault scenarios: `pod_crash`, `memory_leak`, `db_connection_exhaustion` |
| [eval/](eval/) | End-to-end pipeline runner, recorded runs, and metrics |

Created at runtime and gitignored: `knowledge_base/chroma_db/`, `reports/`, `logs/`.

## Setup

You need:

- Python 3.11 or newer (the pinned `litellm` fails to import on 3.10)
- A local Kubernetes cluster you can safely break, with `kubectl` pointing at it
- Prometheus and Loki collecting from that cluster. This repo does not include
  their installation.
- A Gemini API key

These steps are derived from the code and manifests. They have not been tested
on a fresh machine.

**1. Install dependencies and set the key**

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export GEMINI_API_KEY=...
```

**2. Create the namespaces, permissions, and database secret**

```bash
kubectl apply -f 00-namespaces.yaml -f 01-serviceaccount.yaml -f 02-role.yaml -f 03-rolebinding.yaml
kubectl create secret generic mysql-secret -n incident-copilot \
  --from-literal=MYSQL_ROOT_PASSWORD=changeme \
  --from-literal=MYSQL_DATABASE=appdb
```

`changeme` is hardcoded in the chaos scripts, so another password will not work
with them. Use this only on a disposable local cluster.

**3. Build and deploy the target app**

```bash
docker build -t incident-copilot/api-service:v1 target-app
# Load the image into your cluster, because the deployment never pulls it:
#   minikube image load incident-copilot/api-service:v1
#   kind load docker-image incident-copilot/api-service:v1
kubectl apply -f target-app/mysql-statefulset.yaml -f target-app/api-deployment.yaml
```

**4. Forward the ports**, each in its own terminal

| Service | Address the code expects |
|---|---|
| Prometheus | `localhost:9090` |
| Loki | `localhost:3100` |
| api-service | `localhost:5000` |
| MySQL | `localhost:3306` |

```bash
kubectl port-forward -n incident-copilot svc/api-service 5000:5000
kubectl port-forward -n incident-copilot svc/mysql 3306:3306
# Prometheus and Loki: service names depend on how you installed them
```

Only the api-service forward is restarted automatically. If Prometheus or Loki
is unreachable, the pipeline still runs and records a meaningless result.

**5. Build the vector store.** This is required before the investigator, fix
proposer, or pipeline can even be imported.

```bash
python agents/investigator/ingest.py
```

## Usage

Trigger one fault, without running the agents:

```bash
python chaos-injector/cli.py --scenario memory_leak --target api-service --duration 60
```

Run one scenario through the whole pipeline, 4 times:

```bash
python eval/build_golden_dataset.py --scenario pod_crash
```

> This injects real faults (`pod_crash` deletes a pod), calls the Gemini API, and
> appends to both `eval/golden_dataset.jsonl` and the incident history.

Compute the metrics from the recorded runs (no key or cluster needed):

```bash
python eval/compute_metrics.py
```

The evaluation harness is currently the only way to run the full pipeline. There
is no alert webhook, service, or UI yet.

## Tests

These run without a cluster or an API key, but still need the installed
dependencies:

```bash
python -m pytest agents/common eval/test_compute_metrics.py \
  agents/fix_proposer/test_safety_policy.py \
  agents/investigator/test_runbooks.py \
  agents/investigator/test_incident_history.py \
  agents/reporter/test_incident_writer.py
```

Current result: 18 pass and 2 fail. Both failures are real: evaluation runs
wrote incidents with the scenario `unknown`, which the history tests reject.

The remaining tests need a cluster, a Gemini key, or both. Be careful with two of
them: `test_retrieval.py` rebuilds the real vector store, and
`test_reporter_agent.py` adds test incidents to the real history file.

## Evaluation

The harness injects a known fault, runs the pipeline, and compares the answer
with the truth. Results over the 11 recorded runs (6 `pod_crash`,
3 `db_connection_exhaustion`, 2 `memory_leak`):

| Metric | Value |
|---|---|
| Correct cause in top 3 | 0.0 |
| Correct cause ranked first | 0.0 |
| Hallucination rate | 0.0 |
| Fix relevance | 0.182 |
| Reflection triggered | 0.636 |

The hallucination and fix scores look better than they are. In 10 runs the only
answer was `unknown`, which counts as grounded because earlier `unknown` results
had been saved to the knowledge base. Both "relevant" fixes matched only the word
`leak` in the endpoint name `/debug/leak`. In the last 4 runs, Prometheus and Loki
were unreachable.

## Known issues

**Blocking correct diagnosis**

- The faults are probably too mild to detect. For example, the database scenario
  opens 20 connections, while MySQL 8.0 allows 151 by default.
- Triage has little to work with. Its prompt suggests only basic queries, it
  cannot fetch a metric's history, and it has no access to Kubernetes events or
  pod status.
- Failed diagnoses are saved to the knowledge base and then retrieved as evidence.
- Monitoring outages are treated as a diagnosis instead of stopping the run.

**Safety**

- The safety check is a short blocklist and is easy to miss. It accepts
  `kubectl delete ns`, `kubectl delete deployment`, and `TRUNCATE TABLE`, among
  others. Review every proposal; do not automate execution on top of it.
- The restricted service accounts exist but are not used. The chaos scripts run
  with your own kubeconfig permissions.

**Records and logging**

- The reporter receives the service name where the severity should be.
- Investigator and critic log entries are not linked to their incident, and token
  counts and costs are always logged as 0.
- "Fix Applied" in reports and history means *proposed*. Nothing was applied.
- If embedding fails during write-back, the history file and vector store end up
  out of sync.

## Next steps

1. Make each fault clearly visible in metrics or logs, and check that before
   running any agent.
2. Give triage range queries and read-only access to events and pod status.
3. Stop the run when monitoring is unreachable.
4. Save only confirmed incidents, and remove the `unknown` entries.
5. Re-run the evaluation, then improve the metrics and safety policy.

A local model has been chosen to replace Gemini, but the code does not use it
yet: `qwen3.5:4b` with thinking off and `qwen3-embedding:0.6b` at a 2k context,
both through Ollama. The choice rests on a test with made-up tool data, not on
real incidents. The model passed the bar fixed beforehand only on a test that was
changed after its first round, and only after one scoring rule was relaxed once
the results were known (35 of 45 before, 39 after; the bar was 36). The test and
its data are not in this repository. Doubtful diagnoses are to be retried locally
with thinking on rather than sent to Gemini. Gemini is meant to stay selectable
per agent; no such setting exists yet. Before the local model can run the critic,
its replies have to be constrained to a schema: about a third of them could not
be read.

The two main goals, neither built yet:

- Run the whole project inside a cluster, with a Helm chart for each agent. The
  agents are currently functions in one Python process, so each first needs to be
  runnable on its own.
- A CI/CD pipeline that validates changes, starting with the offline tests once
  the two failing ones are fixed.
