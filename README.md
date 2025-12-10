# CCNA – Address Resolution (Module 9)

Quick-reference notes for NetAcad CCNA – **Module 9: Address Resolution**.  
Focus is on how devices map **IP addresses to MAC addresses** so frames can
actually be delivered on a LAN, in both IPv4 (ARP) and IPv6 (Neighbor Discovery).

I use this repo to revise:

- How a host decides if a destination is on the **same network or a remote one**.  
- How **ARP** works: requests, replies, ARP tables, and common issues.  
- How routers and switches **store and use ARP entries**.  
- How **IPv6 Neighbor Discovery (ND)** replaces ARP in IPv6 networks.  
- Typical **address-resolution problems and attacks** (broadcasts, spoofing).  

---

## Table of Contents

- [Module 9 Overview](#module-9-overview)  
- [Module Map](#module-map)  

- [9.0 Introduction](#90-introduction)  
  - [9.0.1 Why should I take this module?](#901-why-should-i-take-this-module)  
  - [9.0.2 What will I learn to do in this module?](#902-what-will-i-learn-to-do-in-this-module)  

- [9.1 MAC and IP](#91-mac-and-ip)  
  - [9.1.1 Destination on Same Network](#911-destination-on-same-network)  
  - [9.1.2 Destination on Remote Network](#912-destination-on-remote-network)  
  - [9.1.3 Packet Tracer – Identify MAC and IP Addresses](#913-packet-tracer--identify-mac-and-ip-addresses)  
  - [9.1.4 Check Your Understanding – MAC and IP](#914-check-your-understanding--mac-and-ip)  

- [9.2 ARP](#92-arp)  
  - [9.2.1 ARP Overview](#921-arp-overview)  
  - [9.2.2 ARP Functions](#922-arp-functions)  
  - [9.2.3 Video – ARP Request](#923-video--arp-request)  
  - [9.2.4 Video – ARP Operation – ARP Reply](#924-video--arp-operation--arp-reply)  
  - [9.2.5 Video – ARP Role in Remote Communications](#925-video--arp-role-in-remote-communications)  
  - [9.2.6 Removing Entries from an ARP Table](#926-removing-entries-from-an-arp-table)  
  - [9.2.7 ARP Tables on Networking Devices](#927-arp-tables-on-networking-devices)  
  - [9.2.8 ARP Issues – ARP Broadcasts and ARP Spoofing](#928-arp-issues--arp-broadcasts-and-arp-spoofing)  
  - [9.2.9 Packet Tracer – Examine the ARP Table](#929-packet-tracer--examine-the-arp-table)  
  - [9.2.10 Check Your Understanding – ARP](#9210-check-your-understanding--arp)  

- [9.3 IPv6 Neighbor Discovery](#93-ipv6-neighbor-discovery)  
  - [9.3.1 Video – IPv6 Neighbor Discovery](#931-video--ipv6-neighbor-discovery)  
  - [9.3.2 IPv6 Neighbor Discovery Messages](#932-ipv6-neighbor-discovery-messages)  
  - [9.3.3 IPv6 Neighbor Discovery – Address Resolution](#933-ipv6-neighbor-discovery--address-resolution)  
  - [9.3.4 Packet Tracer – IPv6 Neighbor Discovery](#934-packet-tracer--ipv6-neighbor-discovery)  
  - [9.3.5 Check Your Understanding – Neighbor Discovery](#935-check-your-understanding--neighbor-discovery)  

- [9.4 Module Practice and Quiz](#94-module-practice-and-quiz)  
  - [9.4.1 What did I learn in this module?](#941-what-did-i-learn-in-this-module)  
  - [9.4.2 Module Quiz – Address Resolution](#942-module-quiz--address-resolution)  

---

## Module 9 Overview

> **Goal:** Understand how IPv4 and IPv6 devices discover each other’s
> link-layer addresses (MAC) so packets can be encapsulated into frames
> and delivered on local and remote networks.

## Module Map

- **9.1 – MAC and IP**  
  How hosts use IP + subnet mask to decide if a destination is local or remote,
  and which MAC addresses are used in each case.

- **9.2 – ARP**  
  Classic IPv4 address-resolution protocol: ARP requests/replies, ARP tables,
  clearing entries, and common issues like broadcasts and spoofing.

- **9.3 – IPv6 Neighbor Discovery**  
  How ND messages (NS/NA, RS/RA, etc.) replace ARP in IPv6 and provide
  address resolution and neighbor reachability.

- **9.4 – Practice & Quiz**  
  Summary of key ideas and module quiz on MAC vs IP, ARP, and IPv6 ND.
