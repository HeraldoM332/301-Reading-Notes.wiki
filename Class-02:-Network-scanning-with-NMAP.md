## This is important, because as future IT professionals we must understand ports and their purposes. How we can use this information and utilize it to develop our skills

## What is a port? Describe it with an analogy that would help a family member understand.

A port is basically something where you can plug something in and it communicates to it like, hey let me work. 

## What does a port scanner send to a port to check the current status?

A TCP or UDP 

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.

Open, Accepted: The computer responds and asks if there is anything it can do for you.

Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”

Filtered, Dropped, Blocked: The computer doesn’t even bother to respond

## What is the difference between TCP and UDP?

TCP requests an ACK packet from computer
UDP is slower, but works best when you send a specific request

## List and describe the ports used for the following:

### Telnet- Uses TCP port 23. Allows you to connect to that device remotely, and you’re able to view information on the single terminal screen.

### SSH- Communicates over TCP port 22. If you need to connect to a switch, a router, or firewall, or any other server on the network using this terminal communication. 

### DNS- UDP protocol using port 53. Communication is commonly used to convert the name that you’re typing in to the IP address of the service. (In some instances uses TCP, but still port 53)

### SMTP- TCP port 25. Server-to-server communication and it’s one of the most common ways to send email messages over the internet. Using an encrypted form with TLS uses TCP port 587

### HTTP- Uses TCP port 80. Communicates to a web server

### HTTPS- TCP port 443. It's more so encrypted communication to a web server

### RDP- TCP port 3389. Provides shared desktop view

### Ping- Considered ICMP there is no specific port number for this

## Things I want to know more about

How often we will be dealing with ports or if its more so in the area of network security only. 

## Resources: 

https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/

https://www.varonis.com/blog/port-scanning-techniques

