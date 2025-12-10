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


---

## 9.0 Introduction

### 9.0.1 Why should I take this module?

- Hosts and routers both build **routing tables** and need to know how to
  send and receive data across networks.
- You *could* manually configure MAC and IP address information, but this
  would be slow and error-prone.
- Instead, protocols like **ARP (IPv4)** and **ND (IPv6)** automatically
  discover the correct MAC addresses for given IPs.
- As a network admin you must understand:
  - How this automatic address resolution works.
  - How to **troubleshoot** when it fails.
  - How attackers can **abuse ARP/ND** (spoofing/poisoning).

This module uses explanations, videos, and Packet Tracer activities to
help cement your understanding.

### 9.0.2 What will I learn to do in this module?

**Module Title:** Address Resolution  

**Module Objective:**  
Explain how **ARP** and **ND** enable communication on a network.

**Topics & Objectives:**

| Topic Title         | Topic Objective                                                  |
|---------------------|------------------------------------------------------------------|
| **MAC and IP**      | Compare the roles of the **MAC address** and the **IP address**. |
| **ARP**             | Describe the **purpose and operation of ARP**.                   |
| **Neighbor Discovery** | Describe how **IPv6 Neighbor Discovery** operates.           |

---

## 9.1 MAC and IP

### 9.1.1 Destination on Same Network

When a host sends a packet to another device **on the same Ethernet LAN**:

- Each device has:
  - A **physical address** (Layer 2 MAC).
  - A **logical address** (Layer 3 IPv4/IPv6).
- The **Layer 2 Ethernet frame** contains:
  - **Destination MAC:** the MAC of the **destination host’s NIC**.
  - **Source MAC:** the MAC of the **source host’s NIC**.
- The **Layer 3 IP packet** contains:
  - **Source IP:** IP of the sending host.
  - **Destination IP:** IP of the receiving host.

Key idea:

- For **same network** communication, both:
  - Destination **IP** = final host.
  - Destination **MAC** = final host.

If the sender does not know the destination MAC yet, it will use ARP (IPv4)
or ND (IPv6) to discover it, then send a **unicast** frame directly to that MAC.

---

### 9.1.2 Destination on Remote Network

When the destination IP is on a **remote network**:

- The final **destination IP** is on another subnet (behind a router).
- The **first hop** for the source host is its **default gateway (router)**.

For the **first frame** leaving the source host:

- **Source MAC:** MAC of the source host’s NIC.
- **Destination MAC:** MAC of the **router’s local interface** (default gateway).
- **Source IP:** IP of the source host.
- **Destination IP:** IP of the **remote host** (does not change).

At each router hop:

- The router **decapsulates** the incoming frame.
- It looks at the **destination IP**, decides the next hop.
- It **re-encapsulates** the IP packet in a new frame:
  - New **source MAC** = MAC of the router’s outgoing interface.
  - New **destination MAC** = MAC of the next-hop device (another router or the final host).

Key idea:

- For **remote destinations**:
  - Destination **IP** = final host (end-to-end).
  - Destination **MAC** = **next hop** (changes hop-by-hop).

---

### 9.1.3 Packet Tracer – Identify MAC and IP Addresses

> Packet Tracer activity where you capture PDUs for **local** and **remote**
> pings and see how MAC and IP addresses change (or stay the same). 

**Objectives**

- Gather **PDU information** for:
  - Local network communication (same subnet).
  - Remote network communication (different subnet via router).
- Observe:
  - How **MAC addresses** change at each hop.
  - How **IP addresses** remain constant end-to-end.
  - How switches, hubs, APs, and routers treat frames and PDUs.

**Key Observations**

- For **local pings**:
  - MAC **source/destination** are the two local hosts.
  - IP **source/destination** are the same two hosts.
  - Switches forward frames based on MAC, but do not change MAC/IP fields.
- For **remote pings**:
  - IP addresses stay **172.x → 10.x** from end to end.
  - MAC addresses change at:
    - Source host → default gateway.
    - Between router interfaces.
    - Router → remote host.
- Hubs repeat everything they hear on all ports; switches forward based on
  their **MAC address table**.
- Wireless AP bridges between wired and wireless but does not change the
  end-to-end IP addresses.

(You’ll fill in the actual tables in Packet Tracer with At Device, Dest MAC,
Src MAC, Src IPv4, Dest IPv4.)

---

### 9.1.4 Check Your Understanding – MAC and IP

#### Question 1  
**Q:** What destination MAC address would be included in a frame sent from a source device to a destination device on the same local network?

- A broadcast MAC address of FF-FF-FF-FF-FF-FF.  
- The MAC address of the local router interface.  
-  **The MAC address of the destination device.**

**Why?**  
On the same LAN, once ARP has resolved the address, the sender uses a
**unicast frame** directly to the destination host’s NIC.

---

#### Question 2  
**Q:** What destination MAC address would be included in a frame sent from a source device to a destination device on a remote local network?

- The MAC address of the destination device.  
- A broadcast MAC address of FF-FF-FF-FF-FF-FF.  
-  **The MAC address of the local router interface.**

**Why?**  
For remote networks, the first hop is the **default gateway**. The frame is
addressed to the router’s MAC, and the router then forwards the packet
toward the remote network.

---

#### Question 3  
**Q:** What two protocols are used to determine the MAC address of a known destination device IP address (IPv4 and IPv6)?

- ND  
- DNS  
- DHCP  
- ARP  

 **Correct protocols:**

- **ARP** – Address Resolution Protocol for **IPv4**.  
- **ND** – IPv6 **Neighbor Discovery** (ICMPv6 NS/NA messages) for **IPv6**.

**Why?**  
- ARP maps **IPv4** addresses to MAC addresses on a LAN.  
- IPv6 doesn’t use ARP; instead, **Neighbor Discovery** performs the same
  role, resolving IPv6 addresses to MAC addresses and maintaining neighbor
  reachability information.

---

### 9.2 ARP

ARP (Address Resolution Protocol) is used with **IPv4** to map a known IP
address to a **MAC address** so a frame can be built and sent on the local LAN.
Every ARP mapping is stored temporarily in an **ARP table / ARP cache** in RAM.

---

#### 9.2.1 ARP Overview

- Every IPv4 device on an Ethernet network has:
  - A **MAC address** (Layer 2, physical).
  - An **IPv4 address** (Layer 3, logical).
- When a device sends an Ethernet frame, it includes:
  - **Destination MAC address**
    - If the destination IPv4 is on the **same network** → MAC of the destination host.
    - If the destination IPv4 is on a **different network** → MAC of the **default gateway**.
  - **Source MAC address**
    - MAC of the sender’s NIC.
- To send to another host on the same local IPv4 network, a device must know both:
  - The **destination IPv4 address**, and  
  - The **destination MAC address** → discovered using **ARP**.
- ARP provides two core functions:
  - Resolve IPv4 addresses to MAC addresses.
  - Maintain a table of IPv4–MAC bindings (ARP table / ARP cache).

---

#### 9.2.2 ARP Functions

- When the network layer hands a packet down to the data link layer to be
  encapsulated in an Ethernet frame, the host consults its **ARP table** to
  find the **destination MAC** for the needed IPv4 address.
- The device searches its ARP table:
  - If the destination IPv4 is on the **same network** → look up that IPv4.
  - If the destination IPv4 is on a **remote network** → look up the IPv4 of
    the **default gateway**.
- Each ARP table entry binds:
  - `IPv4 address ↔ MAC address`.
- If the mapping **exists**:
  - The MAC is used as the **destination MAC** in the Ethernet frame.
- If the mapping **does not exist**:
  - The host **creates and sends an ARP request** (broadcast) to learn the MAC.
- The ARP table temporarily caches mappings for LAN devices so repeat traffic
  does not require a new ARP request each time.

---

#### 9.2.3 Video – ARP Request (Local Destination)

Example: **PC A → PC C on same network**

- PC A has a packet:
  - Source IP: `192.168.1.110` (PC A)
  - Destination IP: `192.168.1.50` (PC C)
- Because source and destination IPs are on the **same subnet**, the
  **destination MAC must be PC C’s MAC**.
- Steps:
  1. PC A checks its **ARP cache** for `192.168.1.50`.
  2. No entry → packet is **held** while PC A builds an **ARP request**:
     - Target IPv4 = `192.168.1.50`
     - Target MAC = **unknown**.
  3. The ARP request is sent as a **broadcast frame**.
  4. The switch floods the broadcast out all ports except the incoming one.
  5. All devices receive and inspect the ARP request:
     - PC B compares its own IPv4 with the target IPv4 → no match → **no reply**.
     - Router R1 also checks the target IPv4 → no match → **no reply**.
     - PC C sees that the target IPv4 **matches its own** → it is the target.
  6. PC C will now generate an **ARP reply** back to PC A (next section).

Key idea: **ARP requests are broadcasts** used to ask “Who has this IPv4?
Tell me your MAC.”

---

#### 9.2.4 Video – ARP Operation: ARP Reply

Continuing the previous example (PC A → PC C):

- PC C received the ARP request and determined it was the **intended target**.
- It generates an **ARP reply** containing:
  - Its own IPv4 address (`192.168.1.50`).
  - Its own MAC address.
- The ARP reply is sent as a **unicast frame**:
  - **Destination MAC = MAC of PC A**.
- PC A receives the ARP reply and:
  1. Extracts the **sender IPv4** and **sender MAC**.
  2. Adds this mapping to its **ARP cache**.
  3. Takes the original packet (which was on hold) and sets the
     **destination MAC** in the Ethernet header to PC C’s MAC.
  4. Sends the frame toward PC C.

Key ideas:

- **ARP replies are unicasts** to the requester.
- Once the mapping is cached, PC A can send traffic directly without
  another ARP request (until the entry times out).

---

#### 9.2.5 Video – ARP Role in Remote Communications

Example: **PC A → Remote host (10.1.1.10)**

- PC A has a packet:
  - Source IP: `192.168.1.110` (PC A)
  - Destination IP: `10.1.1.10` (remote network)
- Because the destination is on a **remote network**, the Ethernet frame’s:
  - **Destination MAC must be the MAC of the default gateway**, not of 10.1.1.10.
  - Default gateway IPv4 = `192.168.1.1` (router R1).
- Steps:
  1. PC A checks its ARP cache for `192.168.1.1`.
  2. If no entry → packet is held, and PC A creates an **ARP request**:
     - Target IPv4 = `192.168.1.1`
     - Target MAC = unknown.
  3. The ARP request is a **broadcast** on the LAN and is flooded by the switch.
  4. Hosts receive the request and compare their IPv4 with the target IPv4:
     - Other PCs: not a match → no reply.
     - Router R1: match → it is the **intended target**.
  5. R1 sends an **ARP reply (unicast)** to PC A with:
     - Its own IPv4 address (`192.168.1.1`).
     - Its MAC address (e.g. `00-0D`).
  6. PC A adds this mapping (`192.168.1.1` → R1 MAC) to its ARP cache.
  7. PC A now sets **destination MAC = router R1’s MAC** and forwards the frame.

Key idea:  
For **remote destinations**, the ARP process is used to learn the MAC address
of the **default gateway**, not of the remote host itself.

---

#### 9.2.6 Removing Entries from an ARP Table

- ARP entries are **not permanent**; each device has an **ARP cache timer**.
- If an ARP entry is not used for a certain time, it is automatically removed.
  - The actual timeout depends on the operating system.
  - Example: newer Windows versions may keep entries only **15–45 seconds**
    if not used.
- After an entry is removed, the device must **ARP again** when it needs that
  IPv4–MAC mapping in the future.
- Administrators can use commands to:
  - Manually remove specific ARP entries.
  - Clear the entire ARP table.

Key idea:  
**Dynamic ARP entries age out automatically**, ensuring the ARP cache stays
fresh and accurate.

---

#### 9.2.7 ARP Tables on Networking Devices

**On Cisco routers**

- Command: `show ip arp`
- Typical columns:
  - **Protocol** – e.g. Internet (IPv4).
  - **Address** – IPv4 address.
  - **Age (min)** – how long since the entry was updated.
  - **Hardware Addr** – MAC address.
  - **Type** – usually `ARPA` for Ethernet.
  - **Interface** – router interface for that mapping.

**On Windows 10 PCs**

- Command: `arp -a`
- Output includes for each interface:
  - **Internet Address** – IPv4 address.
  - **Physical Address** – MAC address.
  - **Type** – `dynamic` (learned via ARP) or `static` (manually added).

Key idea:  
Both routers and hosts maintain ARP tables and provide commands to **inspect**
the current IPv4–MAC mappings.

---

#### 9.2.8 ARP Issues – ARP Broadcasts and ARP Spoofing

**ARP Broadcasts**

- ARP requests are **Layer 2 broadcasts**.
- Every device on the LAN must receive and process them.
- On a typical business network, normal ARP traffic is small and has little
  impact.
- If many devices power on and ARP at once, ARP traffic can briefly become
  heavy and **reduce performance** on the local segment.

**ARP Spoofing / ARP Poisoning**

- A threat actor can exploit ARP to redirect traffic:
  - Victim sends an ARP request for an IPv4 (e.g. the **default gateway**).
  - Attacker replies with **their own MAC address** instead of the real one.
  - The victim updates its ARP cache with a **false mapping**:
    - e.g. `192.168.1.1 → attacker’s MAC`.
  - Now the victim sends traffic intended for the default gateway to the
    attacker, enabling sniffing, modification, or man-in-the-middle attacks.
- Enterprise switches provide mitigation features such as
  **Dynamic ARP Inspection (DAI)**, which can detect and block invalid ARP
  replies.

Key idea:  
ARP is simple and has **no built-in authentication**, so it can be abused for
spoofing. Security devices must add protection on top of ARP.

---

## 9.2.9 Packet Tracer – Examine the ARP Table

**PT activity:** 9.2.9 – *Packet Tracer: Examine the ARP Table*

**Objectives**

- Examine an **ARP request** on a local network.
- Inspect a **switch MAC address table**.
- Follow how ARP works in **remote communications** (through a router).

**Addressing Snapshot (from the activity)**

- **Router0 G0/0:** `0001.6458.2501`
- **Router1 G0/0:** `00E0.F7B1.8901`
- **Host 10.10.10.2 (WLAN):** `0060.2F84.4AB6`
- **Host 10.10.10.3 (WLAN):** `0060.4706.572B`
- **Host 172.16.31.2 (F0):** `000C.85CC.1DA7`
- **Host 172.16.31.3 (F0):** `0060.7036.2849`
- **Host 172.16.31.4 (G0):** `0002.1640.8D75`

---

### Part 1 – Examine a Local ARP Request

1. On **172.16.31.2**, open *Command Prompt* and clear the ARP cache:

   ```bash
   arp -d
   ```

2. Switch to **Simulation** mode and run:

   ```bash
   ping 172.16.31.3
   ```

   - The host cannot send the ICMP packet until it knows the destination MAC, so it first sends an **ARP broadcast**.

3. Click **Capture/Forward** once:
   - Watch the **ARP frame** move to **Switch1** while the ICMP PDU is held.
   - Open the PDU and note the **destination MAC address** (broadcast).

4. Continue stepping with **Capture/Forward** and answer in your notes:

   - How many copies of the ARP PDU did **Switch1** create?
   - Which **IP address** finally accepted the ARP request (target host)?
   - After the reply, what happened to the **source and destination MAC addresses** in the Ethernet header?
   - How many copies of the PDU did the switch make for the **ARP reply**?

5. When the ARP process finishes, the ICMP packet reappears:
   - Open the ICMP PDU and verify that the **source/destination MACs** now match the **source/destination IPs**.

6. Switch back to **Realtime** mode so the ping completes, then on 172.16.31.2 run:

   ```bash
   arp -a
   ```

   - Note which **IP address** the new MAC entry corresponds to.
   - In general: *an end device issues an ARP request whenever it needs a MAC address for an IPv4 destination that is not already in its ARP cache.*

Use this section to write your own answers to all the reflection questions from the activity.

---

### Part 2 – Examine a Switch MAC Address Table

1. Still on **172.16.31.2**, generate more traffic:

   ```bash
   ping 172.16.31.4
   ```

2. On **10.10.10.2**, open *Command Prompt* and:

   ```bash
   ping 10.10.10.3
   ```

   - Count how many echo replies are **sent and received** for each ping.

3. On **Switch1**, go to the **CLI** tab and run:

   ```bash
   show mac-address-table
   ```

   - Compare the MAC entries with the **addressing table** above. Which ports learned which MAC addresses?

4. On **Switch0**, run the same command:

   ```bash
   show mac-address-table
   ```

   - Note that **multiple MAC addresses** can be associated with a single switch port (e.g. a port connected to another switch).

Record your observations and answers under this heading in your notes.

---

### Part 3 – ARP in Remote Communications

1. On **172.16.31.2**, in Realtime mode:

   ```bash
   ping 10.10.10.1
   arp -a
   ```

   - Identify the **new ARP cache entry** that appears (this should be the default gateway’s IP/MAC).

2. Clear the cache and repeat in **Simulation** mode:

   ```bash
   arp -d
   ping 10.10.10.1
   ```

   - Count how many **PDUs** appear.
   - Inspect the ARP request at **Switch1**:
     - What **target IPv4 address** is in the ARP packet? (Hint: it’s the **default gateway**, not 10.10.10.1.)

3. Switch back to **Realtime**, then on **Router1**:

   ```bash
   show mac-address-table
   show arp
   ```

   - How many MAC addresses are in Router1’s table, and why?
   - Confirm whether there is an ARP entry for **172.16.31.2**.
   - Explain what happens to the **first ping** when the router must first answer the ARP request (it usually times out / is delayed, while subsequent pings succeed normally).

---

## 9.2.10 Check Your Understanding – ARP

**Q1. What two functions are provided by ARP? (Choose two.)**

- ✅ **Resolves IPv4 addresses to MAC addresses.**  
- ✅ **Maintains a table of IPv4-to-MAC address mappings.**  

**Q2. Where is the ARP table stored on a device?**

- ✅ **RAM**

**Q3. Which statement is true about ARP?**

- ✅ **ARP entries are cached temporarily.**

**Q4. Which command could be used on a Cisco router to view its ARP table?**

- ✅ `show ip arp`

**Q5. What is an attack using ARP?**

- ✅ **ARP poisoning**

---

## 9.3 IPv6 Neighbor Discovery

IPv6 does not use ARP.  
Instead, it uses the **Neighbor Discovery (ND)** process with **ICMPv6** messages to:

- Map IPv6 addresses ⟷ MAC addresses.
- Discover routers and prefixes (for SLAAC).
- Maintain neighbor reachability information.

---

### 9.3.1 Video – IPv6 Neighbor Discovery

**Key ideas**

- ND replaces ARP for IPv6 and runs using **ICMPv6** inside IPv6 packets (not directly over Ethernet).
- Each host keeps a **neighbor cache** (similar to an ARP table) that stores IPv6 → MAC mappings.
- When Host A wants to talk to Host C on the **same network** and doesn’t know the MAC:
  1. Host A **checks the neighbor cache** for the destination IPv6.
  2. If no entry exists, it **holds the packet** and sends an **ICMPv6 Neighbor Solicitation (NS)**.
  3. The NS goes to a **special solicited-node multicast address**, not a broadcast.
  4. Only the device whose IPv6 matches that solicited-node address processes the NS.
  5. The target host replies with an **ICMPv6 Neighbor Advertisement (NA)**, sent as a **unicast**.
  6. The sender updates its neighbor cache and can now send the original packet.

**Why this is better than ARP**

- ARP uses **broadcasts**, forcing every host to process each request.
- ND uses **multicast**, so only hosts whose IPv6 matches the solicited-node group look at the frame.
- Routers do **not forward** these link-local ND messages (keeps them on the local link).

---

### 9.3.2 IPv6 Neighbor Discovery Messages

ND uses five main ICMPv6 message types:

- **Neighbor Solicitation (NS)** – “Who has this IPv6 address? Tell me your MAC.”
- **Neighbor Advertisement (NA)** – “I have that IPv6 address; here is my MAC.”
- **Router Solicitation (RS)** – Host → router; asks for router information/prefixes.
- **Router Advertisement (RA)** – Router → hosts; advertises prefixes, default gateway, SLAAC config.
- **Redirect** – Router tells a host there is a better next-hop router for a destination.

**Device-to-device vs device-to-router**

- **Neighbor Solicitation + Neighbor Advertisement**
  - Used between **hosts and routers** for address resolution (similar to ARP).
- **Router Solicitation + Router Advertisement**
  - Used mainly for **router discovery** and **SLAAC** prefix information.

---

### 9.3.3 IPv6 Neighbor Discovery – Address Resolution

**Scenario: Host-to-Host on same LAN**

1. Host A has packet for PC2’s IPv6 address.
2. It checks its neighbor cache:
   - If no mapping, packet is held.
3. Host A sends an **NS** to the **solicited-node multicast address** derived from PC2’s IPv6.
4. All NICs see the multicast frame, but only PC2’s NIC:
   - Recognizes the destination MAC as one of its IPv6 multicast mappings.
   - Passes the packet up to IPv6/ICMPv6.
5. PC2:
   - Adds Host A’s IPv6 + MAC to its own neighbor cache.
   - Sends back an **NA** as an **Ethernet unicast** directly to Host A.
6. Host A adds PC2’s IPv6 + MAC to its neighbor cache and forwards the original IPv6 packet.

**If the destination is remote**

- The exact same process is used to resolve the **default gateway’s MAC** instead of the end host.
- The ND mapping then points to the router’s **link-local IPv6 + MAC** on that LAN.

---

### 9.3.4 Packet Tracer – IPv6 Neighbor Discovery (9.3.4)

**Lab goals (from the PT activity)** :contentReference[oaicite:0]{index=0}  

- Practice IPv6 ND for:
  - **Part 1** – Local network (PCA1 ↔ PCA2 on same subnet).
  - **Part 2** – Remote network (PCA1 ↔ PCB1 via router RTA).
- Watch ICMPv6 / NDP events in **Simulation Mode**:
  - Filter on **ICMPv6** and **NDP**.
  - Observe how ND learns IPv6 → MAC mappings for local neighbors and for router interfaces.
- Key commands:
  - `show ipv6 neighbors` – View neighbor table on RTA.
  - `clear ipv6 neighbors` – Reset neighbor table before each part.
  - `ping -n 1 <IPv6>` – Trigger single-packet pings to start ND.

**Takeaways**

- First ping to a target usually triggers **NS/NA** exchanges (ND learning phase).
- Subsequent pings use the **cached neighbor entries**, so you see only normal ICMPv6 echo/echo-reply.
- On remote pings, both the **host** and **router** run ND on their respective LANs to learn each other’s MACs.

---

### 9.3.5 Check Your Understanding – Neighbor Discovery (9.3.5)

**Q1. Which two ICMPv6 messages are used in SLAAC?**

-  **Router solicitation**  
-  **Router advertisement**  

**Why:**  
In Stateless Address Autoconfiguration, a host sends **Router Solicitations (RS)** to ask for routers, and routers answer with **Router Advertisements (RA)** that contain prefixes, default gateway info, and SLAAC flags. Neighbor solicitation/advertisement are for MAC resolution, not SLAAC.

---

**Q2. Which two ICMPv6 messages are used to determine the MAC address of a known IPv6 address?**

-  **Neighbor solicitation**  
-  **Neighbor advertisement**  

**Why:**  
To map an IPv6 address to a MAC, IPv6 uses **Neighbor Discovery**.  
The sender transmits a **Neighbor Solicitation (NS)** asking “who has this IPv6?”, and the owner replies with a **Neighbor Advertisement (NA)** containing its MAC address.

---

**Q3. To what type of address are ICMPv6 neighbor solicitation messages sent?**

- **Multicast**

**Why:**  
For address resolution, NS messages go to a **solicited-node multicast IPv6 address**, which in turn maps to a special **Ethernet multicast MAC**. This limits processing to only hosts that might own that IPv6 address, unlike ARP which uses broadcast.

---

## 9.4 Module Practice and Quiz

### 9.4.1 What did I learn in this module?

#### MAC and IP

- Layer 2 physical (MAC) addresses are used to deliver Ethernet frames **between NICs on the same network**.
- If the **destination IP** is on the same network, the **destination MAC** in the frame is the MAC of the destination host.
- If the **destination IP** is on a remote network, the **destination MAC** in the frame is the MAC of the **default gateway**.
- At every hop, the IP packet is encapsulated in a new frame whose:
  - Source MAC = MAC of the outgoing interface.
  - Destination MAC = MAC of the next-hop device.
- For IPv4, this mapping of IP → MAC is done with **ARP**.  
  For IPv6, the same job is done with **ICMPv6 Neighbor Discovery (ND)**.

#### ARP

- Every IP device on an Ethernet LAN has a **unique Ethernet MAC address**.
- When a device sends an Ethernet frame, it includes:
  - **Destination MAC address**
  - **Source MAC address**
- A device uses **ARP (Address Resolution Protocol)** to learn the destination MAC address of a local IPv4 device when it only knows its IPv4 address.
- ARP provides two main functions:
  1. **Resolve IPv4 addresses to MAC addresses.**
  2. **Maintain a table (ARP cache) of IPv4-to-MAC mappings.**
- ARP messages are encapsulated directly in Ethernet frames (no IPv4 header).  
  - ARP Request: broadcast, asking “Who has this IPv4 address? Tell me your MAC.”
  - ARP Reply: unicast from the matching host with its MAC address.
- Only the host that originally sent the ARP request processes the reply and updates its ARP cache.
- Entries in the ARP cache are **time-stamped** and removed after they age out.  
  Static entries (if configured) do not age out and must be removed manually.
- Because ARP uses **broadcasts**, heavy ARP traffic can impact performance.  
  Attackers can abuse ARP with **ARP spoofing/poisoning** to perform man-in-the-middle attacks.

#### Neighbor Discovery

- IPv6 does **not** use ARP. It uses the **Neighbor Discovery (ND)** protocol instead, built on **ICMPv6**.
- ND provides:
  - Address resolution (IPv6 → MAC)
  - Router discovery
  - Redirection services
- ICMPv6 ND messages:
  - **Neighbor Solicitation**
  - **Neighbor Advertisement**
  - **Router Solicitation**
  - **Router Advertisement**
  - **Redirect**
- For address resolution, IPv6 uses Neighbor Solicitation / Neighbor Advertisement, similar to ARP Request / Reply, but with:
  - Multicast instead of broadcast (less load on devices).
  - Use of **neighbor caches** instead of ARP caches.

---

### 9.4.2 Module Quiz – Address Resolution

> **Note:** These are the correct answers plus a short “why” for quick revision.

---

#### Question 1  
**Which router component holds the routing table, ARP cache, and running configuration file?**

- RAM  
- NVRAM  
- Flash  
- ROM  

**Answer:** `RAM`  
**Why:** The router stores **dynamic** data such as the routing table and ARP cache in RAM, as well as the **running configuration** while the device is powered on.

---

#### Question 2  
**What type of information is contained in an ARP table?**

- Switch ports associated with destination MAC addresses  
- Routes to reach destination networks  
- IPv4 address to MAC address mappings  
- Domain name to IPv4 address mappings  

**Answer:** `IPv4 address to MAC address mappings`  
**Why:** ARP’s job is to map **IPv4 addresses → MAC addresses** on the local network.

---

#### Question 3  
**A PC is configured to obtain an IPv4 address automatically from network 192.168.1.0/24. The network administrator issues the `arp -a` command and notices an entry of `192.168.1.255 ff-ff-ff-ff-ff-ff`. Which statement describes this entry?**

- This entry refers to the PC itself.  
- This is a static map entry.  
- This entry maps to the default gateway.  
- This is a dynamic map entry.  

**Answer:** `This is a static map entry.`  
**Why:** `192.168.1.255` is the **IPv4 broadcast address** and `ff-ff-ff-ff-ff-ff` is the **broadcast MAC**. Operating systems typically list this as a **static** ARP mapping.

---

#### Question 4  
**A cybersecurity analyst believes an attacker is spoofing the MAC address of the default gateway to perform a man-in-the-middle attack. Which command should the analyst use to view the MAC address a host is using to reach the default gateway?**

- `netstat -r`  
- `arp -a`  
- `route print`  
- `ipconfig /all`  

**Answer:** `arp -a`  
**Why:** `arp -a` displays the **ARP table**, showing which **MAC address** is mapped to the default gateway’s IPv4 address.

---

#### Question 5  
**What will a Layer 2 switch do when the destination MAC address of a received frame is not in the MAC table?**

- It forwards the frame out of all ports except for the port at which the frame was received.  
- It broadcasts the frame out of all ports on the switch.  
- It notifies the sending host that the frame cannot be delivered.  
- It initiates an ARP request.  

**Answer:** `It forwards the frame out of all ports except for the port at which the frame was received.`  
**Why:** This is **unknown unicast flooding**. Until the switch learns the destination MAC, it floods the frame out all other ports.

---

#### Question 6  
**Which two ICMPv6 messages are used during the Ethernet MAC address resolution process? (Choose two.)**

- Neighbor solicitation  
- Echo request  
- Router solicitation  
- Neighbor advertisement  
- Router advertisement  

**Answers:** `Neighbor solicitation` and `Neighbor advertisement`  
**Why:** IPv6 uses **Neighbor Solicitation (NS)** and **Neighbor Advertisement (NA)** messages (ND protocol) to resolve **IPv6 → MAC** mappings.

---

#### Question 7  
**How does the ARP process use an IPv4 address?**

- To determine the MAC address of the remote destination host  
- To determine the network number based on the number of bits in the IPv4 address  
- To determine the amount of time a packet takes when traveling from source to destination  
- To determine the MAC address of a device on the same network  

**Answer:** `To determine the MAC address of a device on the same network`  
**Why:** ARP only resolves IPv4 addresses to MAC addresses for **devices on the local network** (including the default gateway).

---

#### Question 8  
**What is one function of the ARP protocol?**

- Mapping a domain name to its IP address  
- Resolving an IPv4 address to a MAC address  
- Maintaining a table of domain names with their resolved IP addresses  
- Obtaining an IPv4 address automatically  

**Answer:** `Resolving an IPv4 address to a MAC address`  
**Why:** ARP’s core function is IPv4 → MAC **address resolution** on the local LAN.

---

#### Question 9  
**Which action is taken by a Layer 2 switch when it receives a Layer 2 broadcast frame?**

- It sends the frame to all ports that are registered to forward broadcasts.  
- It sends the frame to all ports.  
- It sends the frame to all ports except the port on which it received the frame.  
- It drops the frame.  

**Answer:** `It sends the frame to all ports except the port on which it received the frame.`  
**Why:** Broadcast frames are **flooded** out all other ports in the same VLAN/broadcast domain; the switch does **not** send the frame back out the incoming port.

---

**Question 10**  
*What addresses are mapped by ARP?*  

- IPv4 address to a destination MAC address ✅  
- Destination MAC address to the source IPv4 address  
- Destination IPv4 address to the destination host name  
- Destination IPv4 address to the source MAC address  

**Why:** ARP’s whole job in IPv4 is to take a known IPv4 address and discover the **destination MAC address** that should go into the Ethernet frame.

---

**Question 11**  
*When an IPv4 packet is sent to a host on a remote network, what information is provided by ARP?*  

- The MAC address of the switch port that connects to the sending host  
- The IPv4 address of the destination host  
- The MAC address of the router interface closest to the sending host ✅  
- The IPv4 address of the default gateway  

**Why:** For a **remote** network, the host sends the frame to its **default gateway**. ARP is used to resolve the **MAC address of that router interface** on the local LAN.

---

**Question 12**  
*The ARP table in a switch maps which two types of address together?*  

- Layer 4 address to a Layer 2 address  
- Layer 3 address to a Layer 4 address  
- Layer 2 address to a Layer 4 address  
- Layer 3 address to a Layer 2 address ✅  

**Why:** ARP tables always map **Layer 3 (IPv4) addresses to Layer 2 (MAC) addresses** so frames can be built for delivery on the local link.

---

**Question 13**  
*What is the purpose of ARP in an IPv4 network?*  

- To build the MAC address table in a switch from the information that is gathered  
- To forward data onward based on the destination MAC address  
- To obtain a specific MAC address when an IP address is known ✅  
- To forward data onward based on the destination IP address  

**Why:** ARP is a **resolution** protocol: given an IPv4 address, it finds the **corresponding MAC address** so that a frame can be sent.

---

**Question 14**  
*Which destination address is used in an ARP request frame?*  

- FFFF.FFFF.FFFF ✅  
- 127.0.0.1  
- 0.0.0.0  
- 01-00-5E-00-AA-23  
- 255.255.255.255  

**Why:** ARP requests are sent as **Layer 2 broadcasts** so every device on the local network sees them. The Ethernet broadcast MAC is **FF-FF-FF-FF-FF-FF** (shown as FFFF.FFFF.FFFF).
