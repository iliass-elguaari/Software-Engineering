# Client-Server Architecture

**In one line:** one program (the server) waits for requests, other programs (the clients) send requests and get answers back. Every click, search, message and login on the internet works like this.

## library vs framework
- **library**: code someone already wrote that *you* call when you need it. Like a toolbox
- **framework**: a structure that's already built and *it* calls your code. It leaves **slots** for you to fill in (hooks)
- easy way to remember: you call a library, a framework calls you

## how a request goes
1. your device (client) sends a small request
2. the server processes it and finds what you need
3. the answer comes back, usually in less than a second

## what a server does (its life)
1. initializes itself
2. starts **listening** for clients
3. handles what clients do: accepts connections, responds to messages, handles disconnections
4. may stop listening (no new clients, but keeps the ones it has)
5. terminates cleanly

Each connected client usually gets its own **thread** on the server, so one slow client doesn't block the others.

## thin vs fat client
- **thin client**: small and easy to download, the **server does most of the work** (like a website)
- **fat client**: bigger to download, the **client does most of the work**, so the server load is light and it can handle more clients (like a video game)

## what you need to build one
- **IP (Internet Protocol)**: moves messages from one computer to another, long messages get split into pieces
- **TCP (Transmission Control Protocol)**: sets up a connection between the two computers so they can talk back and forth, and makes sure everything arrived in order (resends what got lost)
- **host, IP address, port** = where to deliver:
  - a host is a computer, it has an IP address (numbers) and a host name
  - many servers can run on one host, each one gets its own **port** number
  - to reach a server, the client needs both the host name and the port

## OCSF (Object Client-Server Framework)
- a ready-made set of Java classes that already handles the hard networking part
- you only write the parts specific to your app (what to do when a message arrives)
- it's a framework, so it calls your methods, you fill in the slots

## example
A chat app:
- the server runs on host `chat.example.com`, port `5555`, and listens
- Alice's app (client) connects -> server accepts, gives her a thread
- Alice sends "hi" -> server gets it and forwards it to Bob's client
- Alice closes the app -> server handles the disconnection

## quick check
Netflix streams the video but your phone decodes and plays it, and the app is pretty big. Thin or fat client? Why?
(answer: closer to fat, the device does real work like decoding and the UI, the server mostly sends data)

## my handwritten pages
![Frameworks and client-server](pages/frameworks-and-client-server.jpg)
![Server lifecycle](pages/server-lifecycle.jpg)
![Thin vs fat client and TCP/IP](pages/thin-fat-client-and-tcp-ip.jpg)
