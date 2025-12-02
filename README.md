# 🧅 Project: Private Onion Network (PON)

## 🔒 Goal and Purpose

This project outlines the architecture and implementation steps for establishing a **secure, isolated, and untraceable communication system**. The primary objective is to replicate the core anonymity principles of Tor/I2P but confine the network to a small, trusted set of user-controlled nodes.

The network is specifically designed for **concealment from external entities**, including Internet Service Providers (ISPs), preventing them from identifying the source, content, or final destination of the traffic.

---

## 🏛️ Architectural Principles (Replicating Onion Routing)

The Private Onion Network relies on three core security pillars to ensure complete anonymity and integrity within the defined trust circle.

### 1. Layered Encryption (The Onion)

* **Mechanism:** Communication is wrapped in **multiple layers of encryption** (ideally three or more). Each layer is designated for a specific relay node in the circuit.
* **Security Guarantee:** This method ensures that **no single node** within the network has the cryptographic key required to decrypt the entire message, thereby concealing the content from all intermediary nodes.

### 2. Trusted, Distributed Relays (The Circuit)

* **Infrastructure:** The public, volunteer-run nodes of Tor are replaced with a small number of **trusted machines** (Virtual Private Servers, VMs, or dedicated hardware) entirely under the user's control.
* **Node Roles:** These machines are designated as **Guard, Middle, and Exit** nodes, forming a fixed communication circuit.
* **Trust Guarantee:** By controlling every hop, the network guarantees that **no external party** can eavesdrop, compromise a relay, or perform traffic analysis across the circuit.

### 3. Concealment from the ISP (The Cloak)

* **Vulnerability:** The ISP can typically observe the initial connection to the network's first point (the Guard/Bridge node).
* **Mitigation Strategy:** The entire network connection is routed through a dedicated **Virtual Private Network (VPN)** tunnel *before* connecting to the first private node.
* **Final Setup:** The final architecture is **"Private Network over VPN"**. The ISP only observes encrypted traffic to a known VPN endpoint, and all subsequent traffic to the private network nodes is shielded inside the VPN tunnel, effectively obfuscating the use of the Onion Routing protocol itself.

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
