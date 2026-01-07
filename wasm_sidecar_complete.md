# wasm_sidecar Architecture - Complete Documentation

---

## Part 1: User Request

### Original Prompt

detail architecture for: Read: https://webassembly.org/
Read: https://github.com/activedataflow
Read:  https://blog.bytebytego.com/p/the-sidecar-pattern-explained-decoupling
Read:  https://github.com/magenticmarketactualskill/wasm-sdk.git
Read: https://github.com/magenticmarketactualskill/json-rpc-ld.git

wasm_sidecar
- Complements ActiveDataFlow
- Built with wasm-sdk
- Provides peer-to-peer bidirectional data sync
- Provides multi-point data sync
- Enforces strong typing
    -  JSON-RPC-LD

---

## Part 2: Architecture Documentation

# wasm_sidecar: A WebAssembly-Based Sidecar for Peer-to-Peer Data Synchronization

**Author**: Manus AI
**Date**: January 06, 2026

## 1. Introduction

This document presents a detailed architectural design for **wasm_sidecar**, a WebAssembly-based sidecar component designed to provide peer-to-peer (P2P) bidirectional data synchronization for modern distributed systems. The wasm_sidecar complements existing data processing frameworks like ActiveDataFlow by offloading synchronization and data validation concerns to a portable, secure, and high-performance WebAssembly (WASM) module.

A key feature of this architecture is its enforcement of **strong typing** across distributed services through the use of **JSON-RPC-LD**, a novel extension of the JSON-RPC 2.0 protocol that integrates JSON for Linked Data (JSON-LD) and the Shapes Constraint Language (SHACL). This ensures data integrity, semantic clarity, and robust validation in complex, multi-language environments.

This document will cover the core concepts, architectural components, data flow patterns, and implementation details of the wasm_sidecar system. It is intended for software architects, engineers, and developers involved in building and maintaining distributed applications that require reliable and efficient data synchronization.

---


## 2. Core Concepts and Technologies

The wasm_sidecar architecture is built upon a foundation of several key technologies and design patterns. Understanding these concepts is essential for appreciating the design and benefits of the system.

### 2.1. The Sidecar Pattern

The sidecar pattern is a design pattern used in microservices architectures where a secondary process or service (the "sidecar") is deployed alongside a primary application to provide supporting features and operational functionalities [3]. The primary application and the sidecar are tightly coupled and share the same lifecycle and resources, such as the filesystem and network, typically within the same container or pod.

> At its core, the sidecar pattern pairs a secondary process or service (the "sidecar") with a primary application to handle complementary tasks. These tasks include logging, monitoring, proxying, security, or configuration management. The sidecar runs alongside the main application, sharing the same host or container, but remains logically and operationally independent [3].

In this architecture, wasm_sidecar acts as a sidecar to a primary application, such as one built with ActiveDataFlow, to handle the specialized task of P2P data synchronization.

### 2.2. WebAssembly (WASM)

WebAssembly (Wasm) is a binary instruction format for a stack-based virtual machine. It is designed as a portable compilation target for programming languages, enabling deployment on the web and other environments for client and server applications [1].

The wasm_sidecar is built using the **wasm-sdk**, a multi-language SDK that provides a WASI Preview 2 compatible runtime for executing WebAssembly components [4]. This choice provides several key advantages:

| Feature | Benefit for wasm_sidecar |
| :--- | :--- |
| **Performance** | Executes at near-native speed, minimizing synchronization latency. |
| **Portability** | Runs on any platform with a compatible WASM runtime, ensuring broad compatibility. |
| **Security** | Operates in a memory-safe, sandboxed environment, isolating it from the primary application. |
| **Language Agnostic** | The wasm-sdk supports Rust, Ruby, Python, and TypeScript/JavaScript, allowing the sidecar to be integrated with a wide range of applications. |

### 2.3. ActiveDataFlow

ActiveDataFlow is a modular stream processing framework for Ruby, inspired by Apache Flink. It provides a plugin-based architecture with a core gem that defines abstract interfaces for data sources, sinks, and runtimes [2]. This allows developers to construct data pipelines that process streams of data.

The wasm_sidecar is designed to complement ActiveDataFlow by extending its capabilities from a centralized stream processing model to a decentralized, P2P synchronization network. It can be integrated as a custom runtime or a sink within an ActiveDataFlow data flow to propagate state changes to other peers.

### 2.4. JSON-RPC-LD: Strong Typing for Distributed Systems

To ensure data integrity and semantic consistency across a distributed network, the wasm_sidecar architecture employs **JSON-RPC-LD**, a lightweight extension to the JSON-RPC 2.0 protocol [5]. This protocol combines the simplicity of JSON-RPC with the semantic expressiveness of JSON-LD and the validation power of SHACL.

Key features of JSON-RPC-LD include:

*   **Mandatory `@context` Member**: All JSON-RPC `params` and `result` objects must include a JSON-LD `@context`, which provides a semantic mapping for the data fields.
*   **SHACL-based Validation**: Servers can provide a SHACL shapes graph to define the expected structure and data types for each method, enabling robust, schema-based validation.

This approach ensures that all data exchanged between peers is not only structurally correct but also semantically meaningful and machine-readable, effectively creating a strongly-typed communication layer for a distributed system.


## 3. System Architecture

The wasm_sidecar architecture is composed of several distinct components that work together to provide a seamless and robust data synchronization solution. This section details the overall architecture and the role of each component.

### 3.1. Architectural Overview

The following diagram illustrates the high-level architecture of the wasm_sidecar operating alongside a primary application within a container or pod.

```puml
@startuml
!theme plain

left to right direction

package "Application Container/POD" {
  package "Primary Application (e.g., ActiveDataFlow)" as App {
    [Source] -> [Sink]
    [Runtime] -> [Sink]
  }

  package "wasm_sidecar" as Sidecar {
    package "WASM Runtime Layer" as WasmRuntime
    package "Data Synchronization Engine" as SyncEngine
    package "JSON-RPC-LD Communication Layer" as RpcLd
    package "Peer Discovery & Management" as PeerMgmt
    package "State Management & Persistence" as State
  }

  App -down-> Sidecar : (via shared resources)
  WasmRuntime <-up-> SyncEngine
  SyncEngine -up-> RpcLd
  RpcLd -up-> PeerMgmt
  PeerMgmt -up-> State
}

Sidecar -right-> [Peer Network] : (P2P Sync)

@enduml
```

**Figure 1**: High-level architecture of the wasm_sidecar.

### 3.2. Component 1: WASM Runtime Layer

This layer is the foundation of the wasm_sidecar, responsible for executing the WebAssembly modules. It is built using the **wasm-sdk-core**, which leverages the Wasmtime runtime for efficient and secure WASM execution.

*   **Responsibilities**: This layer is responsible for loading the wasm_sidecar module, managing its lifecycle, enforcing resource constraints (e.g., memory limits), and providing the necessary APIs for the other components to interact with the WASM code.
*   **Key Features**: It supports the WebAssembly Component Model, which enables high-level, cross-language interoperability, and is fully compatible with the WASI Preview 2 specification.

### 3.3. Component 2: Data Synchronization Engine

This is the core component of the wasm_sidecar, responsible for managing the logic of data synchronization between peers.

*   **Bidirectional & Multi-Point Sync**: The engine supports both bidirectional synchronization between two peers and multi-point synchronization across a network of peers. It is designed to handle concurrent updates and ensure eventual consistency.
*   **Conflict Resolution**: To manage simultaneous updates from different peers, the engine will implement conflict resolution strategies. Initial implementations may use a simple "last-write-wins" (LWW) approach based on timestamps, with the capability to support more advanced mechanisms like vector clocks or CRDTs in the future.

### 3.4. Component 3: JSON-RPC-LD Communication Layer

This component manages all communication between peers, enforcing the strongly-typed data exchange mandated by the architecture.

*   **Protocol**: All peer communication occurs over WebSockets using the JSON-RPC-LD protocol.
*   **Validation**: Before transmitting any data, this layer validates the outgoing payload against the relevant SHACL shape to ensure it conforms to the defined data contract. Similarly, it validates all incoming data before passing it to the synchronization engine.

### 3.5. Component 4: Peer Discovery and Management

This component is responsible for discovering other peers in the network and managing the connections to them.

*   **Discovery**: The system will support multiple peer discovery mechanisms, including static configuration (a predefined list of peers), DNS-based discovery, and mDNS for local network environments.
*   **Connection Management**: It maintains a pool of active WebSocket connections to peers, handles retries and backoff strategies for failed connections, and uses keepalive messages to ensure connections remain active.

### 3.6. Component 5: State Management and Persistence

This component manages the local state of the wasm_sidecar, including synchronization metadata and a log of data changes.

*   **Storage**: It can be configured to use different storage backends, leveraging the patterns from ActiveDataFlow. Options include using the primary application's database (via ActiveRecord), a Redis instance, or an in-memory store for ephemeral data.
*   **State Tracking**: It maintains a state for each peer, including the timestamp of the last successful synchronization and a vector clock to track the history of updates. It also keeps a log of pending changes that need to be propagated to other peers.


## 4. Data Flow Patterns

The wasm_sidecar architecture supports several data flow patterns, depending on the specific use case. This section describes the primary data flows for local processing and peer-to-peer synchronization.

### 4.1. Local Data Flow and Sidecar Integration

In a typical scenario, the primary application (e.g., ActiveDataFlow) processes a stream of data. Once the data is processed and committed to a local sink (e.g., a database), the wasm_sidecar is triggered to synchronize the resulting state change with its peers.

```puml
@startuml
!theme plain

participant "Source" as Source
participant "ActiveDataFlow" as ADF
participant "Sink" as Sink
participant "wasm_sidecar" as Sidecar
participant "Peer Network" as Network

Source -> ADF : Data Stream
ADF -> Sink : Processed Data
Sink -> ADF : Commit
ADF -> Sidecar : Trigger Sync (with new data)
Sidecar -> Network : Propagate Change

@enduml
```

**Figure 2**: Local data flow with sidecar integration.

This pattern effectively decouples the application's core business logic from the complexity of distributed data synchronization. The primary application is only responsible for its own data processing and for notifying the sidecar when a change has occurred.

### 4.2. Peer-to-Peer Synchronization Flow

The P2P synchronization flow is the core of the wasm_sidecar's functionality. The process is initiated when one peer has a data change to share with another.

The sequence of events is as follows:

1.  **Local Change**: Peer A's primary application commits a change, which triggers its wasm_sidecar.
2.  **Validation**: Peer A's sidecar constructs a JSON-RPC-LD message containing the data change. It validates this message against the relevant SHACL shape to ensure correctness.
3.  **Transmission**: The validated message is sent to Peer B over a WebSocket connection.
4.  **Reception and Validation**: Peer B's sidecar receives the message and performs its own validation against the same SHACL shape.
5.  **Apply Change**: If the validation is successful, Peer B's sidecar applies the change to its local data store, typically by communicating with its own primary application.
6.  **Acknowledgment**: Peer B sends an acknowledgment message back to Peer A to confirm that the change has been successfully applied.

This flow ensures that data is validated at both ends of the communication channel, providing a high degree of data integrity and consistency.


## 5. Strong Typing with JSON-RPC-LD

A central feature of the wasm_sidecar architecture is its enforcement of strong typing in a distributed, multi-language environment. This is achieved through the mandatory use of JSON-RPC-LD for all peer-to-peer communication.

### 5.1. The Role of JSON-LD and SHACL

*   **JSON-LD**: Provides the semantic context for the data. By mapping simple JSON keys to formal ontologies or vocabularies (identified by IRIs), JSON-LD removes ambiguity and makes the data machine-readable.
*   **SHACL**: Provides the validation mechanism. A SHACL shapes graph defines the constraints for the data, such as data types, cardinality (min/max count), and patterns (e.g., for email addresses). This allows for robust, schema-based validation at runtime.

### 5.2. Type Definition and Validation Workflow

The process of defining and validating types in this architecture follows a clear workflow:

1.  **Define a JSON-LD Context**: For each data entity, a `@context` is defined. This context maps the properties of the entity to a formal vocabulary, such as `schema.org`.

    ```json
    {
      "@context": {
        "User": "http://wasm-sidecar.org/User",
        "name": "http://schema.org/name",
        "email": "http://schema.org/email"
      }
    }
    ```

2.  **Define a SHACL Shape**: A corresponding SHACL shape is created to define the constraints for the entity.

    ```turtle
    @prefix sh: <http://www.w3.org/ns/shacl#> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix ws: <http://wasm-sidecar.org/> .

    ws:UserShape
      a sh:NodeShape ;
      sh:targetClass ws:User ;
      sh:property [
        sh:path <http://schema.org/name> ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;
      ] ;
      sh:property [
        sh:path <http://schema.org/email> ;
        sh:datatype xsd:string ;
        sh:maxCount 1 ;
      ] .
    ```

3.  **Runtime Validation**: During the synchronization process, the wasm_sidecar uses the SHACL shape to validate the data. This happens both before sending a change and upon receiving a change, ensuring that only valid data is ever processed or stored.

This workflow guarantees that all peers in the network adhere to the same data contracts, preventing data corruption and ensuring interoperability.


## 6. Deployment and Integration

The wasm_sidecar is designed to be deployed in a variety of environments, from modern container orchestration platforms to traditional server setups.

### 6.1. Deployment Scenarios

*   **Kubernetes**: The recommended deployment model is as a sidecar container within the same pod as the primary application. This allows them to share network and storage resources seamlessly.

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: activedataflow-with-sidecar
    spec:
      containers:
      - name: activedataflow
        image: activedataflow:latest
      - name: wasm-sidecar
        image: wasm-sidecar:latest
    ```

*   **Docker Compose**: For development and smaller-scale deployments, Docker Compose can be used to define the primary application and the sidecar as services that share a network and volumes.

### 6.2. Integration with the Primary Application

The wasm_sidecar can be integrated with the primary application in several ways:

*   **As a Custom Runtime**: In a framework like ActiveDataFlow, the sidecar can be integrated as a custom runtime that is triggered after the main data flow completes.
*   **Via a Simple API**: The wasm-sdk provides a simple, high-level API for loading and interacting with the WASM module. This allows for easy integration with applications written in Ruby, Python, TypeScript/JavaScript, or Rust.

    ```ruby
    # Example of integrating with the wasm_sidecar in Ruby
    require 'wasm_sdk_core'

    runtime = WasmSdkCore::Runtime.new
    sidecar = runtime.load_module('wasm_sidecar.wasm')
    sidecar.sync_data(my_data)
    ```


## 7. Conclusion

The **wasm_sidecar** architecture presents a modern, robust, and scalable solution for peer-to-peer data synchronization in distributed systems. By leveraging the strengths of several key technologies, it addresses common challenges such as data consistency, interoperability, and type safety.

The use of the **sidecar pattern** effectively decouples the complex logic of data synchronization from the primary application's business logic, leading to a more modular and maintainable system. The choice of **WebAssembly** as the execution environment provides portability, security, and near-native performance, while the multi-language **wasm-sdk** ensures that the solution can be integrated with a wide range of applications.

Furthermore, the adoption of **JSON-RPC-LD** as the communication protocol is a key innovation of this architecture. By enforcing strong typing through JSON-LD contexts and SHACL validation, it eliminates data ambiguity and ensures a high degree of data integrity across the distributed network.

In conclusion, the wasm_sidecar architecture offers a compelling approach for building resilient and interoperable distributed systems. It is well-suited for applications that require reliable data synchronization without sacrificing performance or scalability.

---

## 8. References

[1] [WebAssembly Official Website](https://webassembly.org/)

[2] [ActiveDataFlow GitHub Repository](https://github.com/activedataflow/active_data_flow)

[3] [The Sidecar Pattern Explained: Decoupling Operational Features](https://blog.bytebytego.com/p/the-sidecar-pattern-explained-decoupling)

[4] [wasm-sdk GitHub Repository](https://github.com/magenticmarketactualskill/wasm-sdk)

[5] [json-rpc-ld GitHub Repository](https://github.com/magenticmarketactualskill/json-rpc-ld)
