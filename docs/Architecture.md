# 2. Architecture

**[&#x2190; Back to Index](./index.md)** | **[&#x2190; Previous: Project Overview](./Project_Overview.md)**

The Bitchat application is built using a clean, layered architecture. This design separates concerns, making the codebase easier to understand, maintain, and extend. The overall pattern is inspired by **MVVM (Model-View-ViewModel)**, which is common in modern Swift applications, but it is extended with additional layers for the complex networking and service logic.

## Conceptual Architecture

The whitepaper provides a high-level conceptual view of the system, broken down into four distinct layers. This helps in understanding the flow of responsibility.

![Architecture Overview](./images/diagram_01_architecture_overview.png)
*Conceptual layers of the Bitchat system.*

## Code Component Architecture

While the conceptual diagram is useful, it's also important to see how these concepts map to the actual source code files. The following diagram shows the dependencies between the main components (directories) in the `bitchat/` source folder.

![Component Dependency Diagram](./images/diagram_19_component_dependencies.png)
*Dependency graph of the actual source code components.*

## The Layers Explained

### 1. Application Layer (Views)

*   **Location:** `bitchat/Views/`
*   **Responsibility:** This is the user-facing layer, responsible for everything the user sees and interacts with. It is built using **SwiftUI**, Apple's modern declarative UI framework.
*   **Key Components:**
    *   `ContentView.swift`: The main chat interface.
    *   `AppInfoView.swift`, `LinkPreviewView.swift`: Supporting views for displaying specific information.
*   **Function:** This layer's role is strictly to display data provided by the ViewModel and to pass user actions (like typing a message or a command) up to the ViewModel for processing. It contains no business logic.

### 2. ViewModel Layer

*   **Location:** `bitchat/ViewModels/`
*   **Responsibility:** This layer acts as the central nervous system for the UI. It bridges the Views and the powerful backend Services.
*   **Key Components:**
    *   `ChatViewModel.swift`: A crucial component that manages the state of the chat (messages, user lists, channel info) and exposes functions that the View can call.
*   **Function:** When a user sends a message, the View informs the `ChatViewModel`. The ViewModel then coordinates with the necessary services (like `EncryptionService` and `BluetoothMeshService`) to prepare and send the message. When a new message is received from a service, the ViewModel updates its state, and because the View is bound to it, the UI updates automatically.

### 3. Service Layer

*   **Location:** `bitchat/Services/`
*   **Responsibility:** This layer contains the core business logic of the application. Each service has a distinct responsibility, making the system modular.
*   **Key Services:**
    *   `BluetoothMeshService.swift`: The heart of the networking. It manages discovering peers, connecting, disconnecting, and the low-level sending and receiving of data packets.
    *   `EncryptionService.swift`: Handles all cryptographic operations, including key exchange, encrypting/decrypting messages, and digital signatures.
    *   `MessageRetentionService.swift`, `MessageRetryService.swift`, `DeliveryTracker.swift`: These services work together to manage the message lifecycle, ensuring reliable delivery and handling offline storage.
    *   `NotificationService.swift`: Manages user-facing notifications.
    *   `KeychainManager.swift`: Securely stores sensitive data like cryptographic keys on the device.

### 4. Protocol & Utility Layers

*   **Protocols (`bitchat/Protocols/`):** This isn't a layer in the traditional sense but a collection of shared data structures. It defines the exact format of messages being sent over the network (`BinaryProtocol.swift`) and the structure of application-level data (`BitchatProtocol.swift`). The services use these definitions to ensure all peers can understand each other.
*   **Utils (`bitchat/Utils/`):** This is a collection of helper classes and functions that provide common functionality needed by multiple services. This includes `CompressionUtil.swift` for compressing messages and `BatteryOptimizer.swift` for managing power consumption.

## Data Flow: Sending a Message

To tie this all together, here is the simplified flow of data when a user sends a message:

1.  **View:** The user types `/msg @bob hello` and hits send. The `ContentView` passes this raw string to the `ChatViewModel`.
2.  **ViewModel:** The `ChatViewModel` parses the command. It sees it's a private message for "bob". It finds Bob's public key and asks the `EncryptionService` to encrypt the message "hello".
3.  **Service (Encryption):** The `EncryptionService` encrypts the data and returns the ciphertext.
4.  **ViewModel:** The `ChatViewModel` now has an encrypted payload. It asks the `BluetoothMeshService` to send this payload to Bob.
5.  **Service (Bluetooth):** The `BluetoothMeshService` takes the data, wraps it in the binary protocol format (adding headers, TTL, etc.), fragments it if necessary, and transmits the raw bytes over the Bluetooth hardware.

This flow demonstrates the clear separation of responsibilities, from UI handling down to the raw bits and bytes of the transport layer.

---
## Next Steps

With an understanding of the high-level architecture, you can now dive deeper into the most complex and critical part of the application: the networking stack.

&rarr; **Continue to: [3. Networking Deep Dive](./Networking_Deep_Dive.md)**
