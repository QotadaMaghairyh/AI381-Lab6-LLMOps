# AI381 Lab 6 · LLMOps

This project uses the **official AI381 Lab 5 starter** for the churn model, training data and FastAPI service. The lab runs two to six replicas on Minikube. Traefik routes private traffic through the Kubernetes Gateway API. Argo CD Core reconciles the application from Git. Helm manages monitoring separately.

This independent [Lab 6 repository](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps) extends the completed Lab 5 stack with the **official AI381 Lab 6 starter**: a bilingual RAG agent, LLM gateway, evaluation scaffolding and monitoring panels. Work is on branch `lab6`. The planned setup is GitHub Codespaces, Ollama on CPU and Part 2 Option B: a GHCR image run with 2 vCPU and 4 GiB limits. Azure deployment is disabled. No Lab 6 benchmark or evaluation results have been recorded yet.

## Set up or resume the lab

Use a 4 CPU, 16 GiB Codespace with Docker, Minikube, kubectl, Helm and Python 3.12, opened on `lab6`. Run commands from the repository root. The inherited published Lab 5 churn image remains in use until a Lab 6 churn image is successfully published. Budget memory and disk for both Minikube and Ollama; the packaged LLM image is about 12 GB unpacked. Run heavy load tests and LLM benchmarks separately.

1. Check `minikube status`. Run this command only for a new or stopped profile.

   ```bash
   minikube start -p minikube --driver=docker --cpus=3 --memory=8192
   docker exec minikube nproc
   docker exec minikube cat /sys/fs/cgroup/memory.max
   ```

   On the lab host the CPU quota was unavailable. If all four CPUs (0–3) remain available, use `docker update --cpuset-cpus=0-2 minikube` and verify three CPUs and 8589934592 bytes.

2. On a new cluster follow [deployment and GitOps](deploy/README.md) for metrics-server, Gateway API CRDs, Traefik, the application and Argo CD Core. The [Application](argocd/churn-api.yaml) tracks `lab6` in the independent Lab 6 repository at path `deploy`. Publish that branch before applying the Application. Keep the existing [churn image](deploy/deployment.yaml) until a replacement is available; CI updates it only after a successful build, smoke test, scan and push.
3. Install [monitoring](monitoring/README.md) with the pinned chart and [six-panel dashboard](monitoring/churn-api.json): four preserved churn panels and two LLM panels. Keep forwarded ports **Private**. On a restart skip installation and wait for probes, scrapes and CPU samples to recover.

## LLM setup (CPU, Option B)

When ready to install and start the LLM components, create a virtual environment and use the CPU model selection:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt -r requirements-llm.txt
python -m llm.choose_model --cpu
docker compose -f llm/docker-compose.yml up -d
docker compose -f llm/docker-compose.yml logs model-pull
```

Wait for the model download to succeed. The CPU default is `qwen2.5:3b`; the gateway is `http://localhost:8001/v1`. For the agent's churn tool, run a direct service forward in another terminal:

```bash
kubectl --context minikube port-forward --address 127.0.0.1 svc/churn-api 8080:8000
```

This matches the agent's default `CHURN_API_URL=http://localhost:8080` and avoids the Gateway's required Host header. Use `MLFLOW_TRACKING_URI` for your tracking server when tracing is configured. Read the comments in [llm/agent.py](llm/agent.py) and the bilingual [knowledge base](llm/docs/) before running the agent.

To scrape the gateway, repeat the pinned Helm command in [monitoring/README.md](monitoring/README.md), adding `-f monitoring/values-llm.yaml` after `-f monitoring/values.yaml`. Retain the `--set-file` dashboard argument. Verify that `host.minikube.internal:8001` is reachable from Minikube in the Codespace; the LLM panels need gateway traffic and successful scrapes.

The [Option B workflow](.github/workflows/llm-image.yml) builds the CPU LLM image and publishes its actual commit-based tag to the Actions summary. After a successful run, use that published reference:

```bash
export LLM_IMAGE='<published image reference from the successful llm-image run>'
docker run -d --name ai381-llm --cpus 2 --memory 4g --restart unless-stopped -p 8003:11434 "$LLM_IMAGE"
```

Benchmark the cloud-equivalent container at `http://localhost:8003/v1` with `python -m llm.benchmark --base-url http://localhost:8003/v1 --model qwen2.5:3b`. Run it separately from the regular CPU model to avoid resource contention. Record only measured results; the inherited AKS estimate in `COST.md` is Lab 5 evidence, not an Option B price or benchmark.

The [LLM evaluation workflow](.github/workflows/llm-eval.yml) runs unit tests on relevant pushes and pull requests. Until `llm/eval/golden.jsonl` is authored, model startup and evaluation are explicitly skipped with a notice. The example file is a format sample. The later golden set needs at least 20 questions, including 5 Arabic questions. When present, CI evaluates `rag` and `refusal` questions; tool questions require the local churn API. Leave `LLM_BASE_URL` unset in repository secrets for Option B's CI-hosted Ollama fallback.

The [Azure workflow template](.github/workflows/llm-deploy.yml.disabled) is retained with a `.disabled` suffix, outside GitHub's workflow discovery. It requires deliberate restoration and configuration, including its unfinished login action pin, before any future use.

## Check the live application

```bash
kubectl --context minikube rollout status deployment/churn-api --timeout=180s
kubectl --context minikube get pods,svc,hpa,gateway,httproute
kubectl --context minikube -n argocd get application churn-api
kubectl --context minikube -n gateway-system port-forward --address 127.0.0.1 svc/traefik 18080:8000
```

From another terminal, send a sample through the Gateway. Stop the forward with Ctrl+C afterward.

```bash
curl -fsS -H 'Host: churn.test' http://127.0.0.1:18080/health
curl -fsS -H 'Host: churn.test' -H 'Content-Type: application/json' --data @sample_request.json http://127.0.0.1:18080/predict
curl -fsS -H 'Host: churn.test' http://127.0.0.1:18080/metrics | grep '^http_requests_total'
```

## Delivery and evidence

- [CI](.github/workflows/ci.yml) tests pull requests targeting `main` or `lab6`. Relevant pushes to either branch build and smoke-test the churn image, scan with Trivy and publish the full source SHA to this repository's GHCR package. A job serialized per branch advances that branch's deployment tag. Manifest-only pushes skip the build. Argo CD tracks `lab6`, auto-syncs and self-heals, leaving replicas to the [CPU HPA](deploy/hpa.yaml). [Training gate](.github/workflows/train-gate.yml) retains the starter MLflow checks and restores registry artifacts from the target branch. Repository Actions permissions, package access and branch rules must allow these jobs; Lab 5 repository settings do not transfer automatically.

The following evidence and measurements are preserved from the completed Lab 5 repository:

- [Successful release](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/actions/runs/50071899418) → [image update](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/c54af5b94177c150f5792bad6451767f788270d6) → [bad readiness path](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/a5eafe85a2204e6838a80f529d67eb66b2c861f5) → [Git revert](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/d703ba33b13fb971daee5b0d2564636cc3091821). The old replicas stayed ready during the failed rollout.
- [Private Grafana access](monitoring/README.md) and [k6 instructions](loadtest/README.md). The extended run scaled 2 → 3 → 6 before interruption during ramp-down. The separate confirmation completed 17,786 requests with 34 dropped iterations. The HPA eventually returned to two.
- [Prediction SLO and alert](monitoring/SLO.md). The 99% rolling 30-day target spans more than the lab's two-day retention. The short warning fired and recovered during a controlled drill.
- [Offline drift analysis](drift/README.md) and [Evidently HTML](drift/drift.html) cover synthetic inputs. Download the HTML to view it locally. [COST.md](COST.md) estimates monthly AKS costs using observed lab usage and pricing assumptions.
