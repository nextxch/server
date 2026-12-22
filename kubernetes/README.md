# nextxch - Active-Active Kubernetes Deployment (100 % PostgreSQL 18 + S3, Zero Redis)

Deploy a horizontally scalable, zero-sticky-session **nextxch** cluster on Kubernetes (AWS EKS, Azure AKS, Google GKE, Hetzner, IONOS, OVHcloud, STACKIT, or Bare-Metal K3s/RKE2).

## Architecture Highlights
- **Zero Redis Required**: Real-time cross-pod fanout (`IMAP IDLE`, `JMAP SSE`, `SignalR`, `HotPathCache`, `0 ms` TLS SNI reload, and instant Ed25519 license sync) runs directly over **PostgreSQL 18 `LISTEN / NOTIFY`**.
- **Zero Sticky Sessions**: Stateless HMAC-SHA256 sessions (`sm1.*`) + PostgreSQL `UNLOGGED` ephemeral tables allow Passkeys, 2FA Step-Up, ACME `HTTP-01`, and 1-scan Apple `.mobileconfig` QR codes to hit any pod.
- **Container-Safe Licensing**: Ed25519-signed license token (`License__Token` or activated via `/admin/`) syncs via PostgreSQL `cluster_kv`. Only **1 Cluster Leader** (`pg_try_advisory_lock`) sends a daily heartbeat; unlimited Kubernetes pods and nodes are included at `0 €`.
- **Real Client IP & Outbound Port 25**:
  - **Inbound (`25/465/587/993/4190`, plus `3478/udp` STUN for nextxch Meet)**: `service-loadbalancer.yaml` sets `externalTrafficPolicy: Local` to preserve sender IPs for SPF, DMARC, and CIDR firewall checks. If your LoadBalancer uses HAProxy `PROXY Protocol v1/v2`, set `Cluster__EnableProxyProtocol: "true"`. PROXY headers and `X-Forwarded-*` are only honoured from `Cluster__TrustedProxyCidrs` (default: loopback only); `configmap.yaml` and the Helm value `cluster.trustedProxyCidrs` ship `10.0.0.0/8` as an example, narrow it to your ingress/LB/pod network. **Upgrade note:** older releases trusted all private ranges by default; if your proxy is not listed, the server logs a one-time warning and publishes a `TrustedProxyAdvisory` event ("set Cluster:TrustedProxyCidrs for your proxy").
  - **Outbound (`Port 25` Egress)**: Route pod egress traffic through a fixed Cloud NAT / Cilium / Calico Egress Gateway IP whose `PTR` (Reverse DNS) and `SPF` record match `Smtp__ServerHostName`.

## Quick Start (Kustomize)
```bash
# 1. From the nextxch/server repository root, edit secret.yaml & configmap.yaml with your Postgres 18, S3 & domain settings
kubectl apply -k kubernetes/

# 2. Verify cluster readiness
kubectl -n nextxch get pods,svc,hpa
```

## Quick Start (Helm v3)
```bash
helm upgrade --install nextxch ./helm/nextxch \
  --namespace nextxch --create-namespace \
  --set mail.hostname=mail.example.com \
  --set mail.defaultDomain=example.com \
  --set postgres.connectionString="Host=pg;Database=nextxch;Username=nextxch;Password=..." \
  --set s3.endpointUrl="https://fsn1.your-objectstorage.com" \
  --set s3.bucketName="nextxch" \
  --set s3.accessKey="..." --set s3.secretKey="..."
```
