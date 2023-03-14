# What is a Port Scanner and How Does it Work?
1. What is a port?
    - A port is a virtual location where networking communication starts and ends.
2. What does a port scanner send to a port to check the current status?
    - A TCP or UDP network packet
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
    - **Open, Accepted** - Computer responds and asks if there is anything it can do for you.
    - **Closed, Not Listening** - Computer responds that "This port is currently in use and unavailable at this time"
    - **Filtered, Dropped, Blocked** - Computer doesn't even bother to respond
4. What is the difference between TCP and UDP?
    - **TCP** - Sends packets in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful
    - **UDP** - connectionless protocol, programs using UDP just send the data, if you miss it you wont get it again.
# Common Ports
1. List and describe the ports used for the following:
- Telnet
    - Port 23 - allows remote connection - no encryption
- SSH
    - Port 22 - same as Port 23 but adds encryption
- DNS
    - Port 53 - Domain Name System
- SMTP
    - Port 25 - for communicating in the clear
    - Port 587 - for encrypted communication
- HTTP
    - Port 80 -  used by the hypertext transfer protocol, which sends information between the client and the server over a nonencrypted communications channel.
- HTTPS
    - Port 443 - same as port 80 with added encryption
- RDP
    - Port 3389 - Provides network access for a remote user over an encrypted channel
- Ping
    - no specific port


### Things I want to know more about.