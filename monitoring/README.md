# AI381 observability on Minikube

Run from the repository root inside the Codespace. Lab 6 used the `churn-api`
Service in namespace `churn` with label `app: churn-api` and port `http` (8000).
The inherited [Argo CD Application](../argocd/churn-api.yaml) targets `default`
and was not used for Lab 6. Helm manages the monitoring stack in `monitoring`.
The command below includes both the ServiceMonitor and the LLM gateway scrape
job, plus the six-panel dashboard. Repeat it after changing the values or dashboard.
See [prediction availability](SLO.md) for the Helm-managed alert and
[load testing](../loadtest/README.md) for the private k6 scenarios.

```bash
helm upgrade --install monitoring kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts --version 96.5.0 \
  --kube-context minikube -n monitoring --create-namespace \
  -f monitoring/values.yaml \
  -f monitoring/values-llm.yaml \
  --set-file 'extraManifests.churn.data.churn-api\.json=monitoring/churn-api.json' \
  --wait --timeout 8m --hide-notes
```

The chart generates a Grafana admin password in the monitoring-grafana Secret.
Keep it out of Git and screenshots. Prometheus retains two days of data on
ephemeral storage. The dashboard JSON uses the provisioned datasource UID
`prometheus`. Use the same UID if importing into another Grafana instance.

## Private Grafana access in Codespaces

The `app.github.dev` browser route returned HTTP 400 during Lab 6. The cause
remains unknown. Local access succeeded through two forwards. Keep port 3000
**Private** in the Codespaces **Ports** tab.

In the **Codespace**, forward the Grafana Service and leave the terminal open.

```bash
kubectl --context minikube -n monitoring port-forward --address 127.0.0.1 svc/monitoring-grafana 3000:80
```

On the **local machine**, run `gh codespace list` to find the Codespace name.
If the GitHub CLI lacks the `codespace` scope, run
`gh auth refresh -h github.com -s codespace` and retry. Replace the placeholder
with the name from the list and keep this second forward running.

```bash
gh codespace ports forward 3000:3000 -c '<codespace-name>'
```

Open [Grafana on localhost](http://localhost:3000) on the local machine and
sign in as `admin`. Retrieve the generated password in a private **Codespace**
terminal only when needed. Avoid recording or sharing it.

```bash
kubectl --context minikube -n monitoring get secret monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 --decode
echo
```

Search Dashboards for **AI381 · Churn API**. Stop both forwards with Ctrl+C
and remove the port in Codespaces when finished.

## Reading the panels

- Request rate, p95 and HTTP errors use two-minute windows across replicas.
  Health probes and scrapes are excluded. HTTP errors include validation
  failures (4xx) and server errors (5xx). Without requests there is no
  percentile or error denominator. With traffic but no errors the ratio is zero.
- The distribution shows estimated counts over the last five minutes.
  Each non-overlapping interval excludes its lower bound except the first,
  which includes zero. Adjacent cumulative bucket increases are subtracted.
  The final finite bound includes 1, so +Inf would duplicate observations.
  Prometheus extrapolation can produce fractional counts.
- With sparse traffic, zoom the dashboard to a window containing requests.
  New status counters need two scrapes for rate calculations. Scrapes run
  every 15 seconds. Check per-pod health in Grafana Explore with
  `up{namespace="churn",service="churn-api"}`, expecting a 1 per replica.
- The two LLM panels show generated tokens per second and p95 request latency.
  Check `up{job="llm-gateway"}` for a value of 1. Prometheus scrapes
  `host.minikube.internal:8001/metrics` every 15 seconds. Requests to the
  Option B container on port 8003 bypass the gateway and its counters.
