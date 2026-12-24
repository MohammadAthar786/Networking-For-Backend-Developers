Suppose you type :
```text
https://api.hospital.com/doctors/15
```
and press Enter then first browser internal url-parser parses URL conceptually into:
```text
scheme = https
hostname = api.hospital.com
path = /doctors/15
port = 443        # default because scheme/protocol is HTTPS
```
the internet needs  IP address but `api.hospital.com` is Domain name ,
So DNS resolution needed to find the IP address corresponding to Domain name `api.hospital.com`

## How does DNS resolution happens ?

###  STEP 1: Check Browser Cache

Browser checks if it has recently resolved this domain name from a previous request.
If yes, and the cached value hasn't expired (based on TTL - Time To Live), it uses that IP address.

🧠 Why? Fastest method — no network call needed.

📌 What is Browser DNS Cache?

Your web browser (Chrome, Firefox, Edge, etc.) maintains a ```small DNS cache``` that stores previously resolved domain-to-IP mappings.

This helps speed up browsing by avoiding redundant DNS lookups if the same site is visited again.

🔍 Why is Browser Cache Checked First?

Because it's the fastest possible source — no system calls, no file lookups, no network queries.
If the browser already knows the IP of `www.example.com`, it can immediately reuse it without asking the OS or network.

## Deep down:

### How it works ?

Let’s say we type https://www.google.com into  Chrome browser.

1. Browser checks its internal DNS cache:

```text
Key: www.google.com
Value: 142.250.195.36
```
Also stores: TTL (Time to Live) value

1. If the IP is found and TTL hasn’t expired, it immediately:Skips the rest of DNS resolution steps
Starts the TCP connection with that IP

2. If not found or expired:Browser passes control to OS layer (**Step2** )

⏱️ TTL — The Time Bomb ⏳

TTL (Time To Live) is set by the **authoritative DNS server** (not fear by its name  we will see it later ).

Determines how long the browser can reuse a cached IP.

When TTL expires, that record is removed from the browser’s cache.

### How can we check Browser DNS cache IP addresses ?

🧭 Chrome

```text
(chrome://net-internals/#dns) ->in the address bar
```
we'll see a list of cached DNS entries

![alt text](Browser_dns_cache.png)

You can also click “Clear host cache”


🟣 Microsoft Edge

Based on Chromium, so steps are same as Chrome.

✅ Clear DNS Cache:

Type in address bar:
```
edge://net-internals/#dns
```
Hit Enter.
![alt text](edge_browser_dns_cache.png)
Click "Clear host cache".

## STEP 2: OS DNS cache 

After checking its own memory (Step 1), the browser asks the OS DNS resolver (DNS client library in the operating system) to resolve the domain.

Before making any network request, the OS checks its local DNS cache, which stores previously resolved IP addresses for domains — just like the browser, but OS-wide.

Note:
```text
So the OS caches DNS records centrally for reuse by all apps/services .
```
## Deep Down

### ⚙️ What Happens Under the Hood?

Suppose we type www.api.hospital.com into our browser.

✅ Internal  Flow:

Browser doesn’t have the domain cached,in its cached memory

It sends request to OS DNS resolver,OS looks into its DNS cache

If it finds a non-expired record:🟢 Returns IP address to browser immediately

Skips all network DNS lookups

If not found or expired:

🔴 Goes to next steps: check hosts file (Step 3)

⏱️ TTL Still Matters Here

TTL (Time to Live) is stored with each record in the OS cache also .
Once TTL expires, the record is purged, and resolution will continue to Step 3 and beyond.


#### Checking OS DNS cache
```bash
ipconfig /displaydns
```
![alt text](OS_dns_cache.png)

### Interpretation of DNS cache :

Interpret it like this:
```text
Record Name = the domain for which Windows(OS) looked up
Record Type 1 = an A record, meaning IPv4
A (Host) Record = the IPv4 address returned
```
so Windows learned:
```text
ab.chatgpt.com->104.18.32.47
```
this line 
```text
No records of type AAAA
```
means Windows did not get an IPv6 address for that name. AAAA is the DNS record type for IPv6.

The most important field in **ipconfig/displaydns** are: 

| Field             | Meaning                             |
| ----------------- | ----------------------------------- |
| `Record Name`     | Hostname being cached               |
| `Record Type 1`   |cached record is-> A record = IPv4   |
| `Record Type 28`  |cached record is AAAA record = IPv6  |
| `Record Type 5`   | CNAME = alias                       |
| `Record Type 12`  | PTR = reverse DNS                   |
| `Time To Live`    | Remaining cache lifetime in seconds |
| `A (Host) Record` | Cached IPv4 address                 |
| `Section: Answer` | This was part of the DNS answer     |

#### Record Type 5


Record Type 5 — CNAME

A CNAME record maps one domain name to another domain name instead of directly mapping it to an IP address.

suppose your request is 
```text
www.apihospital.com
```
The DNS response might say:
```text
www.apihospital.com
    CNAME
    api-prod.cloudprovider.net
```
that means:
```text
www.apihospital.com
        ↓ alias of
api-prod.cloudprovider.net
```
But the browser ultimately needs an IP address, so DNS resolution continues:
```text
api-prod.cloudprovider.net
        ↓ A record
203.0.113.25
```
So the complete chain is:
```text
www.apihospital.com
        ↓ CNAME
api-prod.cloudprovider.net
        ↓ A
203.0.113.25
```
Suppose you visit https://www.apihospital.com
,After DNS resolution, your Windows DNS cache might contain entries like these:
```text
www.apihospital.com
----------------------------------------
Record Name . . . . . : www.apihospital.com
Record Type . . . . . : 5
Time To Live  . . . . : 300
Data Length . . . . . : 8
Section . . . . . . . : Answer
CNAME Record  . . . . : api-prod.cloudprovider.net
```
```text
api-prod.cloudprovider.net
----------------------------------------
Record Name . . . . . : api-prod.cloudprovider.net
Record Type . . . . . : 1
Time To Live  . . . . : 600
Data Length . . . . . : 4
Section . . . . . . . : Answer
A (Host) Record . . . : 203.0.113.10
```
The important thing is:
```text
CNAME does not normally contain an IP address
```
it contains another domain name 
for example:
```text
Record Name : www.apihospital.com
Record Type : 5
CNAME Record : api-prod.example.net
```
#### Why we need it?

Suppose we maintain three domains:
-api.hospital.com
-patient.apihospital.com
-admin.apihospital.com


![alt text](<Why we need CNAME.png>)

All three are hosted on the same server.
If the server's IP address changes, you only need to update the A record of api-prod.cloudprovider.net, rather than updating the IP address for every domain individually.

This is particularly useful in:
- Cloud hosting
- CDN services
- Load balancers
- Custom domain configuration
- Backend application deployment
- 

#### Record Type 12 — PTR

PTR means:Pointer Record

PTR performs essentially the opposite kind of lookup.

Normal DNS lookup:
```text
hostname → IP
```
for example:
```text
www.apihospital.com
        ↓
203.0.113.25
```
PTR:
```text
IP → hostname
```
For example:
```text
203.0.113.25
        ↓ PTR
server1.apihospital.com
```
This is called: **reverse DNS lookup**

There is one unusual thing about PTR queries: DNS doesn't literally query:
```text
203.0.113.25
```
Instead Ipv4 address are reversed and placed under :
```text
in-addr.arpa
```
Suppose the IP is :
```text
203.0.113.25
```
Reverse the octets:
```text
25.113.0.203
```
then append:
```text
.in-addr.arpa
```
giving:
```text
25.113.0.203.in-addr.arpa
```
DNS asks:
```text
What is the PTR record of
25.113.0.203.in-addr.arpa?
```
and might get:
```text
server1.apihospital.com
```
so 
```text
203.0.113.25
       ↓ reverse octets
25.113.0.203
       ↓
25.113.0.203.in-addr.arpa
       ↓ PTR
server1.apihospital.com
```
### Why PTR exist ?

PTR records exists usually for:
```text
email servers
logging
network diagnostics
server identification
anti-spam checks
```
For example, a mail server receives a connection from:
```text
203.0.113.25
```
It might perform reverse DNS:
```text
203.0.113.25
        ↓ PTR
mail.apihospital.com
```
That helps identify the machine claiming to send email.

| Record | Type | Input    | Result           | Purpose       |
| ------ | ---: | -------- | ---------------- | ------------- |
| A      |    1 | hostname | IPv4             | normal lookup |
| CNAME  |    5 | hostname | another hostname | alias         |
| PTR    |   12 | IP       | hostname         | reverse DNS   |
| AAAA   |   28 | hostname | IPv6             | IPv6 lookup   |

#### Where does the OS  DNS cache is stored ?

usually stored in RAM.

Managed by OS system components like:
```text
Windows → DNS Client service
Linux → systemd-resolved, nscd, or dnsmasq
macOS → mDNSResponder
```
## ✅ Step 3: The hosts File

The hosts file is a local configuration file on your computer that maps domain names directly to IP addresses — like a manual mini-DNS.

🧠 If a domain is found here, your system skips DNS entirely — no cache, no internet queries.hz

🗂️ Location of hosts File on Different OS

| OS      | File Path                               |
| ------- | --------------------------------------- |
| Windows | `C:\Windows\System32\drivers\etc\hosts` |
| Linux   | `/etc/hosts`                            |
| macOS   | `/etc/hosts`                            |

🧠 Why is the hosts File Checked?

Because it's the most authoritative local source. It's a way for users, sysadmins, or software to override normal DNS resolution — useful for testing, blocking, or redirecting domains.


🔍 Example Entry in hosts File
```
127.0.0.1       localhost
142.250.195.36  www.google.com
192.168.1.1     myrouter.local
```

✅ This means:

When you type www.google.com, it will go directly to 142.250.195.36

It doesn’t ask browser cache, OS cache, or any DNS server

#### ⚙️ Resolution flow including host file

If browser and OS cache miss:

OS checks hosts file->If a matching domain is found:?->🟢 IP is returned directly

If not found:->🔴 System queries DNS resolver (Step 4)

## ✏️Editing  the hosts File manually

🪟 On Windows
Open Notepad as Administrator

Open: C:\Windows\System32\drivers\etc\hosts

Add:
```
142.250.195.36 www.google.com
```
Save the file

| Feature         | `hosts` File                                    |
| --------------- | ----------------------------------------------- |
| Priority        | Highest (overrides DNS completely)              |
| Location        | OS-dependent file (`/etc/hosts`, etc.)          |
| Usage           | Manual domain → IP mapping                      |
| Scope           | System-wide                                     |
| TTL/Cache?      | ❌ No TTL — mappings are permanent until removed |
| Requires Admin? | ✅ Yes                                           |

## Step 4: Contact DNS Resolver (Recursive Resolver)

📌 What is a DNS Resolver?

A DNS Resolver (also called a recursive resolver) is a specialized server responsible for finding the actual IP address of the domain if your system can’t resolve it locally (browser cache, OS cache, or hosts file fail).

It's the first external party involved in the DNS process.

🧠 Where Is the Resolver?
| Source                 | Example                                                                |
| ---------------------- | ---------------------------------------------------------------------- |
| From your **ISP**      | Your broadband/DNS provider                                            |
| A **public resolver**  | Google (`8.8.8.8`), Cloudflare (`1.1.1.1`), OpenDNS (`208.67.222.222`) |
| A **local DNS server** | Used in corporate or university networks                               |

#### 📡 What Happens in This Step?

Scenario:
Browser → OS → hosts file = ❌
So now, the OS sends a DNS query to the resolver.

The resolver now takes charge of the entire resolution process, by finding the answer from scratch if needed.

DNS Query Sent Over Network following same TCP/IP model 
Protocol: DNS usually uses UDP (port 53) for standard lookups. (At application layer)
If the response is too big (or DNSSEC is used), it falls back to TCP.

📤 The query structure includes:
```
Query: "What is the IP address of www.example.com?"
Type: A (IPv4), AAAA (IPv6), etc.
```

#### 🔁 Resolver Behavior

The recursive resolver:

First checks its own cache

If not found, it contacts other DNS servers (root → TLD → authoritative)

Returns the final answer back to your OS

Example Timeline:
```text
You → Resolver → Root Server → .com Server → www.api.hospital.com (Authoritative Server) → IP
```

🔐 Bonus: DNS Over HTTPS/DoT

Modern resolvers like Cloudflare and Google support:
```text
DoH: DNS over HTTPS
DoT: DNS over TLS
```

These encrypt your DNS queries to protect against spying or tampering.

✅ Many browsers (like Firefox/Chrome) now support DoH directly:

Sends DNS queries over encrypted HTTPS

Bypasses your OS/ISP's default DNS resolver