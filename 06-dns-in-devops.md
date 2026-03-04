# Module 06: DNS in DevOps

This is where DNS knowledge becomes a **daily superpower**. Cloud DNS, Kubernetes service discovery, load balancing, zero-downtime deployments — it all relies on DNS.

---

## ☁️ Cloud DNS Services

### AWS Route 53

The most popular DNS service for cloud infrastructure.

#### Key Features

| Feature | Description |
|---------|-------------|
| **Hosted Zones** | Container for records of a domain |
| **Routing Policies** | Simple, Weighted, Latency, Failover, Geolocation, Multi-Value |
| **Health Checks** | Monitor endpoint health, auto-failover |
| **ALIAS records** | Route 53's solution to the CNAME-at-apex problem |
| **Private Hosted Zones** | DNS for internal VPC resources |

#### Route 53 Routing Policies Explained

##### 1. Simple Routing
Basic A record — one domain → one (or more) IP.
```
app.example.com → 10.0.1.100
```

##### 2. Weighted Routing
Split traffic by percentage (great for **canary deployments**):
```
app.example.com → 10.0.1.100  (weight: 90)  ← 90% traffic
app.example.com → 10.0.2.100  (weight: 10)  ← 10% traffic (canary)
```

##### 3. Latency-Based Routing
Route users to the **nearest region**:
```
app.example.com → 10.0.1.100  (us-east-1)   ← US users
app.example.com → 10.0.2.100  (eu-west-1)   ← EU users
app.example.com → 10.0.3.100  (ap-south-1)  ← India users
```

##### 4. Failover Routing
Automatic failover to backup:
```
app.example.com → 10.0.1.100  (Primary + Health Check)
app.example.com → 10.0.2.100  (Secondary — used if primary fails)
```

##### 5. Geolocation Routing
Route based on **user's geographic location**:
```
app.example.com → EU server    (if user is in Europe)
app.example.com → US server    (if user is in Americas)
app.example.com → Default      (everyone else)
```

##### 6. Multi-Value Routing
Returns multiple IPs with health checking (improved round-robin):
```
app.example.com → 10.0.1.100  (healthy ✅)
app.example.com → 10.0.1.101  (healthy ✅)
app.example.com → 10.0.1.102  (unhealthy ❌ — excluded from responses)
```

#### Route 53 with Terraform (Infrastructure as Code)

```hcl
# Create a hosted zone
resource "aws_route53_zone" "main" {
  name = "example.com"
}

# Simple A record
resource "aws_route53_record" "www" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "www.example.com"
  type    = "A"
  ttl     = 300
  records = ["93.184.216.34"]
}

# ALIAS to an ALB (Application Load Balancer)
resource "aws_route53_record" "app" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "app.example.com"
  type    = "A"

  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}

# Weighted routing for canary deployments
resource "aws_route53_record" "app_stable" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "app.example.com"
  type           = "A"
  set_identifier = "stable"

  weighted_routing_policy {
    weight = 90
  }

  alias {
    name                   = aws_lb.stable.dns_name
    zone_id                = aws_lb.stable.zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "app_canary" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "app.example.com"
  type           = "A"
  set_identifier = "canary"

  weighted_routing_policy {
    weight = 10
  }

  alias {
    name                   = aws_lb.canary.dns_name
    zone_id                = aws_lb.canary.zone_id
    evaluate_target_health = true
  }
}

# Health check
resource "aws_route53_health_check" "app" {
  fqdn              = "app.example.com"
  port               = 443
  type               = "HTTPS"
  resource_path      = "/health"
  failure_threshold  = 3
  request_interval   = 30
}

# MX records for email
resource "aws_route53_record" "mx" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "example.com"
  type    = "MX"
  ttl     = 3600
  records = [
    "1 ASPMX.L.GOOGLE.COM",
    "5 ALT1.ASPMX.L.GOOGLE.COM",
    "5 ALT2.ASPMX.L.GOOGLE.COM",
  ]
}
```

### Google Cloud DNS

```bash
# Create a managed zone
gcloud dns managed-zones create my-zone \
    --dns-name="example.com." \
    --description="My DNS zone"

# Add an A record
gcloud dns record-sets create www.example.com. \
    --zone="my-zone" \
    --type="A" \
    --ttl="300" \
    --rrdatas="93.184.216.34"

# List records
gcloud dns record-sets list --zone="my-zone"
```

### Azure DNS

```bash
# Create a DNS zone
az network dns zone create \
    --resource-group myResourceGroup \
    --name example.com

# Add an A record
az network dns record-set a add-record \
    --resource-group myResourceGroup \
    --zone-name example.com \
    --record-set-name www \
    --ipv4-address 93.184.216.34
```

---

## ⎈ Kubernetes DNS (CoreDNS)

Kubernetes has built-in DNS for **service discovery**. Every pod and service gets a DNS name automatically.

### How Kubernetes DNS Works

```
┌─────────────────────────────────────────────────────┐
│                   Kubernetes Cluster                  │
│                                                       │
│  ┌──────────┐     ┌──────────┐     ┌──────────────┐ │
│  │  Pod A    │────>│ CoreDNS  │────>│ Service IP   │ │
│  │ (client)  │     │ (kube-   │     │ (ClusterIP)  │ │
│  │          │     │  system)  │     │              │ │
│  └──────────┘     └──────────┘     └──────────────┘ │
│                                                       │
│  Every pod's /etc/resolv.conf points to CoreDNS      │
└─────────────────────────────────────────────────────┘
```

### Kubernetes DNS Naming Convention

```
<service-name>.<namespace>.svc.cluster.local
```

#### Examples

| Resource | DNS Name |
|----------|----------|
| Service `api` in namespace `default` | `api.default.svc.cluster.local` |
| Service `db` in namespace `production` | `db.production.svc.cluster.local` |
| Pod with IP `10.244.1.5` | `10-244-1-5.default.pod.cluster.local` |
| Headless service pod | `pod-name.service-name.namespace.svc.cluster.local` |

### Service Discovery in Practice

```yaml
# A deployment of a backend API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
      - name: api
        image: myapp/api:v1
        env:
        # Connect to database using Kubernetes DNS!
        - name: DATABASE_URL
          value: "postgresql://user:pass@postgres.production.svc.cluster.local:5432/mydb"
        # Connect to Redis using Kubernetes DNS!
        - name: REDIS_URL
          value: "redis://redis.production.svc.cluster.local:6379"
---
# The service that creates the DNS entry
apiVersion: v1
kind: Service
metadata:
  name: api-server
  namespace: production
spec:
  selector:
    app: api-server
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP
```

### Headless Services (SRV Records)

For **StatefulSets** (databases, message queues), headless services create individual DNS entries per pod:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: production
spec:
  clusterIP: None  # ← This makes it headless!
  selector:
    app: postgres
  ports:
  - port: 5432
```

DNS entries created:
```
postgres.production.svc.cluster.local         → Returns all pod IPs
postgres-0.postgres.production.svc.cluster.local → Specific pod
postgres-1.postgres.production.svc.cluster.local → Specific pod
postgres-2.postgres.production.svc.cluster.local → Specific pod
```

### Debugging Kubernetes DNS

```bash
# Deploy a debug pod
kubectl run dns-debug --image=busybox:1.36 --restart=Never -- sleep 3600

# Enter the debug pod
kubectl exec -it dns-debug -- sh

# Inside the pod:
nslookup kubernetes.default.svc.cluster.local
nslookup api-server.production.svc.cluster.local

# Check DNS config
cat /etc/resolv.conf
# You'll see:
# nameserver 10.96.0.10  (CoreDNS ClusterIP)
# search default.svc.cluster.local svc.cluster.local cluster.local
# ndots:5

# Exit and cleanup
exit
kubectl delete pod dns-debug
```

### CoreDNS Configuration (Corefile)

```bash
# View CoreDNS config
kubectl -n kube-system get configmap coredns -o yaml
```

```
.:53 {
    errors                  # Log errors
    health {                # Health check endpoint
        lameduck 5s
    }
    ready                   # Readiness probe
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure       # Enable pod DNS
        fallthrough in-addr.arpa ip6.arpa
        ttl 30              # Cache TTL
    }
    prometheus :9153        # Prometheus metrics
    forward . /etc/resolv.conf {  # Forward external queries
        max_concurrent 1000
    }
    cache 30                # Cache for 30 seconds
    loop                    # Detect forwarding loops
    reload                  # Auto-reload config
    loadbalance             # Round-robin DNS
}
```

---

## 🔄 DNS-Based Load Balancing

### Round-Robin DNS (Simplest)

Multiple A records for the same domain:
```
app.example.com  300  IN  A  10.0.1.1
app.example.com  300  IN  A  10.0.1.2
app.example.com  300  IN  A  10.0.1.3
```

**Pros**: Simple, no extra infrastructure  
**Cons**: No health checking, uneven distribution, cached by clients

### GeoDNS

Return different IPs based on client's geographic location:
```
# User in US  → app.example.com → 10.0.1.1 (US server)
# User in EU  → app.example.com → 10.0.2.1 (EU server)
# User in Asia → app.example.com → 10.0.3.1 (Asia server)
```

**Providers**: Route 53, Cloudflare, NS1, Akamai

### Global Server Load Balancing (GSLB)

Enterprise DNS-based load balancing with:
- Health checks
- Geographic routing
- Failover
- Weighted distribution

```
Client → DNS Query → GSLB DNS Server
                      ├── Health check: US site (healthy ✅)
                      ├── Health check: EU site (healthy ✅)
                      └── Health check: Asia site (down ❌)
                      → Returns: US or EU IP (skips Asia)
```

---

## 🔒 DNS Security for DevOps

### Common DNS Attacks

| Attack | Description | Mitigation |
|--------|-------------|------------|
| **DNS Spoofing** | Attacker injects fake DNS responses | DNSSEC |
| **DNS Cache Poisoning** | Corrupts resolver cache with false data | DNSSEC, randomized query IDs |
| **DDoS via DNS** | Amplification attacks using open resolvers | Rate limiting, Response Rate Limiting (RRL) |
| **DNS Tunneling** | Exfiltrate data through DNS queries | Monitor for unusually long queries/TXT records |
| **Domain Hijacking** | Attacker changes NS records at registrar | Registrar lock, 2FA on registrar account |

### Security Best Practices

1. **Enable DNSSEC** on your domains
2. **Lock your domain** at the registrar (`clientTransferProhibited`, `clientDeleteProhibited`)
3. **Use CAA records** to restrict certificate issuance
4. **Monitor certificate transparency logs** (crt.sh)
5. **Use DNS-over-HTTPS (DoH)** or **DNS-over-TLS (DoT)** for privacy
6. **Restrict zone transfers** (AXFR) to authorized servers only
7. **Enable 2FA** on your domain registrar account

### Checking Certificate Transparency

```bash
# See all certificates issued for your domain
# Visit: https://crt.sh/?q=example.com

# Or use curl
curl -s "https://crt.sh/?q=example.com&output=json" | jq '.[0:5]'
```

---

## 🚀 Zero-Downtime DNS Migration Playbook

When migrating servers, cloud providers, or CDNs:

### Step-by-Step Process

```
Week Before Migration:
┌─────────────────────────────────────────────────────┐
│ 1. Document current DNS records                      │
│    dig example.com ANY @authoritative-ns              │
│                                                       │
│ 2. Lower TTL on records that will change             │
│    example.com  300  IN  A  old-ip   (was 86400)     │
│                                                       │
│ 3. Wait at least OLD TTL duration (24h if was 86400) │
│    This ensures all caches see the new low TTL       │
└─────────────────────────────────────────────────────┘

During Migration:
┌─────────────────────────────────────────────────────┐
│ 4. Set up new server, verify it works                │
│                                                       │
│ 5. Update DNS to point to new server                 │
│    example.com  300  IN  A  new-ip                   │
│                                                       │
│ 6. Keep old server running!                          │
│    Some clients will still have old IP cached         │
│                                                       │
│ 7. Monitor both old and new servers                  │
│    Watch access logs on old server for traffic drop  │
└─────────────────────────────────────────────────────┘

After Migration (Once Stable):
┌─────────────────────────────────────────────────────┐
│ 8. Increase TTL back to normal                       │
│    example.com  86400  IN  A  new-ip                 │
│                                                       │
│ 9. Decommission old server after ~48 hours           │
│    (Wait for all stubborn caches to expire)          │
└─────────────────────────────────────────────────────┘
```

---

## 🏗️ Real-World DNS Architecture

### Typical Production Setup

```
                    ┌──────────────────────────────────────┐
                    │         Domain Registrar              │
                    │  (GoDaddy, Namecheap, Google, etc.)   │
                    │  NS records → Cloud DNS provider      │
                    └──────────────┬───────────────────────┘
                                   │
                    ┌──────────────▼───────────────────────┐
                    │        Cloud DNS Provider             │
                    │  (Route 53 / Cloud DNS / Azure DNS)   │
                    │                                       │
                    │  example.com     → ALB/CDN           │
                    │  api.example.com → API Gateway        │
                    │  *.example.com   → CDN (Cloudflare)  │
                    │  _acme-challenge → Let's Encrypt     │
                    │  @ MX            → Google Workspace  │
                    │  @ TXT (SPF)     → Email auth        │
                    └──────────────┬───────────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
     ┌────────▼──────┐   ┌────────▼──────┐   ┌────────▼──────┐
     │  Web/CDN       │   │  API Gateway   │   │  Mail Server  │
     │  (CloudFront/  │   │  (Kong/AWS     │   │  (Google      │
     │   Cloudflare)  │   │   API GW)      │   │   Workspace)  │
     └────────┬───────┘   └────────┬───────┘   └───────────────┘
              │                    │
     ┌────────▼───────┐   ┌────────▼──────┐
     │  App Servers    │   │  Microservices │
     │  (K8s/EC2/ECS)  │   │  (K8s)        │
     │                 │   │  ┌───────────┐│
     │                 │   │  │ CoreDNS   ││
     │                 │   │  │(internal  ││
     │                 │   │  │ service   ││
     │                 │   │  │ discovery)││
     │                 │   │  └───────────┘│
     └─────────────────┘   └───────────────┘
```

---

## ✅ Module 6 Checklist

- [ ] I understand Route 53 routing policies (Simple, Weighted, Latency, Failover, Geo)
- [ ] I can manage DNS records using Terraform or CLI
- [ ] I understand how Kubernetes DNS works (CoreDNS, service discovery)
- [ ] I can debug Kubernetes DNS issues
- [ ] I know DNS-based load balancing patterns
- [ ] I have a zero-downtime DNS migration plan
- [ ] I understand DNS security threats and mitigations

---

**Previous ← [Module 05: DNS Tools & Troubleshooting](./05-dns-tools.md)**
**Next → [Hands-on Labs](./labs/)**
