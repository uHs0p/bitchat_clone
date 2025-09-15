# 5. Application Features

**[&#x2190; Back to Index](./index.md)** | **[&#x2190; Previous: Security and Encryption](./Security_and_Encryption.md)**

This document covers the user-facing features of Bitchat. Understanding how the application functions from a user's perspective is crucial context for any code-level modifications. The logic for most of these features is initiated and managed within the `ChatViewModel.swift` file, which acts as the primary controller for the user interface.

## 1. The Command-Line Interface

Bitchat uses a familiar and efficient IRC-style command interface. All commands are prefixed with a forward slash (`/`).

| Command | Description | Example |
|---|---|---|
| `/j #channel` | **Join** or create a new channel. | `/j #general` |
| `/m @name msg` | Send a private **message** to a user. | `/m @alice Hello there` |
| `/w` | **Who** is online? Lists all discovered users. | `/w` |
| `/channels` | List all discovered public channels. | `/channels` |
| `/block @name`| Block a user from sending you messages. | `/block @dave` |
| `/block` | List all users you have blocked. | `/block` |
| `/unblock @name`| Unblock a previously blocked user. | `/unblock @dave` |
| `/clear` | Clear the current chat window of all messages. | `/clear` |
| `/pass [pwd]` | Set or change a channel's password. | `/pass secret123` |
| `/transfer @name`| Transfer ownership of a channel to another user. | `/transfer @carol` |
| `/save` | Toggle mandatory message retention for a channel. | `/save` |

## 2. Channel Management

Channels are the primary mode of group communication. They are decentralized and discovered through peer activity.

### Joining and Creating
A channel is automatically created the first time a user joins it with the `/j` command. If other users join the same channel name, they will be in a shared chat room.

### Channel Lifecycle
The process of joining a channel, including handling password protection, can be visualized with this state machine diagram:

![Channel State Machine](./images/diagram_09_channel_state_machine.png)

### Ownership and Privileges
The user who first creates a channel becomes its **owner**. The owner has exclusive access to the following commands within that channel:
*   `/pass [password]`: Set, change, or remove the channel's password. This encrypts the channel with a key derived from the password.
*   `/save`: Toggles the message retention policy for the channel. If enabled, all peers in the channel are instructed to save messages rather than treating them as ephemeral.
*   `/transfer @name`: Transfers ownership of the channel to another user. This is a permanent action.

## 3. User Interaction

*   **Private Messaging:** Initiated with the `/m` command, this opens a one-to-one, end-to-end encrypted chat with another user.
*   **@Mentions:** In any channel, you can type `@` followed by a username to trigger an autocomplete list. Selecting a user will highlight their name, sending them a notification if the feature is enabled.
*   **Blocking:** If you no longer wish to receive messages from a specific user, the `/block` command will cause your client to silently ignore all packets originating from their peer ID.

## 4. User Experience Features

*   **Automatic Nicknames:** Upon first launch, the app generates a random, memorable nickname (e.g., "WittyWombat") to get the user started immediately without requiring any setup. The user can change this at any time.
*   **Emergency Wipe:** As detailed in the Security document, this feature provides a quick, discreet way for a user to erase all sensitive data from their device by triple-tapping the app logo. This is a critical feature for high-stakes environments.

---
## Next Steps
This concludes the overview of the application's existing features and architecture. The final document is the most important one for your goals: a guide to extending the project to other platforms.

&rarr; **Continue to: [6. Cross-Platform Expansion Guide](./Cross-Platform_Expansion_Guide.md)**
