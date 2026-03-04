# Lab 03: DNS Troubleshooting Scenarios 🩺

**Objective**: Practice debugging real-world DNS issues using the tools and techniques from the course.

**Time**: ~20 minutes  
**Tools needed**: `dig`, `nslookup`, basic terminal

---

## Scenario 1: "The Website Is Down!"

A teammate reports that `example.com` is unreachable. Walk through the troubleshooting steps:

```bash
# Step 1: Is DNS resolving?
dig example.com +short
# If empty → DNS is the problem
# If returns IP → DNS is fine, problem is elsewhere (network, app, firewall)

# Step 2: Check with multiple resolvers
dig @8.8.8.8 example.com +short
dig @1.1.1.1 example.com +short
# If one works and other doesn't → resolver issue
# If none work → authoritative DNS issue

# Step 3: Check the authoritative servers
dig NS example.com +short
# Then query each authoritative server directly:
AUTH_NS=$(dig NS example.com +short | head -1)
dig @$AUTH_NS example.com +short

# Step 4: Full trace to find where it breaks
dig +trace example.com
```

### ✏️ Document Your Findings
- At which step does the resolution fail?
- What is the root cause? (DNS server down, wrong record, propagation, etc.)

---

## Scenario 2: "DNS Change Not Propagating"

You changed a DNS record 2 hours ago, but users still see the old IP.

```bash
# Step 1: What does the authoritative server return?
AUTH_NS=$(dig NS example.com +short | head -1)
dig @$AUTH_NS www.example.com +short
# This should show the NEW value

# Step 2: What do public resolvers return?
dig @8.8.8.8 www.example.com +short
dig @1.1.1.1 www.example.com +short
# These might still show the OLD value

# Step 3: Check the TTL
dig www.example.com
# Look at the TTL in the ANSWER SECTION
# High TTL (e.g., 86400 = 24h) means caches won't update for a while

# Step 4: Calculate when caches will expire
# If TTL was originally 86400 and you changed 2 hours ago,
# caches could serve the old IP for up to 22 more hours!
```

### ✏️ Questions to Answer
1. What was the original TTL? How long until all caches expire?
2. What should you have done BEFORE making the change?
3. How can you avoid this problem next time?

### 💡 The Answer
> Lower the TTL to 300 (5 min) **at least one full old-TTL period before** making the actual IP change. Then wait for the old caches to expire, make the change, and raise the TTL again once stable.

---

## Scenario 3: "Email Being Rejected"

Outgoing emails from your domain are going to spam or being rejected.

```bash
DOMAIN="yourdomain.com"  # Replace with a real domain to investigate

# Step 1: Check MX records exist
dig MX $DOMAIN +short
# No MX → email delivery will fail

# Step 2: Verify MX targets resolve to IPs
MX_HOST=$(dig MX $DOMAIN +short | sort -n | head -1 | awk '{print $2}')
echo "MX target: $MX_HOST"
dig A $MX_HOST +short
# MX target must have a valid A record

# Step 3: Check SPF record
echo "SPF:"
dig TXT $DOMAIN +short | grep -i spf
# Missing SPF = receiving servers may reject your email
# Check: Does the SPF include your mail server's IP?

# Step 4: Check DMARC
echo "DMARC:"
dig TXT _dmarc.$DOMAIN +short
# Missing DMARC = lower trust score

# Step 5: Check reverse DNS for mail server IP
MAIL_IP=$(dig A $MX_HOST +short | head -1)
echo "Reverse DNS for $MAIL_IP:"
dig -x $MAIL_IP +short
# Reverse DNS should match the mail server hostname
```

### ✏️ Checklist for Email DNS Health
- [ ] MX records exist and point to valid hosts
- [ ] MX target hostnames resolve to IPs
- [ ] SPF record exists and includes sending IPs
- [ ] DMARC record exists with a policy
- [ ] Reverse DNS is configured for mail server IPs

---

## Scenario 4: "SSL Certificate Renewal Failing"

Let's Encrypt is failing to issue a certificate using DNS-01 challenge.

```bash
DOMAIN="yourdomain.com"

# Step 1: Check if the challenge TXT record exists
dig TXT _acme-challenge.$DOMAIN +short
# Empty = record wasn't created or hasn't propagated

# Step 2: Check against authoritative nameserver
AUTH_NS=$(dig NS $DOMAIN +short | head -1)
dig @$AUTH_NS TXT _acme-challenge.$DOMAIN +short
# If exists here but not on public resolvers → propagation delay

# Step 3: Check CAA records
dig CAA $DOMAIN +short
# If CAA exists but doesn't include "letsencrypt.org" → LE can't issue certs!

# Step 4: Check NS delegation
dig NS $DOMAIN +short
# Ensure NS records point to the correct DNS provider
# (the one where you're creating the challenge record)
```

### ✏️ Common Causes
1. DNS challenge record not created at the correct DNS provider
2. NS records pointing to different provider than where records are managed
3. CAA record blocking Let's Encrypt
4. TTL too high on challenge record → validator sees stale data

---

## Scenario 5: "Intermittent DNS Failures"

Users report that a service works sometimes but not others.

```bash
DOMAIN="myapp.example.com"  # Replace as needed

# Step 1: Query multiple times and compare
for i in $(seq 1 10); do
    echo "Query $i: $(dig +short $DOMAIN)"
    sleep 1
done
# If you get different IPs → round-robin DNS (normal)
# If some queries return empty → problem!

# Step 2: Check all authoritative name servers
echo "Name servers:"
dig NS example.com +short

# Query EACH name server individually
for ns in $(dig NS example.com +short); do
    echo "NS: $ns → $(dig @$ns $DOMAIN +short)"
done
# If name servers return different results → replication issue!

# Step 3: Check SOA serial numbers across name servers
for ns in $(dig NS example.com +short); do
    serial=$(dig @$ns SOA example.com +short | awk '{print $3}')
    echo "NS: $ns → Serial: $serial"
done
# All serials should match. Different serials = zone transfer problem
```

### ✏️ Root Causes to Check
- Inconsistent records across name servers (zone transfer failure)
- One of the name servers is unreachable
- Different SOA serial numbers (secondary didn't get the update)

---

## Scenario 6: "Kubernetes Service Not Reachable by Name"

A pod can't reach a service using its DNS name inside the cluster.

```bash
# Step 1: Check pod's DNS config
kubectl exec -it <pod-name> -- cat /etc/resolv.conf
# Verify nameserver points to CoreDNS (usually 10.96.0.10)

# Step 2: Test DNS resolution from the pod
kubectl exec -it <pod-name> -- nslookup <service-name>
kubectl exec -it <pod-name> -- nslookup <service-name>.<namespace>.svc.cluster.local

# Step 3: Check if the service exists
kubectl get svc <service-name> -n <namespace>
# Service must exist and have endpoints

# Step 4: Check if service has endpoints (backing pods)
kubectl get endpoints <service-name> -n <namespace>
# Empty endpoints = no healthy pods matching the service selector

# Step 5: Check CoreDNS health
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=20

# Step 6: Check CoreDNS config
kubectl -n kube-system get configmap coredns -o yaml
```

### ✏️ Common Kubernetes DNS Issues
- Service doesn't exist or is in a different namespace
- No endpoints (pods not running or selector mismatch)
- CoreDNS pods are crashed/restarting
- Network policy blocking DNS traffic (port 53)
- `ndots:5` causing excessive searches for external domains

---

## 🏆 Troubleshooting Summary

| Symptom | First Command | Likely Cause |
|---------|-------------|-------------|
| Site down | `dig domain.com +short` | Wrong/missing A record |
| Change not propagating | `dig @auth-ns domain +short` | High TTL, cache |
| Email rejected | `dig TXT domain \| grep spf` | Missing SPF/DMARC |
| SSL failing | `dig TXT _acme-challenge.domain` | Challenge record missing |
| Intermittent failures | Query each NS individually | Zone transfer issue |
| K8s DNS failure | `kubectl exec -- nslookup svc` | Service/endpoint missing |

---

**🎉 Congratulations! You've completed all DNS labs!**

Go back to the [main README](../README.md) and check off all the modules you've completed.
