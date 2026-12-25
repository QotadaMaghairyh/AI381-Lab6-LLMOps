# Prediction availability

Lab 6 monitors the `churn-api` Service in namespace `churn`. The ServiceMonitor and alert rule run in the `monitoring` namespace.

**Objective.** At least 99% of eligible prediction requests succeed in each rolling 30-day window. The error budget is 1% of eligible requests, or 100 failures per 10,000 requests. This budget is request-based. It does not imply a fixed number of downtime minutes.

**SLI.** Count completed responses for the application's prediction endpoint. A 2xx is good, a 5xx is bad. The denominator is their sum. Exclude client 4xx responses, including malformed inputs and 422 validation failures. The contract does not expect redirects. A zero denominator or missing series means no measurement. The success fraction in PromQL is

```promql
(
  sum(increase(http_requests_total{namespace="churn",service="churn-api",path="/predict",status=~"2.."}[30d]))
  or vector(0)
)
/
(
  sum(increase(http_requests_total{namespace="churn",service="churn-api",path="/predict",status=~"[25].."}[30d])) > 0
)
```

Evaluate increases per counter before summing across pods to handle resets. A missing success counter with recorded failures means zero successes. Check scrape completeness independently before interpreting this ratio. Counters are created on first observation, and changes before the first scrape can be missed. The API exposes path and status without method or request validity. The proxy for valid POSTs assumes that eligible responses on /predict belong to that operation. This middleware cannot see requests lost upstream, timeouts before a response or uncaught exceptions that bypass it. Production measurement needs edge or client telemetry covering those failures and at least 30 days of reliable data. Minikube keeps two days of ephemeral samples. This exercise cannot certify 30-day compliance.

## Lab warning

Helm installs ChurnPredictionAvailabilityLow from the additionalPrometheusRulesMap in values.yaml. Use the existing [pinned upgrade command](README.md). Every 15 seconds, the rule checks whether the 5xx fraction over two minutes exceeds 1% for 30 seconds. It requires an estimated 20 or more eligible responses in the window and every currently discovered target up. No 5xx series, no traffic or no discovered targets cannot trigger the warning. Missing targets need independent monitoring. The warning indicates a short-term error budget burn above the sustainable rate. A brief warning does not establish a monthly breach. The dashboard's broader HTTP error panel includes 4xx and other paths.

```bash
kubectl --context minikube -n monitoring get prometheusrule monitoring-kube-prometheus-churn-availability
kubectl --context minikube get --raw '/api/v1/namespaces/monitoring/services/http:monitoring-kube-prometheus-prometheus:9090/proxy/api/v1/rules?type=alert' |
  jq '.data.groups[].rules[] | select(.name=="ChurnPredictionAvailabilityLow")'
kubectl --context minikube get --raw '/api/v1/namespaces/monitoring/services/http:monitoring-kube-prometheus-alertmanager:9093/proxy/api/v2/alerts' |
  jq '[.[] | select(.labels.alertname=="ChurnPredictionAvailabilityLow")]'
```

Alertmanager receipt is the delivery check. No external notification receiver is configured for this exercise.

## Historical Lab 5 failure drill

The steps below describe the original Lab 5 repository and its Argo CD deployment in `default`. They do not apply to the Lab 6 Codespace. Use the read-only rule and Alertmanager checks above for Lab 6.

Use only in the private Minikube lab with no other test running. Allow the
previous traffic to clear the two-minute window. Start from a clean, current
main. Review `git show cb0dc06 -- deploy/deployment.yaml` before replaying.
The drill commit replaces the container startup command on the same image.
For five minutes after each pod starts it returns 503 only after schema
validation and only with `X-AI381-Drill: unavailable`. Ordinary predictions
continue to use the model. Revert even if the test fails or the timer expires.

1. Cherry-pick the drill change, save its new SHA, then push normally.

```bash
git cherry-pick cb0dc06e8087c2f36606712f50b37a29ff57cf2d
drill=$(git rev-parse HEAD)
git push origin HEAD:main
```

2. Wait for the Application to show that SHA and the Deployment to roll out.
   Then initialize the counters on each ready pod, wait a scrape and send
   60 ordinary and 30 marked valid calls through the ClusterIP Service.

```bash
kubectl --context minikube -n argocd wait application/churn-api \
  --for="jsonpath={.status.sync.revision}=$drill" --timeout=150s
kubectl --context minikube rollout status deployment/churn-api --timeout=150s
ips=$(kubectl --context minikube get pods -l app=churn-api -o json |
  jq -r '.items[] | select(.metadata.deletionTimestamp==null and .status.containerStatuses[0].ready==true) | .status.podIP')
kubectl --context minikube exec -i deploy/churn-api -- python -u -c "$(cat loadtest/availability.py)" $ips < sample_request.json
```

3. Poll the rule and Alertmanager commands above while the test runs. After
   recording firing and receipt, restore the original deployment via Git.
   In case of unexpected behavior revert immediately.

```bash
git revert --no-edit "$drill"
git push origin HEAD:main
kubectl --context minikube -n argocd wait application/churn-api \
  --for="jsonpath={.status.sync.revision}=$(git rev-parse HEAD)" --timeout=150s
kubectl --context minikube rollout status deployment/churn-api --timeout=150s
```

4. Verify marked and unmarked sample requests now return 200. Allow the
   two-minute failure window to drain. Confirm the rule returns to inactive,
   Alertmanager no longer has the alert, scrapes are up and Argo CD is healthy.
   A terminating pod can briefly fail a scrape and suppress this rule.
   Check for at least 20 eligible requests and zero failures in the same
   window before declaring recovery. Wait for fresh metrics-server samples
   after replacement and allow HPA scale-down to proceed normally.
