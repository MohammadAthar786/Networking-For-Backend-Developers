after DNS resolution we get the IP address corresponding to hostname `api.hospital.com` and port implicitly from url scheme we have discussed it earlier ,for example- port `443` if https request 

and now the Front-end application demand the connection to destination IP and destination port (destination Ip,destination port) to the web server (uvicorn in our case )

suppose our Fast-Api application is deployed and its  Web-server(uvicorn) running as a process on our Machine (assuming backend server is deployed on the different machine from Frontend Application)
Fast-Api Web server(uvicorn) usually run by this simple command :
```python  
uvicorn app.main:app --port 8000
```
this command made uvicorn to run as a process just like other process like Chrome, VS code 

## The Fundamental Problem

Suppose another machine wants to communicate with our Uvicorn process.

The IP address identifies the destination machine(our Machine from Frontend Application perspective). But there can be  hundreds of processes running on our machine.

How will the operating system know which application should receive the incoming network data on our Machine ?
![alt text](<The Fundametal Problem.png>)

This is where the concept of a **socket** comes into the picture.

![alt text](Socket.png)

Think of it as an interface between the application and the OS networking stack.

Uvicorn does not directly interact with the network Interface card(NIC) or construct TCP segments. It uses sockets to communicate with the operating system's networking stack.

## How does Uvicorn obtain a socket ?

it request the OS to create one via socket Api interface and bind but that is performed under the hood when we run the command to start and listening on server 
```bash
uvicorn app.main:app --port 8000
```
conceptually the equivalent code run:
```python
import socket

# Create a TCP socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

## AF_INET-I want to use IPv4.
## SOCK_STREAM — I want stream-based communication using TCP in this example.

# Bind the socket to a local IP address and port 
server_socket.bind(("127.0.0.1", 8000))

# Start listening for incoming TCP connections
server_socket.listen()
```
Each application has its own socket for receiving connections.

But how can the operating system determine which socket an incoming TCP connection belongs to?

Uvicorn communicates this information to the OS through the bind() operation.
Through this operation, Uvicorn is essentially telling the OS:
```text
Associate my socket with the local IP address 127.0.0.1 and port 8000.
```
![alt text](<Socket binding with local ip and port.png>)

This is why each listening socket needs an associated local IP address and port.

### How does this help the operating system?

Suppose all three applications have bound their respective TCP sockets and started listening.

The operating system maintains internal information about these sockets.

![alt text](<Conceptual reppresentation of socket information used by OS.png>)

Now suppose a TCP connection request arrives with destination IP 127.0.0.1 and destination port 8000.
![alt text](Demultiplexing.png)

This process of directing incoming network traffic to the appropriate socket is known as demultiplexing.

The table above is a simplified conceptual representation, not the actual internal kernel data structure.

Once the socket is in the listening state, the OS manages two internal queues to organize incoming connections:
https://miro.medium.com/v2/resize:fit:1100/format:webp/1*tD1WgP_LxnTEz1q-sFcNqA.png

Pending queue()-Holds connections that are still completing the TCP three-way handshake.
Accept Queue()-Stores connections that are fully established and ready for the web server to handle.

When the handshake finishes, the OS automatically moves that connection from the pending queue to the accept queue.
Finally, the web server calls the accept() function to pick up the ready connection and start exchanging data with the client.

## Important 

A machine can have multiple network interfaces and multiple IP addresses simultaneously.

![alt text](<Different Interface cards in Machine .png>)


### What is 127.0.0.1?

127.0.0.1 is the commonly used IPv4 loopback address, also referred to as localhost.

It allows an application to communicate with another application running on the same machine using the OS networking stack.

The network data does not physically leave your machine.

Suppose both Chrome and Uvicorn are running on your laptop.

You start Uvicorn using:
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```
Then you open Chrome and visit:
```text
http://127.0.0.1:8000/patients
```
![alt text](<Same machine communication without internet.png>)

A TCP connection can be established between Chrome and Uvicorn even though both applications are running on the same machine.

You don't even need an internet connection for this communication.

### What if your friend wants to access your FastAPI application?

Suppose your friend is connected to the same Wi-Fi network.

Your friend cannot access your application using:
```text
http://127.0.0.1:8000
```
Because 127.0.0.1 on your friend's machine refers to their own machine, not yours.

Even if your friend uses your laptop's Wi-Fi IP address:
```text
http://192.168.1.10:8000
```
they still cannot connect because Uvicorn is bound exclusively to 127.0.0.1:8000, not 192.168.1.10:8000.

### Binding Uvicorn to your Wi-Fi IP address
Now suppose you start Uvicorn using:
```bash
uvicorn app.main:app --host 192.168.1.10 --port 8000
```
under the hood the equivalent bind operation
```python
server_socket.bind(("192.168.1.10", 8000))
```
You are telling the OS:
```text
Associate my socket specifically with the local IP address 192.168.1.10 and port 8000.
```
Now your friend can potentially access your backend using:
```text
http://192.168.1.10:8000/patients
```
![alt text](<Same wifi connection.png>)

provided the firewall and network configuration permit the connection.


### What is 0.0.0.0?
Suppose you don't want to restrict Uvicorn to any particular local IPv4 address.

Instead of specifying an individual IP address, you run:
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
conceptually:
```python
server_socket.bind(("0.0.0.0", 8000))
```
In the context of binding, 0.0.0.0 means:

Listen for connections addressed to any of the local IPv4 addresses of this machine on port 8000.

It is known as the IPv4 wildcard address, or INADDR_ANY.
![alt text](<connection to all Interface allowed.png>)

binding to 0.0.0.0 does not automatically make your backend publicly accessible over the internet. Firewalls, NAT, routing and other network configurations determine that.

Also, clients should use an actual reachable destination IP address, not 0.0.0.0.

## Different Deployment Scenarios

### Scenario 1 — Hosting FastAPI on your laptop

```bash 
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
Your laptop is connected to your home Wi-Fi router.

![alt text](<Local Deployment setup.png>)

A remote client cannot normally connect directly to 192.168.1.10 because it is a private IP address and is not publicly routable over the internet.

To make your backend reachable, you would typically require:
1. A reachable public IP address.
2. Port forwarding configured on your router.
3. Firewall rules allowing incoming connections.
4. Uvicorn listening on the appropriate local IP address and port.

We will cover these **Port-forwarding** **Firewall** in detail in internet layer

### Deployment on Cloud server

Suppose we rent a virtual machine from a cloud provider to deploy your Application.

The cloud provider makes a public IP address available for your server.

For example:
```text
Public IP: 203.0.113.10
```
![alt text](<Deployment on Cloud.png>)

Now a permitted remote client can establish a TCP connection with your server.


The cloud provider may map the public IP to your machine's private IP internally. That is why the public IP does not necessarily have to be directly assigned to a network interface inside your virtual machine.

## Scenario 3: Production backend Nginx 
 we will see it later in detail 

## To understand How TCP connection eastablished ( 3 way Handshake process in detail )we need to understand the TCP segment structure 

![alt text](TCP_segment_structure.png)

Header fields
1. Source Port Address: A 16-bit field that holds the port address of the application that is sending the data segment. 

2. Destination Port Address: A 16-bit field that holds the port address of the application in the host that is receiving the data segment. 

3. Sequence Number: A 32-bit field that holds the sequence number, i.e, the byte number of the first byte that is sent in that particular segment. It is used to reassemble the message at the receiving end of the segments that are received out of order. 
   
Suppose the application eventually sends:
```text
   HELLO
```
That's 5 bytes.

TCP conceptually numbers bytes:
```text
H    E    L    L    O
100  101  102  103  104
```
A TCP segment carrying those bytes might contain:
```text
Sequence Number = 100
Data = "HELLO"
```
Meaning:

The first byte in this TCP segment has byte-sequence number 100.

So sequence numbers help TCP detect:
```text
missing data
duplicated data
out-of-order data
how much has been acknowledged
```

TCP does not normally begin at: 0

each side chooses an initial ISN
for example:
```text
Client ISN = 1000

Server ISN = 7000
```
Real values are effectively much larger 32-bit numbers, but we'll use small numbers to make the mechanics understandable.

This is precisely why SYN exists.

The client needs to tell the server:
```text
My sequence number space starts around 1000.

And the server needs to tell the client: 
```text
Mine starts around 7000.
```

1. Acknowledgement Number: A 32-bit field that holds the acknowledgement number, i.e, the byte number that the receiver expects to receive next. It is an acknowledgement for the previous bytes being received successfully. 
Suppose i recieve:
```text
Sequence Number = 100
Data length = 5 bytes
```
those bytes occupies :
```text
100
101
102
103
104
```
So my ACK becomes:
```text
ACK=105
```
Meaning:Everything through byte 104 arrived successfully. Send me byte 105 next.

1. Header Length (HLEN): This is a 4-bit field that indicates the length of the TCP header by a number of 4-byte words in the header, i.e if the header is 20 bytes(min length of TCP header), then this field will hold 5 (because 5 x 4 = 20) and the maximum length: 60 bytes, then it'll hold the value 15(because 15 x 4 = 60). Hence, the value of this field is always between 5 and 15. 

2. Control flags: These are 6 1-bit control bits that control connection establishment, connection termination, connection abortion, flow control, mode of transfer etc. Their function is: 
```text
URG ACK PSH RST SYN FIN
 0   0   0   0   1   0
```
SYN =1
means this packet has SYN flag set
```text
| Flag    | Purpose                                             |
| ------- | --------------------------------------------------- |
| SYN     | Synchronize sequence numbers / establish connection |
| ACK     | Acknowledgment field is meaningful                  |
| FIN     | Sender has finished sending                         |
| RST     | Immediately reset/abort connection                  |
| PSH     | Ask receiver to deliver data promptly               |
| URG     | Urgent pointer is meaningful                        |
| ECE/CWR | Used with ECN congestion signaling                  |

```

7. Window size: This field tells the maximum size size of recive buffer the reciever can accept 

Suppose a client is downloading data from a FastAPI/Uvicorn server.
```text
Server  -------------------->  Client
       sending TCP data
```
Assume the client currently has 6000 bytes of free space in its TCP receive buffer.
It can advertise:
```text
Window Size = 6000
```
That means:

“You may have up to 6000 bytes outstanding that I have not yet acknowledged.”
Example:
Suppose the server's next sequence number is:
```text
SEQ=1000
```
and the client advertises:
```text
ACK = 1000
Window = 6000
```
This means the client expects byte 1000 next and is willing to receive bytes roughly in this range:
```text
1000 ---------------------- 6999
           6000 bytes
```
So the server could send multiple segment without waiting after every one :
```text
Segment 1
SEQ = 1000
Length = 1500

Segment 2
SEQ = 2500
Length = 1500

Segment 3
SEQ = 4000
Length = 1500

Segment 4
SEQ = 5500
Length = 1500
```
Now the server has sent :
```text
6000 bytes outstanding
```

So it has filled the advertised receive window.
```text
Receiver window

1000                                      7000
 |-----------------------------------------|
              6000 bytes

[1500][1500][1500][1500]

all currently allowed
```
Until the client acknowledges some of that data, the server cannot keep pushing unlimited data.
Now imagine the client application reads 3000 bytes from its receive buffer. That frees space.
The client can send an ACK like:
```text
ACK = 4000
Window = 6000
```
Why ACK = 4000?

Because it has successfully received bytes:
```text
1000 ... 3999
``` 
now expects :4000
The important part is that the window moves forward.

Before:
```text
Allowed range:

1000 ---------------------- 6999
```
After 
```text
Allowed range:

4000 ---------------------- 9999
```
This is why it's called a sliding window.

You can visualize it like this:
```text
Sequence-number space

1000   2500   4000   5500   7000   8500   10000
 |------|------|------|------|------|------|

Initial window:

[============== 6000 bytes ==============]
1000                                      7000


After ACK advances to 4000:

              [============== 6000 bytes ==============]
              4000                                      10000
```
The key idea is TCP does not normally do this:
```text
send one segment
wait for ACK
send next segment
wait for ACK
```
Instead it can do:
```text
SEND
SEND
SEND
SEND
      ↓
     ACK
SEND
SEND
...
```
So the flow is :
```text
Client buffer has lots of room
        ↓
Large receive window
        ↓
Server may send lots of outstanding data


Client buffer fills
        ↓
Smaller receive window
        ↓
Server reduces outstanding data


Buffer full
        ↓
Window = 0
        ↓
Server pauses
```
One subtle point: the TCP header's classic Window Size field is only 16 bits, so its raw maximum is:
```text
65535 bytes
```

1. Checksum: checksum tells TCP whether the received bits were damaged.

2.  Urgent pointer: This field (valid only if the URG control flag is set) is used to point to data that is urgently required that needs to reach the receiving process at the earliest. The value of this field is added to the sequence number to get the byte number of the last urgent byte.
```text
  0                   15 16                  31
  +---------------------+---------------------+
  |     Source Port     |  Destination Port   |
  +---------------------+---------------------+
  |              Sequence Number              |
  +-------------------------------------------+
  |           Acknowledgment Number           |
  +----+------+-------------------------------+
  |DOFF|      | CWR ECE URG ACK PSH RST SYN FIN|
  +----+------+-------------------------------+
  |      Window Size     |      Checksum       |
  +----------------------+----------------------+
  |    Urgent Pointer    |
  +----------------------+
  |        Options ...                         |
  +-------------------------------------------+
  |              Application Data             |
  +-------------------------------------------+
  ```
   
