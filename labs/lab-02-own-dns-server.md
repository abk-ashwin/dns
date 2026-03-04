# Lab 02: Run Your Own DNS Server 🏗️

**Objective**: Set up a fully functional authoritative DNS server using BIND9 in Docker, create custom zones, and query them.

**Time**: ~30 minutes  
**Tools needed**: Docker, Docker Compose, `dig`

---

## Step 1: Create the Project Structure

```bash
cd ~/practice/dns/labs
mkdir -p bind-lab/config/zones
cd bind-lab
```

---

## Step 2: Create Docker Compose File

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  dns-primary:
    image: ubuntu/bind9:latest
    container_name: dns-primary
    ports:
      - "5053:53/tcp"
      - "5053:53/udp"
    volumes:
      - ./config/named.conf:/etc/bind/named.conf
      - ./config/zones:/etc/bind/zones
    restart: unless-stopped
    networks:
      dns-net:
        ipv4_address: 172.25.0.10

networks:
  dns-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.0.0/24
```

---

## Step 3: Create BIND Configuration

Create `config/named.conf`:

```
options {
    directory "/var/cache/bind";
    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    recursion no;
    querylog yes;
};

// Logging (helpful for debugging)
logging {
    channel query_log {
        stderr;
        severity info;
        print-time yes;
        print-category yes;
    };
    category queries { query_log; };
};

// Forward zone: devops.lab
zone "devops.lab" {
    type master;
    file "/etc/bind/zones/db.devops.lab";
    allow-transfer { none; };
};

// Reverse zone: 192.168.10.x
zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.10";
    allow-transfer { none; };
};
```

---

## Step 4: Create the Forward Zone File

Create `config/zones/db.devops.lab`:

```dns
$TTL    300
$ORIGIN devops.lab.

; ──────────────────────────────────────────────
; SOA Record
; ──────────────────────────────────────────────
@   IN  SOA   ns1.devops.lab. admin.devops.lab. (
            2024030401  ; Serial
            3600        ; Refresh
            900         ; Retry
            604800      ; Expire
            300         ; Negative Cache TTL
)

; ──────────────────────────────────────────────
; Name Servers
; ──────────────────────────────────────────────
@       IN  NS    ns1.devops.lab.

; ──────────────────────────────────────────────
; Glue Records
; ──────────────────────────────────────────────
ns1     IN  A     172.25.0.10

; ──────────────────────────────────────────────
; Application Servers
; ──────────────────────────────────────────────
@       IN  A     192.168.10.10     ; devops.lab itself
www     IN  A     192.168.10.10     ; Web server
api     IN  A     192.168.10.20     ; API server
db      IN  A     192.168.10.30     ; Database server
cache   IN  A     192.168.10.40     ; Redis/Cache server
monitor IN  A     192.168.10.50     ; Monitoring (Grafana/Prometheus)

; ──────────────────────────────────────────────
; CNAME Aliases
; ──────────────────────────────────────────────
blog       IN  CNAME  www.devops.lab.
docs       IN  CNAME  www.devops.lab.
grafana    IN  CNAME  monitor.devops.lab.
prometheus IN  CNAME  monitor.devops.lab.
redis      IN  CNAME  cache.devops.lab.

; ──────────────────────────────────────────────
; Mail
; ──────────────────────────────────────────────
@       IN  MX    10  mail.devops.lab.
mail    IN  A     192.168.10.60

; ──────────────────────────────────────────────
; TXT Records
; ──────────────────────────────────────────────
@       IN  TXT   "v=spf1 mx ip4:192.168.10.60 ~all"
@       IN  TXT   "DevOps Lab DNS Server - for learning purposes"

; ──────────────────────────────────────────────
; SRV Records (Service Discovery)
; ──────────────────────────────────────────────
_http._tcp      IN  SRV   10 50 80   www.devops.lab.
_https._tcp     IN  SRV   10 50 443  www.devops.lab.
_postgresql._tcp IN  SRV   10 0  5432 db.devops.lab.
_redis._tcp     IN  SRV   10 0  6379 cache.devops.lab.

; ──────────────────────────────────────────────
; Wildcard Record (catch-all)
; ──────────────────────────────────────────────
*       IN  A     192.168.10.10     ; Any undefined subdomain → web server
```

---

## Step 5: Create the Reverse Zone File

Create `config/zones/db.192.168.10`:

```dns
$TTL    300
$ORIGIN 10.168.192.in-addr.arpa.

@   IN  SOA   ns1.devops.lab. admin.devops.lab. (
            2024030401
            3600
            900
            604800
            300
)

@       IN  NS    ns1.devops.lab.

; Reverse mappings
10      IN  PTR   www.devops.lab.
20      IN  PTR   api.devops.lab.
30      IN  PTR   db.devops.lab.
40      IN  PTR   cache.devops.lab.
50      IN  PTR   monitor.devops.lab.
60      IN  PTR   mail.devops.lab.
```

---

## Step 6: Start the DNS Server

```bash
docker-compose up -d

# Check if it's running
docker ps

# Check logs for any errors
docker logs dns-primary
```

---

## Step 7: Test Your DNS Server! 🧪

### Basic Queries

```bash
# Query A records
echo "=== A record for devops.lab ==="
dig @localhost -p 5053 devops.lab A +short

echo ""
echo "=== A record for api.devops.lab ==="
dig @localhost -p 5053 api.devops.lab A +short

echo ""
echo "=== A record for db.devops.lab ==="
dig @localhost -p 5053 db.devops.lab A +short
```

### CNAME Resolution

```bash
echo "=== CNAME for blog.devops.lab ==="
dig @localhost -p 5053 blog.devops.lab +noall +answer

echo ""
echo "=== CNAME for grafana.devops.lab ==="
dig @localhost -p 5053 grafana.devops.lab +noall +answer
```

### MX Records

```bash
echo "=== Mail servers ==="
dig @localhost -p 5053 devops.lab MX +noall +answer
```

### TXT Records

```bash
echo "=== TXT records ==="
dig @localhost -p 5053 devops.lab TXT +noall +answer
```

### SOA Record

```bash
echo "=== SOA record ==="
dig @localhost -p 5053 devops.lab SOA +multiline
```

### SRV Records (Service Discovery)

```bash
echo "=== HTTP service ==="
dig @localhost -p 5053 _http._tcp.devops.lab SRV +noall +answer

echo ""
echo "=== PostgreSQL service ==="
dig @localhost -p 5053 _postgresql._tcp.devops.lab SRV +noall +answer

echo ""
echo "=== Redis service ==="
dig @localhost -p 5053 _redis._tcp.devops.lab SRV +noall +answer
```

### Reverse Lookup

```bash
echo "=== Reverse lookup: 192.168.10.20 ==="
dig @localhost -p 5053 -x 192.168.10.20 +noall +answer

echo ""
echo "=== Reverse lookup: 192.168.10.30 ==="
dig @localhost -p 5053 -x 192.168.10.30 +noall +answer
```

### Wildcard Test

```bash
echo "=== Wildcard: random.devops.lab ==="
dig @localhost -p 5053 anything.devops.lab +short

echo ""
echo "=== Wildcard: test123.devops.lab ==="
dig @localhost -p 5053 test123.devops.lab +short
```

### NXDOMAIN Test (Should fail — no reverse for .70)

```bash
echo "=== Non-existent reverse record ==="
dig @localhost -p 5053 -x 192.168.10.70
# Should return NXDOMAIN status
```

---

## Step 8: Modify a Record and Test

### Add a new record

Edit `config/zones/db.devops.lab` and add:
```dns
staging IN  A     192.168.10.70
```

**Important**: Increment the serial number! Change `2024030401` to `2024030402`.

### Reload the DNS server

```bash
# Restart to pick up changes
docker-compose restart dns-primary

# Test the new record
dig @localhost -p 5053 staging.devops.lab +short
# Should return: 192.168.10.70
```

---

## Step 9: Clean Up

```bash
docker-compose down
```

---

## 🏆 What You Learned

- ✅ How to set up a BIND9 authoritative DNS server
- ✅ How to write forward and reverse zone files
- ✅ How to configure BIND (named.conf)
- ✅ How DNS record types work in practice (A, CNAME, MX, TXT, SRV, PTR)
- ✅ How wildcard records work
- ✅ How to update records and reload the server

**Next → [Lab 03: DNS Troubleshooting](./lab-03-troubleshooting.md)**
