# Week 1, Day 1: How the Internet, IP Addresses and HTTP Work

## Goal for today

By the end you can explain, without jargon, what happens when you type a website address into a browser, and you've looked at a real HTTP request yourself.

## 1. How the internet works

The internet is a huge set of networks connected to each other. Your phone or laptop is a device on one of those networks. When you visit a site, your device asks another computer (a server) to send you something, and the request hops across many routers until it reaches the server.

The simple picture:

1. Your device connects to your home or mobile network.
2. Your network connects to an Internet Service Provider (ISP).
3. ISPs connect to each other.
4. Your request travels across those links to the server and the answer travels back.

Data doesn't travel as one big lump. It's cut into small pieces called packets. Each packet carries a destination address and gets reassembled at the other end. If a packet gets lost, it can be sent again.

Security angle: every hop is a place where traffic could be seen or altered if it isn't protected. That is why encryption (HTTPS) matters.

## 2. IP addresses

An IP address is the address of a device on a network, like a street address for a house. Packets need it to know where to go.

- **IPv4:** four numbers from 0 to 255, like `192.168.1.10`. There are about 4.3 billion possible addresses, which isn't enough for every device.
- **IPv6:** a much longer format, like `2001:db8::1`, created to solve that shortage.
- **Public IP:** the address the rest of the internet sees. Your ISP assigns it to your router.
- **Private IP:** an address used inside your home or office network. These ranges are reserved: `10.x.x.x`, `172.16.x.x` to `172.31.x.x`, and `192.168.x.x`. They aren't reachable directly from the internet.

Your router uses NAT (network address translation) so many private devices can share one public IP.

### DNS: names to numbers

People use names like `example.com`. Computers need IP addresses. DNS (the Domain Name System) is the lookup service that turns the name into the number. Think of it as a phone book.

Security angle: if an attacker can tamper with DNS answers, they can send you to the wrong server. This is one reason DNS security is its own topic later.

## 3. Basic HTTP requests

HTTP is the language a browser and a web server use to talk. The browser sends a **request**, the server sends back a **response**.

A simple request looks like this:

```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: curl/8.0
Accept: */*
```

Plain English: "Please give me the page at /index.html. I'm asking example.com. I'm using curl."

A simple response looks like this:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<html> ... page content ... </html>
```

Plain English: "Here it is, all fine (200). It's an HTML page, 1256 bytes long."

### The parts to know

- **Method:** what you want to do. `GET` fetches something. `POST` sends data, like a login form.
- **Path:** which resource you want on that server.
- **Headers:** extra details about the request or response.
- **Status code:** the server's short answer.
  - `200` OK
  - `301` / `302` moved, go somewhere else
  - `403` forbidden, you're not allowed
  - `404` not found
  - `500` server error
- **Body:** the actual content.

### HTTP vs HTTPS

Plain HTTP sends everything readable. HTTPS wraps HTTP in encryption (TLS), so anyone watching the network sees that you connected to a server but not what you asked for or what came back.

## 4. Hands-on (about 20 minutes)

Only use these against sites you're allowed to visit normally. `example.com` is a safe test domain.

Check that a host is reachable:

```
ping example.com
```

Look up its IP address:

```
nslookup example.com
```

See a full HTTP exchange, including headers:

```
curl -v http://example.com
```

Then try the encrypted version and compare:

```
curl -v https://example.com
```

Find your own private IP:

- Windows: `ipconfig`
- Mac or Linux: `ifconfig` or `ip addr`

For extra practice, open your browser's developer tools (F12), go to the Network tab, reload a page and click one request to see its headers and status code.

## 5. Check yourself

Answer these in your own words without looking back:

1. What is a packet and why is data split into them?
2. What's the difference between a public and a private IP?
3. What does DNS do?
4. What is the difference between a request and a response?
5. What does a 404 mean? A 403?
6. Why is HTTPS safer than HTTP?

## 6. My notes

- What I found easiest:
- What confused me:
- Output of `nslookup example.com`:
- Status code I saw with `curl -v`:

## Next

Week 1, Day 2: ports, TCP vs UDP and what a connection actually is.
