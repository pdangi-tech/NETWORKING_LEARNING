# 05 - How Data Travels on a Network

Networks allow devices to exchange data. This section introduces the basic process.

## 1. Data is divided into smaller units

Large information is usually divided into smaller pieces before it is sent.

At different networking layers, these units have different names:

- **Data:** General information handled by an application or upper layer.
- **Segment:** A transport-layer unit, such as a TCP segment.
- **Packet:** A network-layer unit, such as an IP packet.
- **Frame:** A data-link-layer unit, such as an Ethernet frame.
- **Bits:** The 0s and 1s transmitted over a physical medium.

The exact names depend on the protocol being used.

## 2. A simple example

Imagine you open a website on your laptop.

1. You enter a website address in your browser.
2. Your device uses network services, including DNS when needed, to find the destination IP address.
3. Your device prepares data for transmission using the required network protocols.
4. The data travels through your local network, often through a Wi-Fi access point or switch and a router.
5. Routers forward packets toward the destination network.
6. The destination server receives and processes the request.
7. The server sends a response back.
8. Your browser displays the website.

This is a simplified explanation. Real connections can involve many networks, routers, security systems, and protocol steps.

## 3. Encapsulation: a basic idea

As data moves down the networking layers, each layer may add its own control information. This is called **encapsulation**.

```text
Application data
       |
       v
Transport segment
       |
       v
Network packet
       |
       v
Data-link frame
       |
       v
Bits sent over a medium
```

At the receiving device, the process is reversed. This is called **decapsulation**.

## 4. Wired and wireless communication

**Wired networking**
- Uses physical media such as Ethernet cables or fiber-optic cables.
- Often provides stable connections.
- Requires suitable cabling and ports.

**Wireless networking**
- Uses radio signals, such as Wi-Fi.
- Allows devices to move within coverage areas.
- Can be affected by distance, walls, interference, and congestion.

## 5. Client and server

A **client** is a device or program that requests a service.

A **server** is a device or program that provides a service.

**Example:** A browser is a client when it requests a web page. A web server provides the page.

A single computer can act as a client in one situation and a server in another.

## 6. Check your understanding

1. Why is data divided into smaller units?
2. What is a packet?
3. What does a router do with packets?
4. What is encapsulation?
5. What is the difference between a client and a server?
