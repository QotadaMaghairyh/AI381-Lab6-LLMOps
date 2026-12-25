# AI381 Lab 6 · LLMOps

Lab 6 extended the Lab 5 Churn API with a bilingual retrieval-augmented agent, a churn prediction tool, input guardrails and an LLM gateway. The experiments ran in GitHub Codespaces on four CPU cores with approximately 16 GB RAM and no NVIDIA GPU. Both the Ollama baseline and the Part 2 Option B container ran inside the Codespace. The physical laptop provided local access to Grafana.

We benchmarked `qwen2.5:3b` at concurrency 1 and 4, evaluated the agent in English and Arabic, and monitored Churn and LLM traffic in Grafana. [COST.md](COST.md#ai381-lab-6--llm-inference-cost-analysis) records the measured throughput, time to first token and API readiness, plus estimated serving costs. No Azure resources were provisioned.

## Set up or resume the lab

Use a Codespace with Docker, Minikube, kubectl, Helm and Python 3.12. Run commands from the repository root on the revision containing the Lab 6 integration. The packaged LLM image is about 12 GB unpacked. Run heavy load tests and LLM benchmarks separately.

1. Check `minikube status`. Run this command only for a new or stopped profile.

   ```bash
   minikube start -p minikube --driver=docker --cpus=3 --memory=8192
   docker exec minikube nproc
   docker exec minikube cat /sys/fs/cgroup/memory.max
   ```

   On the lab host the CPU quota was unavailable. If all four CPUs (0–3) remain available, use `docker update --cpuset-cpus=0-2 minikube` and verify three CPUs and 8589934592 bytes.

2. Lab 6 used the published Lab 5 Churn image in namespace `churn`. The inherited [Argo CD Application](argocd/churn-api.yaml) targets `default` and was not used for this deployment. On a fresh Minikube cluster, create the namespace and apply the [Deployment](deploy/deployment.yaml) and [Service](deploy/service.yaml) directly.

   ```bash
   kubectl --context minikube create namespace churn
   kubectl --context minikube -n churn apply -f deploy/deployment.yaml -f deploy/service.yaml
   ```

3. Install [monitoring](monitoring/README.md) with the pinned chart and [six-panel dashboard](monitoring/churn-api.json) covering four Churn and two LLM panels. Keep forwarded ports **Private**. On a restart, wait for probes and scrapes to recover.

## CPU baseline and Churn tool

Create a virtual environment and select the CPU model inside the Codespace.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt -r requirements-llm.txt
python -m llm.choose_model --cpu
docker compose -f llm/docker-compose.yml up -d
docker compose -f llm/docker-compose.yml logs model-pull
```

After the model download completes, use `python -m llm.benchmark --base-url http://localhost:8001/v1 --model qwen2.5:3b` for the baseline. For the agent's churn tool, keep a direct Service forward running in another Codespace terminal.

```bash
kubectl --context minikube -n churn port-forward --address 127.0.0.1 svc/churn-api 8080:8000
```

This matches the agent's default `CHURN_API_URL=http://localhost:8080` and avoids the Gateway's required Host header. Use `MLFLOW_TRACKING_URI` for your tracking server when tracing is configured. Read the comments in [llm/agent.py](llm/agent.py) and the bilingual [knowledge base](llm/docs/) before running the agent.

The [monitoring instructions](monitoring/README.md) include the LLM scrape configuration and the GitHub CLI workaround for Grafana. The LLM panels require traffic through the gateway and successful scrapes of `host.minikube.internal:8001`.

## Part 2 Option B in Codespaces

Run the [published CPU image](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps/actions/runs/51331390646) separately from the baseline to avoid resource contention. The benchmark uses the instructor's reference rate of $0.216/hour to estimate the cost per million generated tokens.

```bash
export LLM_IMAGE='ghcr.io/qotadamaghairyh/ai381-lab6-llmops-llm:656b9e5'
docker run -d --name ai381-llm --cpus 2 --memory 4g --restart unless-stopped -p 8003:11434 "$LLM_IMAGE"
```

Once the API is ready, run the cloud-equivalent benchmark in the Codespace.

```bash
python -m llm.benchmark --base-url http://localhost:8003/v1 --model qwen2.5:3b --cost-per-hour 0.216
```

## Golden set and evaluation gate

The [golden set](llm/eval/golden.jsonl) contains 20 unique questions, 15 in English and 5 in Arabic. The full Codespaces evaluation included 16 retrieval questions, 2 prompt-injection refusals and 2 tool calls. With the gateway on port 8001 and the Churn forward on 8080, `python -m llm.eval.run_eval` scored 85% exact match and 95% on the LLM judge.

The [evaluation workflow](.github/workflows/llm-eval.yml) requires the golden set and fails if it is missing. CI runs unit tests and evaluates the 18 `rag` and `refusal` questions because the runner cannot reach the Churn API in the Codespace. Both aggregate exact match and judge scores must reach **0.75**. Leave `LLM_BASE_URL` unset in repository secrets for CI-hosted Ollama.

- [PR #1 passed at 0.75](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps/actions/runs/51838831234).
- [PR #2 intentionally failed at 0.99](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps/actions/runs/51839947285). Keep this negative test unmerged.
- [PR #3 passed at 0.75](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps/actions/runs/51847073890) with 26 unit tests passing, 83.33% exact match and a 94.44% judge score.

## Check the live application

```bash
kubectl --context minikube -n churn rollout status deployment/churn-api --timeout=180s
kubectl --context minikube -n churn get pods,svc -l app=churn-api
```

With the Churn Service forward running, check the API from another Codespace terminal.

```bash
curl -fsS http://127.0.0.1:8080/health
curl -fsS -H 'Content-Type: application/json' --data @sample_request.json http://127.0.0.1:8080/predict
curl -fsS http://127.0.0.1:8080/metrics | grep '^http_requests_total'
```

## Delivery and evidence

The [Churn workflow](.github/workflows/ci.yml) tests pull requests targeting `main` or `lab6`. On relevant pushes, it updates the deployment tag only after a successful image publication. The [Lab 6 Churn publish attempt](https://github.com/QotadaMaghairyh/AI381-Lab6-LLMOps/actions/runs/51331390645) passed the build, smoke test and scan before GHCR denied publication. The cause remains unresolved.

The [Azure workflow template](.github/workflows/llm-deploy.yml.disabled) remains disabled for Option B. The [training gate](.github/workflows/train-gate.yml) and [GitOps instructions](deploy/README.md) accompany the following Lab 5 evidence.

- [Successful release](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/actions/runs/50071899418) → [image update](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/c54af5b94177c150f5792bad6451767f788270d6) → [bad readiness path](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/a5eafe85a2204e6838a80f529d67eb66b2c861f5) → [Git revert](https://github.com/QotadaMaghairyh/AI381-Lab5-Kubernetes/commit/d703ba33b13fb971daee5b0d2564636cc3091821). The old replicas stayed ready during the failed rollout.
- [Private Grafana access](monitoring/README.md) and [k6 instructions](loadtest/README.md). The extended run scaled 2 → 3 → 6 before interruption during ramp-down. The separate confirmation completed 17,786 requests with 34 dropped iterations. The HPA eventually returned to two.
- [Prediction SLO and alert](monitoring/SLO.md). The 99% rolling 30-day target spans more than the lab's two-day retention. The short warning fired and recovered during a controlled drill.
- [Offline drift analysis](drift/README.md) and [Evidently HTML](drift/drift.html) cover synthetic inputs. Download the HTML to view it locally. [COST.md](COST.md) estimates monthly AKS costs using observed lab usage and pricing assumptions.
