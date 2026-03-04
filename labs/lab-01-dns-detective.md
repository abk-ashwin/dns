# Lab 01: DNS Detective 🔍

**Objective**: Query real-world domains to understand DNS record types and resolution in practice.

**Time**: ~20 minutes  
**Tools needed**: `dig` (or `nslookup` on Windows)

---

## Exercise 1: Basic Domain Investigation

Pick **3 domains** you use daily and run these queries for each:

```bash
DOMAIN="github.com"  # Change this for each domain

echo "════════════════════════════════════════"
echo "  Investigating: $DOMAIN"
echo "════════════════════════════════════════"

echo ""
echo "➤ A Records (IPv4 addresses):"
dig $DOMAIN A +short

echo ""
echo "➤ AAAA Records (IPv6 addresses):"
dig $DOMAIN AAAA +short

echo ""
echo "➤ NS Records (Name servers):"
dig $DOMAIN NS +short

echo ""
echo "➤ MX Records (Mail servers):"
dig $DOMAIN MX +short

echo ""
echo "➤ TXT Records:"
dig $DOMAIN TXT +short

echo ""
echo "➤ SOA Record:"
dig $DOMAIN SOA +short

echo ""
echo "➤ CAA Records (Certificate authorities):"
dig $DOMAIN CAA +short
```

### ✏️ Questions to Answer
1. How many A records does the domain have? If multiple, what does that suggest?
2. What mail provider does the domain use? (Look at MX records)
3. What can you learn from the TXT records? (SPF, verification tokens?)
4. Which certificate authorities are allowed? (CAA records)

---

## Exercise 2: Follow the CNAME Chain

```bash
echo "➤ Does www.github.com use a CNAME?"
dig www.github.com CNAME +short

echo ""
echo "➤ Full trace of www.github.com:"
dig +trace www.github.com
```

### ✏️ Questions to Answer
1. Is `www.github.com` a CNAME? If so, what does it point to?
2. How many hops does the resolution take?

---

## Exercise 3: Reverse DNS Lookup

```bash
echo "➤ Who is 8.8.8.8?"
dig -x 8.8.8.8 +short

echo ""
echo "➤ Who is 1.1.1.1?"
dig -x 1.1.1.1 +short

echo ""
echo "➤ Who is 13.234.176.102?"  # (AWS Mumbai)
dig -x 13.234.176.102 +short
```

### ✏️ Questions to Answer
1. What hostname does `8.8.8.8` resolve to?
2. Do all IPs have reverse DNS entries? Why might some not?

---

## Exercise 4: Compare DNS Resolvers

```bash
DOMAIN="example.com"

echo "➤ Google DNS (8.8.8.8):"
dig @8.8.8.8 $DOMAIN +short
echo "  Query time: $(dig @8.8.8.8 $DOMAIN | grep 'Query time' | awk '{print $4, $5}')"

echo ""
echo "➤ Cloudflare DNS (1.1.1.1):"
dig @1.1.1.1 $DOMAIN +short
echo "  Query time: $(dig @1.1.1.1 $DOMAIN | grep 'Query time' | awk '{print $4, $5}')"

echo ""
echo "➤ Your default resolver:"
dig $DOMAIN +short
echo "  Query time: $(dig $DOMAIN | grep 'Query time' | awk '{print $4, $5}')"
```

### ✏️ Questions to Answer
1. Do all resolvers return the same IP?
2. Which resolver is fastest from your location?

---

## Exercise 5: Observe TTL Countdown

```bash
echo "Query 1:"
dig example.com | grep -A1 "ANSWER SECTION"
sleep 10

echo ""
echo "Query 2 (10 seconds later):"
dig example.com | grep -A1 "ANSWER SECTION"
sleep 10

echo ""
echo "Query 3 (20 seconds later):"
dig example.com | grep -A1 "ANSWER SECTION"
```

### ✏️ Questions to Answer
1. Did the TTL value decrease between queries?
2. What happens when TTL reaches 0?

---

## Exercise 6: Email Security Audit

```bash
DOMAIN="google.com"  # Try with your own domain too

echo "➤ SPF Record:"
dig TXT $DOMAIN +short | grep spf

echo ""
echo "➤ DMARC Record:"
dig TXT _dmarc.$DOMAIN +short

echo ""
echo "➤ MX Records:"
dig MX $DOMAIN +short
```

### ✏️ Questions to Answer
1. What is the SPF policy? Does it use `~all` (softfail) or `-all` (hardfail)?
2. What is the DMARC policy? (`p=none`, `p=quarantine`, or `p=reject`)
3. Which mail servers handle email for this domain?

---

## 🏆 Lab Complete!

You should now be comfortable querying any DNS record type and interpreting the results. These skills are used **daily** in DevOps work.

**Next → [Lab 02: Run Your Own DNS Server](./lab-02-own-dns-server.md)**
