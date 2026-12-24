## 🧭 Step 4: The Recursive DNS Resolver begins the full DNS lookup process by querying the DNS hierarchy.

This step includes 3 sub-steps:

```
Step 4.1 → Contact Root DNS Server  
Step 4.2 → Contact TLD Server (.com, .org, etc.)  
Step 4.3 → Contact Authoritative Name Server (for www.api.hospital.com)
```

## Step 4.1: Contact the Root DNS Server

The Root DNS servers are the top of the DNS hierarchy — the first point of contact in a full DNS resolution if the resolver doesn’t already know anything.

They don’t have exact IPs of websites.

But they know which TLD servers (like .com, .org, .in, etc.) handle which domain types.

### 🌐 There Are 13 Logical Root Servers

These are named from A to M:
```text
a.root-servers.net
b.root-servers.net

...

m.root-servers.net
```
🧠 Physical Copies:

Each of these 13 logical servers has hundreds of physical copies around the world, using Anycast routing to provide fast local access.
Suppose a root server identity has this simplified IP:198.41.0.4

Anycast
```text
Same IP → many server instances
```
There may be physical instances in many places:
```text
Delhi       → 198.41.0.4
Singapore   → 198.41.0.4
London      → 198.41.0.4
New York    → 198.41.0.4
```
```text
             ┌→ Delhi server
198.41.0.4 ──┼→ Singapore server
             ├→ London server
             └→ New York server
```
So although there are "13 root servers," they’re mirrored globally to prevent bottlenecks.

for example If we're in India, our DNS query might be routed like this:
```text
our recursive resolver
        |
        | packet to 198.41.0.4
        v
 Internet routers
        |
        | choose best BGP route
        v
Nearby root-server instance
```
A resolver in Europe might send a packet to that exact same IP:198.41.0.4 but the Internet could route it to a London instance instead.

The routing decision is mainly driven by **BGP — Border Gateway Protocol**. Different networks advertise that they can reach the same IP prefix.
```text
                 Same Anycast IP
                     192.0.2.10

        Delhi            Singapore          London
          |                  |                 |
        AS300              AS300             AS300
          |                  |                 |
      advertises         advertises        advertises
      192.0.2.0/24       192.0.2.0/24      192.0.2.0/24
           \                 |                /
            \                |               /
             ------ Internet BGP ------------
                       |
                       v
                    Your ISP
                       |
                chooses best route
                       |
                       v
                 Delhi instance
```
Anycast = same IP announced from multiple locations. BGP sees multiple possible routes and selects one according to routing policy and attributes, so traffic usually reaches a convenient nearby network instance.

### 🔄 What Happens in This Step?

Let’s say the resolver is trying to resolve:
```
www.api.hospital.com
```
It asks the Root DNS Server:
```
"Who can tell me about .com domains?"
```
✅ The root server replies:
```
“I don’t know `api.hospital.com`, but here are the nameservers responsible for .com domains.”
```
It returns the IP addresses of the TLD servers for .com.


✉️ Type of Query Sent

The query is a recursive query sent by your DNS resolver.

The root server responds with a referral, not a final answer.

📦 Sample Response

If you run:

dig www.api.hospital.com +trace

You’ll see:
```text
.                        518400  IN  NS  a.root-servers.net.
                         ...
;; Received 117 bytes from 8.8.8.8#53(8.8.8.8) in 20 ms
```

This shows your resolver contacting the root, and receiving NS records for the next level.

### Step 4.2: Contacting the TLD Server — the next layer of the DNS hierarchy after the Root server.

✅ Step 4.2: Contact the TLD DNS Server

📌 What is a TLD Server?
TLD stands for Top-Level Domain — like:

| TLD    | Meaning                  |
| ------ | ------------------------ |
| `.com` | Commercial domains       |
| `.org` | Organizations            |
| `.in`  | India                    |
| `.edu` | Educational institutions |
| `.net` | Network providers        |

Each TLD is managed by a TLD Name Server — a set of DNS servers responsible for domains under that TLD.

🧠 What Does the TLD Server Do?

It doesn’t know the exact IP address of www.api.hospital.com, but it knows who is the authoritative DNS server for api.hospital.com.


🔄 Query Flow in This Step

The resolver sends a query to the .com TLD server:
```text
"Who handles DNS for api.hospital.com?"
```
The TLD server responds with:
```
"Ask these name servers → ns1.exampledns.com, ns2.exampledns.com"
```
These are the authoritative name servers for api.hospital.com.

Then the resolver ask the authoritative DNS server for the domain:
```text 
 What is the A record for www.apihospital.com?
 ```
 The authoritative server may responds
 ```text
 www.apihospital.com
A
203.0.113.25
TTL = 300
```
Now the recursive resolver has the final answer.

It caches that answer for the TTL duration and sends it back to your operating system:
```text
Recursive Resolver
        |
        | 203.0.113.25
        v
Your Computer
```
Complete flow:
```text
Browser
   ↓
Browser DNS cache
   ↓
OS DNS cache
   ↓
Recursive DNS Resolver
   ↓
Resolver cache
   ↓
Root DNS server
   ↓
.com TLD DNS server
   ↓
Authoritative DNS server for apihospital.com
   ↓
Recursive Resolver
   ↓
Your computer
   ↓
Browser
```