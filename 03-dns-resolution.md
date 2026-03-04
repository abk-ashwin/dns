# Module 03: DNS Resolution Process

Understanding **how DNS resolves a query** end-to-end is critical for troubleshooting. Most "is the site down?" incidents turn out to be DNS issues.

---

## 🔄 The Two Types of DNS Queries

### 1. Recursive Query
The client asks: **"Give me the final answer or an error."**
- Used between **your computer → recursive resolver**
- The resolver does ALL the work and returns the final IP

### 2. Iterative Query
The client asks: **"Give me the best answer you have."**
- Used between **recursive resolver → authoritative servers**
- Each server responds with a **referral** to the next server in the chain

```
Your PC ──recursive──> Recursive Resolver ──iterative──> Root Server
                                          ──iterative──> TLD Server
                                          ──iterative──> Authoritative Server
```

---

## 🎬 Full Resolution Walkthrough

Let's trace the **complete resolution** of `api.shop.example.com` assuming **empty caches everywhere**:

```
┌──────────────┐
│  Your Browser │
│  (Stub       │
│   Resolver)  │
└──────┬───────┘
       │ ① "What is the IP of api.shop.example.com?"
       │    (Recursive Query)
       ▼
┌──────────────────┐
│ Recursive        │
│ Resolver         │
│ (e.g., 8.8.8.8) │
└──────┬───────────┘
       │ ② "Who handles .com?"  (Iterative to Root)
       ▼
┌──────────────────┐
│ Root Server      │──→ "Go ask .com TLD at 192.5.6.30"
│ (a.root-servers) │     (Referral response)
└──────────────────┘
       │
       │ ③ "Who handles example.com?" (Iterative to .com TLD)
       ▼
┌──────────────────┐
│ .com TLD Server  │──→ "Go ask ns1.example.com at 203.0.113.10"
│ (a.gtld-servers) │     (Referral response)
└──────────────────┘
       │
       │ ④ "Who handles shop.example.com?" (Iterative to Authoritative)
       ▼
┌──────────────────┐
│ ns1.example.com  │──→ "Go ask ns1.shop.example.com at 198.51.100.5"
│ (Authoritative)  │     (Referral — subdomain delegated)
└──────────────────┘
       │
       │ ⑤ "What is the IP of api.shop.example.com?"
       ▼
┌──────────────────────┐
│ ns1.shop.example.com │──→ "IP is 10.0.5.42" ✅
│ (Authoritative)      │     (Final Answer)
└──────────────────────┘
       │
       │ ⑥ Result flows back up to your browser
       ▼
    Browser connects to 10.0.5.42
```

---

## ⏱️ TTL (Time to Live) — The Cache Timer

Every DNS record has a **TTL** value (in seconds) that tells resolvers **how long to cache** the result.

```
example.com.  300  IN  A  93.184.216.34
              ^^^
              TTL = 300 seconds (5 minutes)
```

### TTL Strategy for DevOps

| Scenario | Recommended TTL | Why |
|----------|----------------|-----|
| **Normal operation** | 3600 (1 hour) - 86400 (1 day) | Reduce load on authoritative servers |
| **Before a migration** | 60-300 (1-5 min) | Ensure quick propagation of changes |
| **During migration** | 60 (1 min) | Fast rollback if something breaks |
| **After migration (stable)** | 3600-86400 | Back to normal |

### ⚠️ The Pre-Migration TTL Trick

This is a **critical DevOps practice**:

```
Day 1 (Normal):        app.example.com  86400  IN  A  10.0.1.100
                       ↑ TTL is 24 hours

Day 2 (Lower TTL):     app.example.com  300    IN  A  10.0.1.100
                       ↑ Lower TTL to 5 min, wait 24h for old caches to expire

Day 3 (Migrate):       app.example.com  300    IN  A  10.0.2.200
                       ↑ Point to new server — propagates within 5 min!

Day 4 (Stable):        app.example.com  86400  IN  A  10.0.2.200
                       ↑ Back to high TTL
```

> **Rule of thumb**: Lower TTL **at least one full old-TTL duration before** the actual migration.

---

## 🗃️ DNS Caching Layers

DNS caching happens at **multiple levels**. Understanding each helps with troubleshooting:

```
Layer 1: Browser Cache         (Chrome: chrome://net-internals/#dns)
Layer 2: OS Cache              (OS-level DNS cache)
Layer 3: Recursive Resolver    (ISP/Google/Cloudflare cache)
Layer 4: Authoritative Server  (some do negative caching)
```

### Clearing DNS Caches

```bash
# Windows — Flush OS DNS cache
ipconfig /flushdns

# macOS — Flush OS DNS cache
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

# Linux (systemd-resolved)
sudo systemd-resolve --flush-caches

# Linux (nscd)
sudo systemctl restart nscd

# Chrome browser cache
# Navigate to: chrome://net-internals/#dns → Click "Clear host cache"
```

### Hands-on: Observe Caching in Action

```bash
# Query a domain — note the TTL value in the answer
dig example.com

# Query again immediately — TTL should be lower (counting down)
dig example.com

# Query again — TTL continues to count down
dig example.com
```

> The TTL in the response is the **remaining** cache time, not the original TTL.

---

## 🚫 Negative Caching (NXDOMAIN)

When a domain **doesn't exist**, DNS caches that fact too (to avoid repeated lookups):

```bash
# Query a non-existent domain
dig thisdomaindoesnotexist12345.com

# You'll see:
# status: NXDOMAIN
# The SOA record's minimum TTL determines how long this is cached
```

The **SOA Minimum TTL** field controls negative caching duration. This is why the SOA record matters!

---

## 🔍 The `+trace` Flag — Watch Resolution Live

The most powerful `dig` flag for DevOps:

```bash
# Watch the entire resolution process step by step
dig +trace www.google.com
```

This shows:
1. Query to root servers
2. Referral to TLD servers
3. Referral to authoritative servers
4. Final answer

### Hands-on: Trace Different Domains

```bash
# Trace a simple domain
dig +trace example.com

# Trace a subdomain
dig +trace docs.github.com

# Trace a domain with CNAME
dig +trace www.github.com
```

---

## 🧩 DNS Transport: UDP vs TCP

| Protocol | When Used | Max Size |
|----------|-----------|----------|
| **UDP** | Default for most queries | 512 bytes (classic) / 4096 bytes (EDNS) |
| **TCP** | Zone transfers, large responses, truncation | Unlimited |

```bash
# Force TCP query
dig +tcp google.com

# Check if server supports EDNS
dig +edns google.com
```

> **Why UDP?** Speed. DNS queries are small, and UDP avoids the overhead of TCP's 3-way handshake. If the response is too large for UDP, the server sets the **TC (truncated) flag**, and the client retries over TCP.

---

## 🔐 DNS Security: DNSSEC (Overview)

DNSSEC adds **cryptographic signatures** to DNS records to prevent tampering (DNS spoofing/cache poisoning).

```
Without DNSSEC:
Client → Resolver → "google.com = 142.250.193.206" → Client trusts blindly

With DNSSEC:
Client → Resolver → "google.com = 142.250.193.206 [SIGNED]" → Client verifies signature
```

### Check DNSSEC

```bash
# Query with DNSSEC validation
dig +dnssec example.com

# Check if a domain has DNSSEC
dig DNSKEY example.com
```

### New Record Types for DNSSEC

| Type | Purpose |
|------|---------|
| **RRSIG** | Signature over a record set |
| **DNSKEY** | Public key for the zone |
| **DS** | Delegation Signer — links parent to child zone's key |
| **NSEC/NSEC3** | Authenticated denial of existence |

> **DevOps Note**: DNSSEC is important to understand but tricky to implement. Most cloud providers (Route 53, Cloud DNS) handle DNSSEC for you.

---

## 🧪 Troubleshooting DNS Resolution

### Common Issues and How to Debug Them

#### "Site is not loading" — Is it DNS?

```bash
# Step 1: Can you resolve the domain at all?
dig myapp.example.com

# Step 2: Does it resolve to the right IP?
dig myapp.example.com +short
# Compare with expected IP

# Step 3: Is it a caching issue? Try a different resolver
dig @8.8.8.8 myapp.example.com
dig @1.1.1.1 myapp.example.com

# Step 4: Trace the full resolution path
dig +trace myapp.example.com

# Step 5: Check the authoritative server directly
dig NS example.com +short
dig @ns1.example.com myapp.example.com
```

#### "DNS change not taking effect"

```bash
# Check the TTL — you might be hitting cache
dig myapp.example.com
# Look at the TTL in the answer — if it's high, you need to wait

# Query authoritative server directly to see the new value
dig @ns1.example.com myapp.example.com

# Flush local cache and retry
# (see cache clearing commands above)
```

#### "Intermittent resolution failures"

```bash
# Check all authoritative name servers
dig NS example.com +short
# Then query each one individually:
dig @ns1.example.com myapp.example.com
dig @ns2.example.com myapp.example.com
# If one responds differently, it's a replication issue
```

---

## ✅ Module 3 Checklist

- [ ] I understand recursive vs iterative queries
- [ ] I can trace a DNS resolution path using `dig +trace`
- [ ] I know what TTL is and how to use it strategically for migrations
- [ ] I can clear DNS cache on various operating systems
- [ ] I understand negative caching (NXDOMAIN)
- [ ] I know when DNS uses UDP vs TCP
- [ ] I have a DNS troubleshooting checklist I can follow

---

**Previous ← [Module 02: DNS Record Types](./02-dns-record-types.md)**
**Next → [Module 04: Zones & Zone Files](./04-zones-and-zone-files.md)**
