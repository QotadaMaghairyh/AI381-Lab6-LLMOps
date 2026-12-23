# Private prediction load test

The Codespace runs Grafana k6 outside the Minikube node. The loopback tunnel
goes to Traefik so it can distribute requests across the current ready
endpoints. Forwarding directly to the churn-api Service would pin a tunnel
to one pod. Run the test from the repository root.

For Linux amd64 the tested binary can be installed in a temporary directory
with the release asset digest checked before extraction.

```bash
tools=$(mktemp -d)
curl -fsSL --retry 2 -o "$tools/k6.tar.gz" https://github.com/grafana/k6/releases/download/v2.4.0/k6-v2.4.0-linux-amd64.tar.gz
echo "5a5ecf23529ccf93135bc7e5b0c1cd5126ecf5f2672e22eed1556a0ab74abb87  $tools/k6.tar.gz" | sha256sum -c - &&
  tar -C "$tools" -xzf "$tools/k6.tar.gz" --strip-components=1 k6-v2.4.0-linux-amd64/k6
"$tools/k6" version
```

Check Minikube, metrics-server, the HPA and the monitoring stack. Wait for
two ready replicas at low CPU before starting. Confirm network and disk
headroom. Use a separate terminal for the tunnel.

```bash
kubectl --context minikube get deploy,hpa
kubectl --context minikube top node
docker stats --no-stream minikube
df -h .
kubectl --context minikube -n gateway-system port-forward --address 127.0.0.1 svc/traefik 18080:8000
```

In the terminal containing the k6 binary path, run

```bash
out="$(git rev-parse --show-toplevel)/reports/loadtest/phase4-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$out"
set -o pipefail
"$tools/k6" run --no-usage-report --quiet --summary-export="$out/k6-summary.json" loadtest/predict.js 2>&1 | tee "$out/k6.log"
```

The test ramps from 2 to 20, 60, 100 and 120 requests/s over two minutes,
holds 120/s for 75 seconds, then ramps down for 15 seconds. Four valid
customer profiles are based on sample_request.json. The script caps concurrency
at 28 VUs and aborts on a sustained aggregate HTTP failure rate of at least
5% after the first 30 seconds. Check dropped iterations and actual throughput.

To reproduce the longer scaling profile on a host with enough headroom,
add `-e PROFILE=extended` after `run`. It targets 150 requests/s for three
minutes after the ramp. The full sequence takes 5m15s. The default profile
is shorter because the first long session lost its tunnel at ramp-down.
Keep the tunnel open until k6 exits and writes the summary.

In another terminal observe the HPA and ready pods. Use Ctrl+C to stop the
test early on resource pressure or persistent failures. Stop the tunnel
after testing. Leave the HPA to stabilize and record the eventual events.

```bash
kubectl --context minikube get hpa churn-api --watch
kubectl --context minikube get pods -l app=churn-api
kubectl --context minikube top pod -l app=churn-api
kubectl --context minikube describe hpa churn-api
kubectl --context minikube get events --field-selector involvedObject.name=churn-api,reason=SuccessfulRescale
```

The HPA compares average CPU with 60% of a 200m request, or 120m per pod.
Metrics-server samples at 60s in this lab. Allow several minutes for the
scale-down stabilization window after traffic stops. The Grafana panel
uses application latency, while k6 includes transport and Gateway latency.
See [monitoring](../monitoring/README.md) for private dashboard access.
