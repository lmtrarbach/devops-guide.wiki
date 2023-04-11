# Network Protocols

Network protocols are sets of rules that govern how data is transmitted over a network. They define the format and sequence of messages exchanged between network devices, and specify how data should be transferred, received, and acknowledged.

## TCP/IP

TCP/IP is a widely used protocol suite for internet communication. It provides reliable, ordered, and error-checked delivery of data over the internet. The TCP/IP protocol suite consists of several protocols, including IP (Internet Protocol), TCP (Transmission Control Protocol), and UDP (User Datagram Protocol).

## HTTP and HTTPS

HTTP (Hypertext Transfer Protocol) and HTTPS (HTTP Secure) are application-layer protocols that enable communication between web servers and clients. HTTP is the foundation of data communication on the World Wide Web, while HTTPS provides secure communication by encrypting the data exchanged between the client and the server.

```mermaid
graph LR
TCP_IP --> IP
TCP_IP --> TCP
TCP_IP --> UDP
HTTP_HTTPS --> HTTP
HTTP_HTTPS --> HTTPS
```
