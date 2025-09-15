# 3. Networking Deep Dive

**[&#x2190; Back to Index](./index.md)** | **[&#x2190; Previous: Architecture](./Architecture.md)**

The core innovation of Bitchat is its custom mesh networking protocol built on top of Bluetooth Low Energy (BLE). This protocol is what allows the app to function without any internet or cellular infrastructure. This document explores the key components of this networking stack.

## 1. Peer Discovery and Connection

Unlike traditional networking where devices are either a "client" or a "server," every Bitchat node acts as **both a client (Central) and a server (Peripheral)** simultaneously. This dual role is the foundation of the mesh network.

*   **As a Peripheral (Server):** Each device constantly advertises the Bitchat service over BLE, making it discoverable to others.
*   **As a Central (Client):** Each device constantly scans for other devices advertising the Bitchat service. When it finds one, it initiates a connection.

This process allows for a dynamic, self-forming network topology where any device can connect to any other nearby device.

![Peer Discovery and Connection Flow](./images/diagram_03_peer_discovery_and_connection.png)

The system also intelligently manages connections to respect BLE hardware limits, balance battery life with connectivity (duty cycling), and handle peer disconnections gracefully.

## 2. The Bitchat Binary Protocol

To ensure efficient communication over the low-bandwidth BLE transport, Bitchat uses a custom, compact binary protocol. Every piece of data sent between peers is encapsulated in this format.

![Bitchat Packet Structure](./images/diagram_10_packet_structure.png)

The key fields are:
*   `version` (1 byte): Protocol version, for future compatibility.
*   `type` (1 byte): Defines the purpose of the packet (e.g., a chat message, a key exchange, a fragment).
*   `senderID` & `recipientID` (8 bytes each): Unique identifiers for the message's origin and destination. The `recipientID` can also be a broadcast address.
*   `timestamp` (8 bytes): The time the message was created.
*   `ttl` (1 byte): The "Time-To-Live" field, crucial for message routing.
*   `payload` (variable): The actual content of the message (e.g., encrypted text).
*   `signature` (64 bytes): An optional Ed25519 digital signature to verify the sender's authenticity.

## 3. Message Routing and Relaying (The Mesh)

The true power of the mesh network is its ability to relay messages, allowing two users to communicate even if they are far outside of direct Bluetooth range, as long as there is a chain of other users between them. This is achieved with **TTL-based routing**.

![TTL-Based Routing Diagram](./images/diagram_04_ttl-based_routing.png)

The process is simple but effective:
1.  A device sends a message with an initial **Time-To-Live (TTL)**, typically set to 7.
2.  Every device that receives the message for relay **decrements the TTL by 1** before forwarding it to its connected peers.
3.  If a device receives a message with a TTL of 0, it does not forward it any further.

This prevents messages from bouncing around the network forever. To prevent a message from being relayed multiple times in a loop, each device keeps a list of recently processed message IDs and will ignore any duplicates it receives.

## 4. Store and Forward for Offline Delivery

In a mobile mesh network, peers are constantly appearing and disappearing. The "Store and Forward" mechanism ensures that messages can still be delivered to users who are temporarily offline.

When a device tries to send a message to an unreachable peer, an intermediary node will cache the message. When the recipient peer eventually comes back online and reconnects to the network, the intermediary node delivers the cached messages.

![Message Delivery Flow with Offline Peer](./images/diagram_06_delivery_flow.png)

The system uses a tiered caching strategy to manage storage space:
*   **Regular Messages:** Cached for up to 12 hours.
*   **Favorite Peer Messages:** Cached indefinitely (up to a limit), ensuring important contacts are more likely to receive messages.

![Message Cache Architecture](./images/diagram_05_message_cache_architecture.png)

## 5. Handling Large Messages: Fragmentation

BLE packets have a very limited size (MTU). Sending messages larger than a few hundred bytes requires them to be broken down into smaller chunks. This process is called fragmentation.

Bitchat handles this automatically. Before transmission, a large message is split into a series of smaller fragments, each of which is wrapped in a Bitchat packet. These fragments are sent sequentially and reassembled by the recipient.

![Message Fragmentation Flow](./images/diagram_15_message_fragmentation_flow.png)

Each fragment is marked with a sequence type (START, CONTINUE, END) to ensure correct reassembly.

## 6. Network Efficiency Optimizations

Several optimizations are used to minimize bandwidth and battery consumption:

*   **Message Compression:** Messages larger than 100 bytes are automatically compressed using the fast LZ4 algorithm, saving 30-70% on bandwidth.
![Message Compression Logic](./images/diagram_11_message_compression.png)

*   **Battery-Aware Operation:** The app monitors the device's battery level and adjusts its networking behavior accordingly, reducing scan frequency and connection counts to save power when the battery is low.
![Battery-Aware Power Modes](./images/diagram_12_battery-aware_operation.png)

*   **Optimized Bloom Filters:** A memory-efficient data structure used to quickly check if a message has already been seen, preventing redundant processing and relaying.

---
## Next Steps

Now that you understand the networking layer, the next critical piece is to understand how the application secures the communication that flows through it.

&rarr; **Continue to: [4. Security and Encryption](./Security_and_Encryption.md)**
