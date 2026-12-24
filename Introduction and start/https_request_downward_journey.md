suppose  frontend has a button :

```text 
viewDoctor
```
the user clicks it:

behind the scenes 
React/javascript  executes :

```javascript
fetch("https://api.hospital.com/doctors/15")
```
by default `fetch()` makes a `GET` request, so browser creates an HTTP request like:
```http
GET /doctors/15 HTTP/1.1
Host: api.hospital.com
Accept:
...
```

Deep down:

A simple React/Javascript version:
```javascript
function ViewDoctorButton() {

  async function viewDoctor() {

    const response = await fetch(
      "https://api.hospital.com/doctors/15"
    );

    const doctor = await response.json();

    console.log(doctor);
  }

  return (
    <button onClick={viewDoctor}>
      View Doctor
    </button>
  );
}
```

browser's internal  url-parser recieves url

```text
https://api.hospital.com/doctors/15
```
browser's internal  url-parser extracts approximately: 

```text
scheme = https
hostname = api.hospital.com
path = /doctors/15
port = 443        # default because (scheme/protocol) is HTTPS
```
Potentially there can also be other fields :
```text
query
fragment
userinfo
```
example:
```text
https://api.example.com/users/42?full=true#profile
```
breaks down approximately as:
```text
scheme = https
host   = api.example.com
path   = /users/42
query  = full=true
fragment = profile
```
**#profile** is normally handled by the browser and is not sent to the HTTP server

now we have domain name from the url extracted in the field **host** by url-parser but we need IP address to identify a machine connected over the Internet


the internet needs IP address ,but host=`api.hospital.com` is Domain name 

so first DNS resolution will takes place (It is dicussed in great detail in a separate file):

```text
api.hospital.com
↓
DNS resolution
↓
some IP address
```
so after DNS , browser knows:
```text
Destination IP=54.85.120.22
Destination Port=443
```
because HTTPS listen on Port 443

### Why do we need Destination port if DNS already gives us the IP address ?

IP address identifies a machine /interface on the internet while port identifies the network endpoint/process /service on that machine(the process/service communicating via network internet needs a network endpoint/port which is assigned by OS's TCP/IP stack )

for example:
One server might have 
```text
Public IP: 203.0.113.20

|Network endpoint| |
|---|---|
|22|     → SSH|
|80 |→ HTTP|
|443|    → HTTPS|
|5432 |  → PostgreSQL|
|6379 |  → Redis|
```
so this is `203.0.113.20` not enough

TCP need :
```text
Destination IP   = 203.0.113.20
Destination Port = 443
```

#### Where does `443` comes from ?

Not normally from DNS 
It comes from URL scheme/protocol:
```text
http://example.com       → default port 80
https://example.com      → default port 443
```
we can explicitly overrides it also:
```text
https://api.example.com:8443/doctors/15
```
then destination port :
```text
destination port = 8443
```


### DNS happens before the main HTTP connection

Browser needs:
```text
api.hospital.com → IP address
```
browser checks in this order:

```text
Browser DNS cache
    ↓
OS DNS cache
    ↓
configured DNS resolver
```
eventually it might recieves :
```text
A record: Ipv4
api.hospital.com → 203.0.113.20
```
or IPv6:
```text
AAAA:
api.hospital.com → 2001:db8:...
```
Note:
DNS is also a `network traffic` but we are not going in detail over this we will discuss it in detail after while 

after DNS resolution browser knows :
```text
Server IP   = 203.0.113.20
Server port = 443
```

## Client also need a source port

The  source port tells the network where on your local device the server's reply should be sent back.

Detailed Explanation:
```text
When the server sends HTTP response data back to you, the IP packets are sent to your device's IP address. Once those packets arrive at your network interface, your operating system looks at the destination port inside the incoming TCP packet (which matches your original source port) to deliver the data to the correct application and thread.
```
suppose your browser has an IP address:
```text
Private IP = 192.168.1.20
```
### How source port is assigned ?

Unlike the destination port (which is determined by the URL protocol/scheme(http/https)), the source port is usually not part of the URL and is not chosen by the browser logic itself:

1.Browser request a new-network socket from the OS

2.OS chooses an ephemeral source port (The operating system's TCP stack automatically picks an unused port from its ephemeral port range (typically 49152–65535 on modern OSs)). 
3.The port remains assigned for the duration of that TCP connection and is released back to the pool once the connection closes.

Every TCP connection on the internet is uniquely identified across the entire network by a unique combination of four pieces of information, known as a 4-Tuple:

|Component|Example Value|Who Decides It|Purpose|
|---|---|---|---|
Source IP-|192.168.1.50|-Assigned to your device|Identifies your device on the network|
|Source Port|51234|Operating System (OS)|Identifies the specific socket/tab on your device|
|Destination IP|104.18.2.35|DNS Lookup (api.hospital.com)|Identifies the destination server|
|Destination Port|443|Extracted from URL scheme (https)|Identifies the destination service (HTTPS)|

for example:
```text
source IP   = 192.168.1.20 
source port = 53142

destination IP   = 203.0.113.20
destination port = 443
```
So the TCP connection is identified by something like: 
```text
192.168.1.20:53142  →  203.0.113.20:443
```
This pair matters because your machine might simultaneously have:
```text
Chrome tab 1:
192.168.1.20:53142 → google.com:443

Chrome tab 2:
192.168.1.20:53143 → hospital.com:443

Python app:
192.168.1.20:53144 → hospital.com:443
```
Note: Before DNS resolution completion the http/https message is formed conceptually logical representation by browser exist 

Suppose the request conceptually formed by browser  is :
```text
GET /api.hospital.com/doctors/15 HTTP/1.1
Host: api.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
Connection: keep-alive
```
this example deliberately omits the other browser generated headers for clarity 
Anatomy of HTTP request/response:
![alt text](HTTP_message_Anatomy-1.png)

the http text message we are seeing here, in memory are just raw bytes what we are seeing here is readable representation of raw bytes  

What about line breaks?

The HTTP/1.1 request line and header lines are terminated using CRLF bytes.
```text
CR = 0x0D
LF = 0x0A
```
the plain text corresponding to these bytes (ascii) representation:
```text
\r\n
```
The separation between headers and the message body is represented by:
```text
\r\n\r\n
```
The receiving HTTP parser understands these boundaries because both the sender and receiver follow the same protocol specification. 


the plain text/raw bytes of HTTP request is sent only after  TCP connection exist between your local machine and server 

### TCP 3 way handshake 

we will see the more detail How it happen after learning TCP segments in detail (here only know that a TCP connection is eastablished(Frontend(browser) connected to network endpoint of the process the request on the frontend is intended for on server IP adress  ) by a mechanism callled TCP 3 way handshake  ) 
how it actually happens we will see later when we study TCP segments in detail 

### HTTPS require TLS 

the `HTTPS request` message at application level   in memory is just stream of bytes after encoding (let's say UTF-8 encoding ) 

---

### Lets understand two terms Encoding and serialization with POST request Method case

we have discussed `GET` request example till now let's discuss `POST` request example to understand 

![alt text](image.png)

the Frontend developer may have written written JavaScript Code like this:
```javascript
const patient = {
    name: "Ahmed Khan",
    age: 25,
    gender: "Male"
};

const response = await fetch(
    "https://api.hospital.example.com/patients",
    {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        credentials: "include",
        body: JSON.stringify(patient)
    }
);
```
the patient data till now exists as a JavaScript object
```javascript
const patient = {
    name: "Ahmed Khan",
    age: 25,
    gender: "Male"
};
```
an in-memory data structure. Its internal representation cannot simply be sent over the internet with the expectation that Python will understand it(our backend server written in Python )
```javascript
JSON.stringify(patient)
```
Produces a JSON string:
```json
{"name":"Ahmed Khan","age":25,"gender":"Male"}
```
This process is known as **serialization**

🧠 If you have noticed earlier  **ViewButton** function :
```javascript
function ViewDoctorButton() {

  async function viewDoctor() {

    const response = await fetch(
      "https://api.hospital.com/doctors/15"
    );

    const doctor = await response.json();

    console.log(doctor);
  }
``` 
this line:
```javascript
const doctor = await response.json();
```
here we are serializing also since the doctor details sent by Backend server might be Python Object so we need to convert it into JSON so that our JavaScript application Frontend can understand it 

we have serilized it 
```json
{"name":"Ahmed Khan","age":25,"gender":"Male"}
```
but this is still plain text string (JSON string)
but we know over the network bytes sequence is transmitted so **Encoding** simply means converting this into sequence of bytes Example of Encoding system (ASCII, UTF-8 )
---
Now Coming back to our original Topic 

for normal HTTP protocol application layer bytes becomes TCP payload , but for HTTPS protocol HTTPS message itself generally does not directly becomes TCP payload 

Instead
```text
HTTP
 ↓
TLS encryption
 ↓
TLS records
 ↓
TCP
```

so let's say our request conceptually is:
```text
GET /doctors/15 HTTP/1.1
Host: api.hospital.com
Accept: application/json
Authorization: Bearer xyz
```
TCP see something more like:

```text
TLS ciphertext bytes
```
not 
```text
GET /doctors/15...
```
plain text representation bytes 

before encrypted HTTP communication client and server perform a TLS handshake 

### TLS handshake 
Discussed in Separate File 

### TCP/IP model

Application
    ↓
Transport
    ↓
Internet
    ↓
Link
    ↓
Physical network


## Application layer → TLS

Suppose HTTP message at application level  is conceptually:
```text
GET /doctors/15 HTTP/1.1
Host: api.hospital.com
...
```
these are just bytes in memory after serialization and encoding :(serialization of Body in case of `POST` request) 
```text
byte0 byte1 .....byte4999
```
FastAPI/starlette doesn't send raw bytes to TCP (Transport layer)
It communicate with Uvicorn through `ASGI interface` .

FastApi app:
```python
from fastapi import FastAPI

app = FastAPI()
```
ASGI interface:
```python
await app(scope, receive, send)
```
scope   → information about the request
receive → function to receive request-body events
send    → function to send response events
```text
                  Uvicorn
                    │
        ┌───────────┼────────────┐
        │           │            │
      scope      receive       send
        │           │            │
        └───────────┼────────────┘
                    ↓
              FastAPI app
```
what does the ASGI compatible means:

server gives the application an interface to communicate with server in Fast API uvicorn provide scope , recieve and send to the application to communicate with uvicorn 

The server-side flow :
```text
FastAPI
   ↓
Starlette /
 ASGI
   ↓
Uvicorn
   ↓
HTTP response bytes
   ↓
TLS
   ↓
TCP
   ↓
IP
   ↓
Ethernet / Wi-Fi
   ↓
Client
```
1. FastAPI → ASGI

FastAPI/Starlette does not directly send raw bytes to TCP.

It communicates with Uvicorn through the ASGI interface using `send()`

First, it sends the response metadata:

await send({
    "type": "http.response.start",
    "status": 200,
    "headers": [
        (b"content-type", b"application/json")
    ]
})

Then it sends the response body:

await send({
    "type": "http.response.body",
    "body": b'{"doctor_id":15,"name":"Dr. Ahmed"}',
    "more_body": False
})

For a larger/streaming response, the body can be sent through multiple ASGI body messages:
```text
ASGI body message 1 → chunk 1
ASGI body message 2 → chunk 2
ASGI body message 3 → chunk 3
...
ASGI body message N → final chunk
```
For example, a 5,000-byte response body could conceptually be:

ASGI body chunks:
```text
┌──────────────┐
│ 2,000 bytes  │ more_body=True
└──────────────┘
       ↓
┌──────────────┐
│ 2,000 bytes  │ more_body=True
└──────────────┘
       ↓
┌──────────────┐
│ 1,000 bytes  │ more_body=False
└──────────────┘
```
2. ASGI → Uvicorn

Uvicorn receives these ASGI messages through the `send()` callable it provides to the ASGI application.

Uvicorn processes:

http.response.start
        ↓
HTTP response status + headers

http.response.body
        ↓
HTTP response body bytes

Uvicorn then constructs/sends the actual HTTP response.

Conceptually:

ASGI messages
      ↓
Uvicorn
      ↓
HTTP response byte stream

The ASGI chunk boundaries are not network-layer boundaries.

3. Uvicorn → TLS

Because the connection is HTTPS, Uvicorn's transport is TLS-enabled.

The HTTP response bytes are passed into the TLS implementation.

Suppose the total HTTP response data is:

```text
5,000 bytes
```
The TLS layer receives application bytes through the TLS interface.

The way those bytes are supplied may involve one or more writes/chunks.

TLS then performs its own recordization and encryption.

For example, it could produce:

TLS Record 1
┌────────────────────────────┐
│ TLS header                 │
│ encrypted HTTP data        │
│ authentication/tag        │
└────────────────────────────┘

If the entire 5,000 bytes fit into one TLS record, one possible result is:
```text
HTTP application data
       5,000 bytes
            ↓
          TLS
            ↓
    One TLS record
            ↓
     encrypted bytes
```
Important: ASGI body chunks do not automatically become TLS records one-to-one. TLS record boundaries are determined by the TLS implementation and how its API is used.

4. TLS → TCP

After TLS encryption, the TLS layer produces an encrypted byte stream.

For example:
```text
TLS encrypted data
≈ 5,000 bytes + TLS overhead
            ↓
        TCP socket
```
TCP does not know that these bytes contain TLS records they just see them a stream of bytes it doesn't care what they represent .

TCP simply sees:

encrypted byte stream

and independently divides/transmits the stream according to TCP's mechanisms.

Conceptually, if the resulting data were 5,021 bytes and MSS were 1,460:

TCP:

1460 + 1460 + 1460 + 641

These TCP segment boundaries do not have to match TLS record boundaries.

```text
Complete server-response picture
FastAPI
   │
   │ ASGI send()
   ▼
ASGI messages
   │
   │ response.start
   │ response.body chunks
   ▼
Uvicorn
   │
   │ HTTP serialization/output
   ▼
HTTP response bytes
   │
   │ application bytes
   ▼
TLS
   │
   │ TLS recordization
   │ encryption
   ▼
TLS encrypted records
   │
   │ encrypted byte stream
   ▼
TCP
   │
   │ segmentation/transmission
   ▼
IP
   │
   ▼
Ethernet/Wi-Fi
   │
   ▼
Client
```

The key distinction
```text
ASGI chunk
     ≠
HTTP message boundary
     ≠
TLS record boundary
     ≠
TCP segment boundary
     ≠
Ethernet frame boundary
```

Each is created/handled by a different layer or interface.

TLS takes the application bytes and creates TLS records.

Conceptually:

```text
TLS Record
┌────────────────────────┐
│ TLS record header      │
├────────────────────────┤
│ encrypted HTTP bytes   │
├────────────────────────┤
│ authentication/tag     │
└────────────────────────┘
```
For a 5,000-byte HTTP message, if TLS puts all 5,000 plaintext bytes into one record:

```text
HTTP application data
        │
        │ 5000 bytes
        ▼
      TLS
        │
        ▼
TLS Record
┌──────────────────────────────┐
│ Header                       │
├──────────────────────────────┤
│ Encrypted 5000-byte data     │
├──────────────────────────────┤
│ Authentication/tag           │
└──────────────────────────────┘
```
The resulting encrypted TLS bytes are then passed toward the TCP socket.

TLS record boundaries, ASGI chunk boundaries, socket-write boundaries, and TCP segment boundaries are independent.

so now 

```text
HTTP request bytes
      ↓
TLS processing
      ↓
encrypted TLS bytes
```
TLS bytes become TCP's byte stream

TCP sees :
```text
byte byte byte byte byte ...
```
For HTTPS, those are TLS bytes.

Suppose application/TLS gives TCP:

```text
5000 bytes
```
TCP may divide them:
```text
Segment 1 → 1460 bytes
Segment 2 → 1460 bytes
Segment 3 → 1460 bytes
Segment 4 → 620 bytes
```
the exact sizes depends on things :
```text
MSS-
MTU-
TCP options--
OS networking stack-
congestion-
buffering-
offloading-
```
###  Why approximately 1460 bytes appears frequently

Ethernet commonly has:
```text
MTU = 1500 bytes
```
An ordinary IPv4 packet might need:
```text
IPv4 header = 20 bytes
TCP header  = 20 bytes
```
Therefore:
```text
1500
- 20 IP
- 20 TCP
--------
1460 TCP payload
```
Hence common TCP MSS:
```text
1460 bytes
```
But don't treat 1460 as a universal constant.

TCP segment structure
```text
TCP Segment

┌──────────────────────────────┐
│ Source Port                  │
│ Destination Port             │
│ Sequence Number              │
│ Acknowledgment Number        │
│ Flags                        │
│ Window Size                  │
│ Checksum                     │
│ Options                      │
├──────────────────────────────┤
│ TCP Payload                  │
│ e.g. TLS bytes               │
└──────────────────────────────┘
```
Minimum TCP header:
```text
20 bytes
```
It can be larger if options exist.
typically
```text 
60 bytes
```

### What does the TCP headers actually tells the reciever ?

```text
Source Port      = 53142
Destination Port = 443
Sequence         = 10001
ACK              = 8000
Flags            = ACK
...
```
Destination port tells server OS:
```text
the HTTP request belongs  to the connection/service associated with port 443.
```
Sequence number helps TCP say:
```text
These payload bytes belong at this position in the byte stream.
```
If segments arrive like:
```text
Segment C
Segment A
Segment B
```
TCP can reorder them logically:
```text
A → B → C
```
If B is lost:
```text
A → [missing] → C
```
TCP mechanisms result in missing data being retransmitted.
Thus application eventually gets an ordered reliable byte stream.

suppose the application/TLS layer has let's say 3000 bytes to send :

from the application's point of view it just gives TCP something conceptually like:
```text 
byte 1
byte 2
byte 3
...
byte 3000
```
TCP views this as one continuous ordered byte stream:
```text
[1][2][3][4][5]...[2999][3000]
```
Now TCP still has to put those bytes onto the network. It cannot usually send unlimited bytes in one IP packet, so internally it may divide that stream into TCP segments.
for example:
```text
TCP byte stream:

[1........................................3000]

                ↓ segmentation

Segment 1: bytes 1–1000
Segment 2: bytes 1001–2000
Segment 3: bytes 2001–3000
```
Each segment gets its own TCP header:
Segment 1
┌──────────────────────┐
│ TCP Header           │
│ Sequence = 1         │
├──────────────────────┤
│ bytes 1–1000         │
└──────────────────────┘

Segment 2
┌──────────────────────┐
│ TCP Header           │
│ Sequence = 1001      │
├──────────────────────┤
│ bytes 1001–2000      │
└──────────────────────┘

Segment 3
┌──────────────────────┐
│ TCP Header           │
│ Sequence = 2001      │
├──────────────────────┤
│ bytes 2001–3000      │
└──────────────────────┘
Those are the TCP segments.
But here is the crucial part:

The receiving application does not normally receive "Segment 1, Segment 2, Segment 3"
The network might deliver them in a weird order:
```text
Segment 2 arrives
Segment 1 arrives
Segment 3 arrives
```
TCP looks at the sequence numbers:
```text
Segment 2 → starts at byte 1001
Segment 1 → starts at byte 1
Segment 3 → starts at byte 2001
```
and reconstructs:
```text
bytes 1 → 3000
```
Then the application sees a continuous stream:
```text
[1][2][3][4]...[3000]
```
It doesn't care how many TCP segments were involved.
The recieving application decides how much to read at a time 
