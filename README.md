# 🧅 Project: Private Onion Network (PON)

## 🔒 Goal and Purpose

This project outlines the architecture and implementation steps for establishing a **secure, isolated communication system that is harder to trace**. The primary objective is to replicate the core anonymity principles of Tor/I2P but confine the network to a small, trusted set of user-controlled nodes.

The network is specifically designed for **concealment from external entities**, including Internet Service Providers (ISPs), the VPN provider, server hosts, and anyone watching traffic widely. The current design meets this goal only for the ISP at the entry point, which should not be able to read the traffic or see its final destination. It does not make the traffic untraceable: the VPN provider and any server host can still see connections and timing. See the [Threat Model](#threat-model).

---

## 🏛️ Architectural Principles (Replicating Onion Routing)

The Private Onion Network relies on three core security pillars to protect the content and routing of traffic within the defined trust circle. They do not provide complete anonymity.

### 1. Layered Encryption (The Onion)

* **Mechanism:** Communication is wrapped in **multiple layers of encryption** (ideally three or more). Each layer is designated for a specific relay node in the circuit.
* **Security Guarantee:** Each relay can remove only its own layer, so the **Guard and Middle nodes** cannot read the message. The last relay removes the final layer, so the content stays hidden from it only if the message is also encrypted end to end, as it is for I2P and Tor hidden services. These limits apply to each node on its own: one owner running every node can combine what they all see.

### 2. Trusted, Distributed Relays (The Circuit)

* **Infrastructure:** The public, volunteer-run nodes of Tor are replaced with a small number of **trusted machines** (Virtual Private Servers, VMs, or dedicated hardware) entirely under the user's control.
* **Node Roles:** These machines are designated as **Guard, Middle, and Exit** nodes, forming a fixed communication circuit.
* **Trust Benefit and Limit:** Controlling every hop removes the risk of a **stranger operating a relay**. It does not stop a relay from being compromised, and it does not prevent traffic analysis by anyone who can watch the connections between nodes. It also weakens anonymity, because every node leads back to the same owner.

### 3. Concealment from the ISP (The Cloak)

* **Vulnerability:** The ISP can typically observe the initial connection to the network's first point (the Guard/Bridge node).
* **Mitigation Strategy:** The entire network connection is routed through a dedicated **Virtual Private Network (VPN)** tunnel *before* connecting to the first private node.
* **Final Setup:** The final architecture is **"Private Network over VPN"**. The entry point's ISP observes encrypted traffic to a known VPN endpoint, along with its timing and volume. This hides the node addresses from that ISP and makes the use of an Onion Routing protocol harder to recognize, but not impossible. The tunnel ends at the VPN server: the VPN provider sees the connection to the first node, and traffic between the later nodes travels outside the tunnel.

---

<a id="threat-model"></a>

## 🎯 Threat Model

### Who it should hide from

| Party | Does the current design achieve it? |
| :--- | :--- |
| **ISP and local network at the entry point** (Node A) | **Largely.** They see only a VPN connection, its timing and its volume |
| **VPN provider and server hosts** | **No.** End-to-end encryption hides content from the network, but these parties still see connections and timing, and hold account records |
| **Someone watching traffic widely**, such as at several ISPs or hosts at once | **No.** A small network with one owner cannot hide timing patterns or who the traffic belongs to |

The last two are goals, not properties of this design. Closing the gap would mean relying on relays run by many independent operators and shared by many users, as the public Tor and I2P networks do. Even those do not fully protect against someone who can watch both ends of a connection.

### Who can still see what

| Party | Hidden from them | Still visible to them |
| :--- | :--- | :--- |
| **ISP or local network at Node A** | Content, node addresses, final destination | That a VPN is in use, when, and how much traffic is sent |
| **VPN provider** | Content | Your real IP address and account, the first node's address, timing and volume |
| **Server host or ISP of a node** | Content passing through a relay, from the network alone | The addresses the node connects to, timing and volume, and the customer account. A host also controls the machine, so it could read its memory or disk, including keys |
| **Observer of both ends of the circuit** | Content | Matching traffic timing, which can link the sender to the destination |
| **Owner of all the nodes** (or anyone who takes them over) | Nothing about the route; only content that is encrypted end to end to someone else | The full path, from sender to destination |

"Content" is hidden only when it is encrypted end to end. If traffic leaves the network for an ordinary website, the exit node and everything after it can see the destination, and also the content if the site does not use HTTPS.

### What it does not protect against

* **Traffic correlation:** Someone who can see traffic entering and leaving the circuit can match it by timing. [Tor does not defend against this](https://support.torproject.org/about-tor/security/attacks-on-onion-routing/), and [I2P has no full defense](https://www.i2p.net/en/docs/overview/threat-model) against related intersection attacks on low-latency traffic.
* **Being the only user:** Tor and I2P hide a user among many others and spread relays across many operators. Tor even [avoids using two relays from one operator in the same circuit](https://support.torproject.org/relay-operators/multiple-relays). Here, one owner runs every node and there are few users, so linking any node to the owner reveals who the traffic belongs to.
* **An untrustworthy VPN provider:** The VPN moves trust from the ISP to the VPN provider. A "non-logging" policy is a promise, not a technical barrier. The Tor Project [generally advises against combining a VPN with Tor](https://support.torproject.org/tor-browser/general/vpn-with-tor/) unless both are configured carefully.
* **Legal requests:** The VPN provider and server hosts can be compelled to hand over account, payment, and connection records.
* **Compromised devices:** Malware or physical access on any endpoint or node bypasses the encryption.

---

## 💡 Implementation Strategies

Two primary approaches are recommended for deploying the Private Onion Network, utilizing established, robust anonymity protocols:

| Strategy | Software Tool | Key Feature |
| :--- | :--- | :--- |
| **I2P Focused** | **I2P (Invisible Internet Project)** | Utilizes **Garlic Routing** (an advanced Onion Routing variant) and is configured to only connect to **known, trusted peers**. This creates a fully walled-off, private darknet ideal for hosting hidden services. |
| **Tor Focused** | **Custom Tor/Tor Services** | Leverages the stability of the Tor protocol by deploying **private Bridges** and **Hidden Services**. The client is configured to connect *only* to these specific, non-publicly listed relays, creating a private funnel. |

## 🚀 Getting Started

The most robust and recommended starting point is configuring I2P due to its inherent focus on peer-to-peer hidden services and easier configuration for closed environments.

### Requirements

* **Minimum 3 Machines/VMs:** (Node A, Node B, Node C) for routing.
* **VPN Access:** A non-logging VPN service with a strong kill switch feature.
* **I2P Software:** Installed on all nodes.

### Essential Next Steps

1.  **VPN Deployment:** Install and activate a system-wide VPN client with a kill switch on Node A (the entry point).
2.  **I2P Peer Isolation:** Configure the I2P router on all nodes to **block all unknown peers** and manually add the **Router Identities** of the other two trusted nodes (A, B, C) to create the private mesh.
3.  **Hidden Service Creation:** Deploy a simple test service (e.g., a web server) on a destination node (Node C) and configure an I2P **Eepsite** to expose the service to the network via its unique `.i2p` address.
