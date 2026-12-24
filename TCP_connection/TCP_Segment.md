after DNS resolution we get the IP address corresponding to hostname `api.hospital.com` and port implicitly from url scheme ,for example port `443` if https request 

and application demand the connection to destination IP and destination port (destination Ip,destination port) to the web server 

the Web server usually run by this simple command 
```python  
uvicorn app.main:app --port 8000
```
but behind the scene OS do a lot of work 

the OS then creates network endpoint to start listening for connection ,
```text
socket()
```
Bind the Socket(bind()):it attaches the socket with specific IP and  port(the ephimeral port choosen by OS to start listening the connection for application/FastApi server(in our case))
 for example:
 ```text
 127.0.0.1:8000
 ```
 Starts Listening (listen()): The server now waits for clients to connect, like browsers or API calls.

Once the socket is in the listening state, the OS manages two internal queues to organize incoming connections:
https://miro.medium.com/v2/resize:fit:1100/format:webp/1*tD1WgP_LxnTEz1q-sFcNqA.png

Pending queue()-Holds connections that are still completing the TCP three-way handshake.
Accept Queue()-Stores connections that are fully established and ready for the web server to handle.

When the handshake finishes, the OS automatically moves that connection from the pending queue to the accept queue.
Finally, the web server calls the accept() function to pick up the ready connection and start exchanging data with the client.

## To understand How TCP connection eastablished ( 3 way Handshake process in detail )we need to understand the TCP segment structure 

![alt text](TCP_segment_structure-1.png)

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
My sequence number space starts around 1000.
And the server needs to tell the client: Mine starts around 7000.

4. Acknowledgement Number: A 32-bit field that holds the acknowledgement number, i.e, the byte number that the receiver expects to receive next. It is an acknowledgement for the previous bytes being received successfully. 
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

5. Header Length (HLEN): This is a 4-bit field that indicates the length of the TCP header by a number of 4-byte words in the header, i.e if the header is 20 bytes(min length of TCP header), then this field will hold 5 (because 5 x 4 = 20) and the maximum length: 60 bytes, then it'll hold the value 15(because 15 x 4 = 60). Hence, the value of this field is always between 5 and 15. 

6. Control flags: These are 6 1-bit control bits that control connection establishment, connection termination, connection abortion, flow control, mode of transfer etc. Their function is: 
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

