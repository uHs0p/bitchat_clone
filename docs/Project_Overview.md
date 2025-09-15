# 1. Project Overview

**[&#x2190; Back to Index](./index.md)**

## Introduction

Bitchat is a decentralized, peer-to-peer (P2P) messaging application designed to operate completely offline. It functions without any reliance on internet infrastructure, servers, or cellular networks. By creating a resilient mesh network using the Bluetooth Low Energy (BLE) technology in standard smartphones and computers, Bitchat enables communication in scenarios where traditional methods fail, such as natural disasters, large crowds, or areas with state-controlled censorship.

## Core Philosophy

The project is built on a foundation of three key principles:

1.  **Resilience:** Communication should be possible even when centralized infrastructure is unavailable or has been destroyed. Bitchat's mesh network is self-forming and self-healing, ensuring that as long as devices are within range of each other, a network exists.
2.  **Privacy:** User communication is private and should be protected from eavesdropping. The system is designed to be "privacy-first," with strong end-to-end encryption, no personal identifiers required for use, and features designed to thwart traffic analysis.
3.  **Censorship Resistance:** By removing central points of control, Bitchat provides a medium for free communication that cannot be easily blocked or monitored by third parties.

## Key Features

The application delivers a robust set of features tailored to its unique environment:

*   **Decentralized Mesh Network:** Automatically discovers nearby peers and forms a network. Messages can "hop" between multiple devices to reach recipients far beyond the range of a single Bluetooth connection.
*   **End-to-End Encryption (E2EE):** All private messages and password-protected channels are secured with strong, modern cryptography (X25519 key exchange and AES-256-GCM encryption), ensuring only the intended recipients can read them.
*   **Privacy-First Design:**
    *   **No Registration:** No accounts, phone numbers, or emails are required.
    *   **Ephemeral Identities:** Users are identified by temporary nicknames and session-based keys.
    *   **Cover Traffic:** The app generates random, meaningless data to obscure real communication patterns from network observers.
*   **Ephemeral by Default:** By default, messages exist only in the memory of the participating devices and are not permanently stored, enhancing privacy.
*   **Store & Forward for Offline Peers:** If a recipient is offline, other nodes in the network will cache messages and deliver them as soon as the recipient reconnects to the mesh.
*   **Channel-Based & Private Chats:** Supports public, topic-based group chats (like IRC channels) as well as direct one-to-one private messaging.
*   **Advanced Optimizations:** Includes features like LZ4 message compression to save bandwidth, adaptive power modes to conserve battery, and optimized Bloom filters for efficient message handling.
*   **Emergency Data Wipe:** A "panic" feature allows a user to instantly and completely erase all application data from their device with a simple gesture.

---
## Next Steps

Now that you have a high-level overview of the project, the next step is to understand how it's all put together.

&rarr; **Continue to: [2. Architecture](./Architecture.md)**
