# Private Minikube deployment

Run from the repository root on a fresh Minikube cluster with access
to the image in `deployment.yaml`. Install the Gateway API standard CRDs
before Traefik. Helm owns the `traefik` GatewayClass and controller. The
application manifests own the Gateway and HTTPRoute in `default`.

```bash
minikube addons enable metrics-server
kubectl --context minikube apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
kubectl --context minikube wait --for=condition=Established --timeout=90s \
  crd/{gatewayclasses,gateways,httproutes}.gateway.networking.k8s.io
helm install traefik traefik --repo https://traefik.github.io/charts --version 43.3.0 \
  --kube-context minikube -n gateway-system --create-namespace --skip-crds \
  --set service.spec.type=ClusterIP --set ports.web.exposedPort=8000 \
  --set ports.websecure.expose.default=false --set providers.kubernetesGateway.enabled=true \
  --set gateway.enabled=false --set providers.kubernetesIngress.enabled=false \
  --set providers.kubernetesCRD.enabled=false --set ingressClass.enabled=false \
  --set api.dashboard=false
kubectl --context minikube wait gatewayclass/traefik --for=condition=Accepted --timeout=120s
kubectl --context minikube apply -n default -f deploy/
```

From inside the cluster, use `http://churn-api.default.svc:8000` for direct
requests. For Gateway routing, use `http://traefik.gateway-system.svc:8000`
with the header `Host: churn.test`. Both Services are ClusterIP only.

For GitOps, install Argo CD Core and register the project and application
after the Gateway controller is ready. Argo CD tracks the YAML files in
this directory on `lab6` in the independent Lab 6 repository. The HPA owns the live replica count.

```bash
kubectl --context minikube create namespace argocd
kubectl --context minikube -n argocd apply --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/core-install.yaml
# Reproduce the lab's polling interval on a fresh install.
kubectl --context minikube -n argocd patch configmap argocd-cm --type merge \
  -p '{"data":{"timeout.reconciliation":"30s","timeout.reconciliation.jitter":"5s"}}'
kubectl --context minikube -n argocd rollout restart statefulset/argocd-application-controller
kubectl --context minikube -n argocd rollout restart deployment/argocd-repo-server
kubectl --context minikube -n argocd apply -f argocd/churn-api.yaml
```
