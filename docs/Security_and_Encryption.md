# 4. Security and Encryption

**[&#x2190; Back to Index](./index.md)** | **[&#x2190; Previous: Networking Deep Dive](./Networking_Deep_Dive.md)**

Security and privacy are not features of Bitchat; they are its foundation. For a system designed for use in potentially hostile environments, a robust and multi-layered security model is non-negotiable. This document details the cryptographic protocols and privacy-enhancing mechanisms that protect your communication.

## 1. Encryption for Private Messages (1-to-1 Chat)

One-to-one private messages are protected with a state-of-the-art end-to-end encryption (E2EE) scheme.

*   **Protocol:** **X25519** for key exchange and **AES-256-GCM** for symmetric encryption.
*   **How it works:** When two users want to chat privately for the first time, they perform a key exchange to establish a shared secret key. This entire process happens automatically without any user interaction.

![Key Exchange Protocol Diagram](./images/diagram_07_key_exchange_protocol.png)

The flow is as follows:
1.  Each user generates a long-term X25519 key pair (public and private key).
2.  They exchange their public keys.
3.  Each user combines their own private key with the other user's public key to independently derive the *exact same* 256-bit shared secret.
4.  This shared secret is then used as the key for AES-256-GCM to encrypt all subsequent messages between them.

A critical feature of this system is **Forward Secrecy**. New, ephemeral key pairs are generated for each session. This means that even if an attacker were to compromise a user's keys, they would not be able to decrypt past messages that were encrypted with previous, discarded session keys.

## 2. Encryption for Channel Messages (Group Chat)

Password-protected group chats use a different, but equally strong, method for encryption.

*   **Protocol:** **Argon2id** for key derivation from a password and **AES-256-GCM** for encryption.
*   **How it works:** Instead of exchanging keys, all members of a protected channel use a shared password. This password is not used directly as the key. Instead, it's fed into the Argon2id algorithm, which is a modern, memory-hard key derivation function designed to be highly resistant to brute-force attacks.

![Channel Key Derivation Diagram](./images/diagram_08_key_derivation_for_channels.png)

Argon2id combines the password with a unique **salt** (derived from the channel's name) to produce a strong 256-bit encryption key. This key is then used with AES-256-GCM to encrypt and decrypt all messages within that channel. Anyone who knows the password can generate the same key and participate.

## 3. Message Authenticity: Digital Signatures

Encryption ensures messages are secret, but it doesn't prove who sent them. For that, Bitchat uses digital signatures.

*   **Protocol:** **Ed25519**
*   **How it works:** Each user has an Ed25519 identity key pair. When they send a message, they sign the message packet with their private key. This signature is attached to the message. Other users can then use the sender's public key to verify the signature, proving that the message genuinely came from the sender and was not tampered with in transit.

## 4. Privacy-Enhancing Features

Beyond standard encryption, Bitchat implements several features specifically designed to protect user privacy and metadata.

### Ephemeral by Design
*   **No Registration:** No phone numbers, emails, or personal data are ever required.
*   **Ephemeral Identities:** Your peer ID is randomly generated for each session. Your nickname is the only semi-persistent identifier, and you can change it at any time.
*   **In-Memory Messages:** By default, messages are held only in memory and are not written to long-term storage, making forensic analysis difficult.

### Cover Traffic
To protect against traffic analysis (where an adversary monitors the *patterns* of communication, even if they can't read the content), Bitchat generates random, meaningless "dummy" messages. This creates noise on the network, making it difficult to determine when real conversations are happening.

![Cover Traffic Timeline](./images/diagram_13_cover_traffic_timeline.png)

### Timing Randomization
The app introduces small, random delays (50-500ms) to all network operations. This prevents an adversary from correlating user actions (like hitting the "send" button) with specific network packets, further obscuring metadata.

![Timing Randomization Diagram](./images/diagram_14_timing_randomization.png)

### Emergency Wipe
As a final safeguard, the app includes a "panic" feature. Triple-tapping the app logo will instantly and irrevocably delete all data associated with the app, including messages, keys, and settings.

## 5. Secure Storage on Device
The long-term cryptographic identity keys are not stored as plain files. They are securely stored in the platform's hardware-backed **Keychain** (`KeychainManager.swift`), which provides the strongest available protection against extraction.

---
## Next Steps
You now have a deep understanding of the security and networking layers. The next document will cover the user-facing features and application logic that are built on top of this secure foundation.

&rarr; **Continue to: [5. Application Features](./Application_Features.md)**
