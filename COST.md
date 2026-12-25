# AI381 Lab 5 · Monthly AKS estimate

**$328.39 baseline · $330.64 busier month** in USD, East US, pay-as-you-go, before tax. Rates retrieved 2026-12-18. These are planning estimates for a nonproduction equivalent of the lab. No Azure resources were created or benchmarked.

## What the lab measured

- [Deployment](deploy/deployment.yaml) requests 200m CPU and 256 MiB per replica, with limits of 1 CPU and 512 MiB. The [HPA](deploy/hpa.yaml) targets 60% of requested CPU, or 120m per pod. Phase 4 observed 2 → 6 → 2 replicas. Aggregate requests rose from 0.4 CPU and 512 MiB to 1.2 CPU and 1,536 MiB.
- Phase 4 sampled 257–279m per API pod at six replicas. Node CPU reached 2,097m. The Minikube container reached 4.052 GiB during that run. Final node usage was 235m and 3,692 MiB. These are separate samples on a local cluster.
- Phase 3 measured 61m and 730 MiB across monitoring pods. This stack is already included in the cluster footprint. [Helm values](monitoring/values.yaml) configure 15-second API scrapes and two days of Prometheus retention.

## Capacity and traffic assumptions

East US gives a single US pricing reference for a hypothetical colocated client. Actual user geography, latency, quota and data residency need review. Use one single-zone Linux [system pool](https://learn.microsoft.com/en-us/azure/aks/use-system-pools) shared with the lab workloads, with two [Standard_D4as_v5 nodes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dasv5-series?tabs=sizebasic) at 4 vCPU and 16 GiB each. Two meets the system pool minimum. Non-burstable CPUs accommodate sustained inference. The 8 vCPU and 32 GiB gross capacity leaves room for AKS reservations, per-node agents, Traefik, Argo CD Core, monitoring and rolling replacements. The series has no temporary disk, so price a [128 GiB P10](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types) managed OS disk per node.

Run both nodes for 365 × 24 / 12 = 730 hours. Assume the baseline stays at two replicas. A busier month has 120 hours at six replicas (6 hours × 20 days) and 610 hours at two. At the observed CPU use the existing pool plausibly handles both. HPA adds pods without adding VM hours. Verify allocatable capacity and scheduling under AKS load before relying on this sizing, especially during failures.

Keep predictions, dashboards and scraping inside the same VNet and zone. Assume an existing private client, ClusterIP services and no Azure load balancer. Use one dedicated Standard [user-assigned NAT gateway](https://learn.microsoft.com/en-us/azure/aks/egress-outboundtype) with one static IPv4 for outbound connections only. Budget 10 GB outbound and 20 GB return for Git, updates and image pulls. Allow 30 GB out and 50 GB return in a busier month with more updates and artifact transfers. These are independent allowances. If only internal predictions increase, the estimate stays at $328.39.

## Monthly calculation

Links on billable rows open the filtered [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices). Select USD Consumption, East US except the commercial Global NAT meters. Exclude Spot, Windows, low-priority, Cloud Services and government variants.

| Component | Unit price and calculation | Baseline USD | Busy USD |
|---|---|---:|---:|
| [VMs][vm] | Virtual Machines Dasv5 Series, D4as v5, 2 × 730 h × $0.172/h | 251.12 | 251.12 |
| [AKS Free](https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/) | 1 cluster × 730 h × $0/h, no control-plane SLA | 0.00 | 0.00 |
| [OS disks][disk] | Premium SSD Managed Disks, P10 LRS, 2 × $19.71/month | 39.42 | 39.42 |
| [Standard Gateway][nat] | 730 h × $0.045/h | 32.85 | 32.85 |
| [Standard IPv4 Static Public IP][ip] | 730 h × $0.005/h | 3.65 | 3.65 |
| [NAT data processed][nat] | (out + return) × $0.045/GB, 30 or 80 GB | 1.35 | 3.60 |
| [Internet bandwidth][egress] | Microsoft global network, inbound free, max(out − 100, 0) × $0.087/GB within the next tier | 0.00 | 0.00 |
| Monitoring | Self-hosted kube-prometheus-stack 96.5.0 including Grafana and Alertmanager, no paid ingestion or separate volumes | 0.00 | 0.00 |
| [GHCR](https://docs.github.com/en/billing/concepts/product-billing/github-packages) | Existing container image storage and transfer currently free, no ACR | 0.00 | 0.00 |
| **Total** | **$327.04 fixed + NAT processing + billable internet egress** | **328.39** | **330.64** |

[NAT processing](https://azure.microsoft.com/en-us/pricing/details/azure-nat-gateway/) covers both directions of outbound connections. [Internet egress](https://azure.microsoft.com/en-us/pricing/details/bandwidth/) is a separate charge. Assume the full 100 GB monthly allowance remains available. At 150 GB out and 50 GB return the total would be $327.04 + $9.00 + $4.35 = **$340.39**.

## Controls and exclusions

- A third full-month node adds 730 × $0.172 + $19.71 = **$145.27** before traffic. Keep two for the lab and measure pending pods before expanding. Production would warrant separate pools, zone redundancy and a control-plane SLA. The application SLO alone provides no infrastructure guarantee.
- Stop compute during unused lab hours if downtime is acceptable. Budget for retained disks, NAT and IP while allocated. Cache images to reduce repeated transfers, with an explicit refresh policy for security updates.
- Short retention on node storage can lose metrics on replacement. Price durable volumes, backups or managed monitoring separately if required. Excludes VPN, peering, private endpoints, dedicated client infrastructure, cross-region transfers, upgrade surge hours, paid support, CI minutes, reservations, credits and taxes. Confirm actual traffic, storage growth and subscription pricing before budgeting.

[vm]: https://prices.azure.com/api/retail/prices?%24filter=armRegionName+eq+%27eastus%27+and+priceType+eq+%27Consumption%27+and+serviceName+eq+%27Virtual+Machines%27+and+armSkuName+eq+%27Standard_D4as_v5%27
[disk]: https://prices.azure.com/api/retail/prices?%24filter=armRegionName+eq+%27eastus%27+and+priceType+eq+%27Consumption%27+and+serviceName+eq+%27Storage%27+and+meterName+eq+%27P10+LRS+Disk%27
[nat]: https://prices.azure.com/api/retail/prices?%24filter=priceType+eq+%27Consumption%27+and+contains%28productName%2C+%27NAT+Gateway%27%29
[ip]: https://prices.azure.com/api/retail/prices?%24filter=armRegionName+eq+%27eastus%27+and+priceType+eq+%27Consumption%27+and+serviceName+eq+%27Virtual+Network%27+and+contains%28meterName%2C+%27IPv4%27%29
[egress]: https://prices.azure.com/api/retail/prices?%24filter=armRegionName+eq+%27eastus%27+and+priceType+eq+%27Consumption%27+and+serviceName+eq+%27Bandwidth%27

---

# AI381 Lab 6 · LLM inference cost analysis

## Environment and benchmark results

Both benchmarks used `qwen2.5:3b` in GitHub Codespaces with 4 CPU cores, approximately 16 GB RAM and no NVIDIA GPU. Part 1 was the baseline. Part 2 used Option B, a GHCR image running inside Codespaces with limits of 2 vCPU and 4 GiB RAM. No Azure resources were provisioned. Part 2 approximates the intended cloud deployment for cost estimation.

TTFT is time to first token. The latency and throughput columns contain measured results. The final column contains the recorded cloud-equivalent cost estimates, calculated using the instructor's reference price of $0.216 per hour.

| Benchmark | Concurrency | Median TTFT (s) | Worst TTFT (s) | Throughput (tokens/s) | Estimated cost (USD per million generated tokens) |
|---|---:|---:|---:|---:|---:|
| Part 1 (baseline) | 1 | 0.08 | 0.10 | 12.8 | — |
| Part 1 (baseline) | 4 | 13.65 | 13.78 | 14.8 | — |
| Part 2 (cloud-equivalent) | 1 | 0.08 | 0.09 | 13.0 | $4.62 |
| Part 2 (cloud-equivalent) | 4 | 13.35 | 13.57 | 15.1 | $3.98 |

No hourly price was supplied for the baseline, so its cost is left unspecified.

## Cost calculation and verification

The formula assumes sustained generation at the measured throughput while paying the reference hourly price for compute.

`Cost per million tokens = hourly price / (tokens per second × 3600) × 1,000,000`

- Concurrency 1 generates 13.0 × 3600 = 46,800 tokens per hour. At $0.216 per hour, the estimated cost is 0.216 / 46,800 × 1,000,000 = $4.61538, or **$4.62 per million generated tokens**, matching the recorded estimate.
- Concurrency 4 generates 15.1 × 3600 = 54,360 tokens per hour. At the same price, the estimated cost is 0.216 / 54,360 × 1,000,000 = $3.97351, or **$3.97 per million generated tokens** using the displayed throughput. The recorded estimate is $3.98. The one-cent difference may be due to throughput rounding in the benchmark output. The original unrounded throughput is unavailable, so the recorded value cannot be reproduced exactly from the supplied measurements.

These figures are estimates of active compute cost per million generated (output) tokens under the assumed sustained throughput. Actual Azure charges were never incurred or measured. Idle time, startup, warm-up, storage, network traffic and operational overhead can raise the effective cost per generated token.

## Concurrency and latency

Increasing concurrency from 1 to 4 raised baseline throughput from 12.8 to 14.8 tokens/s and cloud-equivalent throughput from 13.0 to 15.1 tokens/s. The extra throughput lowers the estimated active compute cost per generated token at a fixed hourly price. In exchange, median TTFT rose from 0.08 s to 13.65 s in the baseline and to 13.35 s in the cloud-equivalent run. Worst TTFT also rose substantially in both benchmarks. Concurrency 1 is better suited to interactive requests that need a quick first response. Concurrency 4 is more suitable when throughput and cost efficiency matter and the observed delay is acceptable.

The cloud-equivalent run showed slightly higher throughput than the baseline at both concurrency levels (13.0 versus 12.8 tokens/s and 15.1 versus 14.8 tokens/s). These small differences do not establish that reducing CPU allocation improves performance. Container limits describe maximum available resources, and actual CPU utilization, host contention, model state and run-to-run variation can affect results. Establishing a causal effect would require repeated controlled runs with equivalent inputs and runtime conditions, changing only the CPU allocation.

## Scale-to-zero and cold starts

Scale-to-zero could reduce compute charges during idle periods when the deployment can scale down to zero replicas and billing permits it. It is particularly relevant to intermittent workloads. Sustained demand would keep replicas active, reducing the value of this saving.

The measured API readiness time in Part 2 was **5.442 seconds**. This measurement ends when the API is ready and excludes subsequent model warm-up and first-token generation. An actual cold request can therefore wait longer than 5.442 seconds. Azure startup behavior and end-to-end cold-start TTFT were not measured. Keeping a replica warm could reduce startup delays at the expense of ongoing compute charges.

## Hosted API versus self-hosting

A hosted API could be cheaper for sporadic or low-volume workloads if its total charges for equivalent input and generated tokens are below the effective cost of self-hosting, including billable idle time and operational overhead. Compare the total costs for the same workload and equivalent model quality, latency and availability requirements.

For a continuously busy cloud-equivalent instance, the formula gives an active compute reference of about $4.62 per million generated tokens at concurrency 1 or $3.97 at concurrency 4 ($3.98 recorded). A hosted API whose combined input, output and other applicable charges per million generated tokens fall below the relevant self-hosted total could be cheaper. Sustained utilization may make self-hosting more economical if its total cost is lower and the latency trade-off is acceptable. No hosted API prices were supplied, so a provider-specific break-even point cannot be calculated.
