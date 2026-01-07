# wasm_sidecar Architecture Research

## WebAssembly Core Concepts

### Overview
- **WebAssembly (Wasm)**: Binary instruction format for a stack-based virtual machine
- Designed as portable compilation target for programming languages
- Enables deployment on web for client and server applications

### Key Characteristics
1. **Efficient and Fast**
   - Stack machine designed for size- and load-time-efficient binary format
   - Executes at native speed using common hardware capabilities
   - Available on wide range of platforms

2. **Safe**
   - Memory-safe, sandboxed execution environment
   - Can be implemented inside existing JavaScript virtual machines
   - Enforces same-origin and permissions security policies in web context

3. **Open and Debuggable**
   - Pretty-printed textual format for debugging, testing, learning
   - Source viewing capability for Wasm modules

4. **Part of Open Web Platform**
   - Versionless, feature-tested, backwards-compatible
   - Can call into/out of JavaScript context
   - Access browser functionality through Web APIs
   - Supports non-web embeddings

---

## Sources to Review
- [ ] https://github.com/activedataflow
- [ ] https://blog.bytebytego.com/p/the-sidecar-pattern-explained-decoupling
- [ ] https://github.com/magenticmarketactualskill/wasm-sdk.git
- [ ] https://github.com/magenticmarketactualskill/json-rpc-ld.git

## ActiveDataFlow Overview

**ActiveDataFlow** is a modular stream processing framework for Ruby inspired by Apache Flink. It provides a plugin-based architecture where a core gem defines abstract interfaces and separate gems provide concrete implementations for different runtimes and connectors.

### Architecture Components

ActiveDataFlow follows a plugin-based architecture with three main layers:

1. **Core Gem (active_data_flow)**
   - Provides Rails engine and abstract interfaces
   - Manages data flow registration and lifecycle
   - Web interface for managing data flows at `/active_data_flow`

2. **Connector Gems** - Implement data sources and sinks
   - `active_data_flow-connector-source-active_record` - Source connector for ActiveRecord
   - `active_data_flow-connector-sink-active_record` - Sink connector for ActiveRecord
   - `active_data_flow-connector-active_record` - Combined connector

3. **Runtime Gems** - Implement execution environments
   - `active_data_flow-runtime-heartbeat` - Heartbeat-based runtime execution

### Key Features

**Storage Backends**: Multiple storage backend support
- ActiveRecord (default): Uses Rails database
- Redcord Redis: Uses Redis via Redcord gem
- Redcord Redis Emulator: Uses Rails cache (no separate Redis needed)

**Data Flow Pattern**: Data flows consist of:
- **Source**: Where data originates (e.g., ActiveRecord models with scopes)
- **Sink**: Where data is written (e.g., backup tables, external systems)
- **Runtime**: Execution environment (e.g., heartbeat-based intervals)

**Serialization Approach**: 
- Named scopes (serializable - recommended for persistence)
- Direct scopes (for immediate use, not serializable)

### Data Flow Example

```ruby
source = ActiveDataFlow::Connector::Source::ActiveRecordSource.new(
  model_class: User,
  scope_name: :active,
  batch_size: 100
)

sink = ActiveDataFlow::Connector::Sink::ActiveRecordSink.new(
  model_class: UserBackup,
  batch_size: 100
)

runtime = ActiveDataFlow::Runtime::Heartbeat.new(
  interval: 60
)

ActiveDataFlow::DataFlow.create!(
  name: "user_sync",
  source: source,
  sink: sink,
  runtime: runtime
)
```

### Related Repositories
- `active_data_flow-examples-rails8-demo` - Example implementations
- `http_store_rails` - HTTP storage integration
- `rails8-json-rpc-demo` - JSON-RPC demonstration

---


## Sidecar Pattern Overview

The **sidecar pattern** is a design pattern that has gained prominence in modern software engineering. It pairs a secondary process or service (the "sidecar") with a primary application to handle complementary tasks.

### Core Concept

The sidecar pattern can be compared to a motorcycle with a sidecar. The motorcycle (the primary service) is the main driver responsible for core functionality, while the sidecar (the auxiliary service) carries additional tools or passengers, assisting the main vehicle without interfering with its operation.

In software systems, the sidecar extends the capabilities of the primary application without being tightly coupled to it.

### Key Characteristics

**Deployment Model**: The sidecar runs alongside the main application, sharing the same host or container (POD in Kubernetes), but remains logically and operationally independent.

**Shared Resources**: App Container and Sidecar Container share:
- Disk or Network resources within the POD
- Communication via localhost or shared filesystem

**Separation of Concerns**:
- **Core Functionality**: Handled by primary application
- **Operational Functionality**: Handled by sidecar container

### Common Use Cases

1. **Logging and Monitoring**
   - Sidecar collects logs from primary container
   - Forwards to centralized log storage (e.g., S3 Bucket)
   - Example: Fluentd or Logging Agent

2. **Service Discovery**
   - Helps applications discover and communicate with other services

3. **Proxying and Routing**
   - Manages network traffic routing
   - Load balancing and request forwarding

4. **Security and Authentication**
   - Handles authentication, authorization, encryption
   - Offloads security concerns from main application

5. **Configuration Management**
   - Manages dynamic configuration updates
   - Separates config logic from business logic

### Demo Example Pattern

The cheatsheet shows a **Git Sync Container** pattern:
- **Repository**: Central data source
- **Git Sync Container**: Fetches updates from repository
- **Shared Filesystem**: Storage layer for synchronized data
- **NGINX Server**: Reads from shared filesystem and serves content

This demonstrates how a sidecar can handle data synchronization while the primary service focuses on serving content.

### Sidecar for Reusability

**Architecture**: Microservice architecture with common operational functionality
- **Microservice A** + **Sidecar**
- **Microservice C** + **Sidecar**
- **Common Operational Functionality Across Services** provided by standardized sidecar

This enables consistent operational features across multiple microservices without duplicating code.

### Benefits

1. **Enhanced Modularity**: Separation of concerns between business logic and operational features
2. **Reusability**: Same sidecar can be used across multiple applications
3. **Simplified Maintenance**: Update operational features without modifying main application
4. **Improved Observability**: Centralized logging, monitoring, and metrics collection

### Challenges

1. **Increased Complexity**: Additional components to manage and orchestrate
2. **Resource Contention**: Sidecar and main app share resources (CPU, memory, network)
3. **Debugging Overhead**: More moving parts can complicate troubleshooting
4. **Security Concerns**: Sidecar has access to same resources as main application

---


## WASM-SDK Overview

**WASM-SDK-CORE** is a WASI Preview 2 compatible runtime packaged for the Rust community. This library provides a robust foundation for executing WebAssembly components following the Component Model specification.

### Key Features

1. **WASI Preview 2 Support**: Full compatibility with the latest WASI specification
2. **Component Model**: Implements the WebAssembly Component Model
3. **Wasmtime Compatible**: Built on top of the industry-standard Wasmtime runtime
4. **jco Compatible**: Works seamlessly with JavaScript Component Tools
5. **Easy Integration**: Simple API for embedding in Rust applications

### Multi-Language Support

The SDK provides implementations across multiple languages:
- **Ruby** (26.2%)
- **Python** (26.0%)
- **TypeScript** (18.1%)
- **JavaScript** (14.0%)
- **Rust** (13.4%)
- **Gherkin** (2.3%) - for BDD testing

### Architecture Components

The runtime is built on several key components:

1. **Runtime**: The main execution environment for WebAssembly modules
2. **RuntimeConfig**: Configuration options for customizing runtime behavior
3. **Wasmtime Integration**: Leverages Wasmtime for efficient WASM execution

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `wasi_enabled` | bool | true | Enable WASI support |
| `max_memory` | Option<usize> | 1GB | Maximum memory allocation |
| `component_model` | bool | true | Enable Component Model features |

### Quick Start Example (Rust)

```rust
use wasm_sdk_core::{init, RuntimeConfig, Runtime};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize with default configuration
    let runtime = init()?;
    
    // Or create with custom configuration
    let config = RuntimeConfig {
        wasi_enabled: true,
        max_memory: Some(512 * 1024 * 1024), // 512MB
        component_model: true,
    };
    let custom_runtime = Runtime::new(config)?;
    
    Ok(())
}
```

### Component Model Support

The runtime fully supports the WebAssembly Component Model, enabling:
- **Interface types** for rich data exchange
- **Component linking and composition**
- **WASI Preview 2 interfaces**
- **Cross-language interoperability**

### Compatibility

- **Wasmtime**: Compatible with Wasmtime 26.0+
- **WASI**: Supports WASI Preview 2
- **Rust**: Requires Rust 1.70 or later

### Testing Infrastructure

The SDK includes comprehensive testing:
- Unit tests (RSpec for Ruby, pytest for Python, Jest for TypeScript/JavaScript)
- Integration tests (Rust)
- BDD tests (Cucumber/Gherkin)
- Runtime feature tests

---


## JSON-RPC-LD Overview

**JSON-RPC-LD 0.2** is a lightweight extension to the JSON-RPC 2.0 protocol that incorporates the semantic expressiveness of JSON-LD (JSON for Linked Data) and the validation capabilities of the Shapes Constraint Language (SHACL).

### Problem Statement

JSON-RPC 2.0 is a simple and effective protocol for remote procedure calls. However, it lacks a standardized mechanism for expressing the semantic meaning of the data exchanged between client and server. This can lead to:
- **Ambiguity** in data interpretation
- **Tight coupling** between client and server implementations
- **Lack of validation** for data structure and types

### Solution Approach

JSON-RPC-LD addresses these issues by:

1. **Mandatory JSON-LD Contexts**: Introducing a mandatory mechanism for embedding JSON-LD contexts within JSON-RPC messages
2. **Semantic Richness**: Allowing clients and servers to exchange data that is not only structured but also semantically rich and machine-readable
3. **SHACL Validation**: Providing a way for servers to publish SHACL shapes that define the expected structure and types of data for each method

### Key Modifications to JSON-RPC 2.0

#### 2.1. The `@context` Member

A JSON-RPC-LD Request or Response object **MUST** include a `@context` member within the `params` or `result` object, respectively.

**Purpose**:
- Provides a mapping from terms used in the `params` or `result` object to IRIs
- Enables data to be interpreted as Linked Data
- Ensures all data exchanged has explicit semantic meaning
- Prevents ambiguity in data interpretation

**Requirement**: The value of the `@context` member MUST be a valid JSON-LD context, as defined in the JSON-LD 1.1 specification.

#### 2.2. SHACL-based Validation

A JSON-RPC-LD server **MAY** provide a SHACL shapes graph to describe the expected structure and types of the `params` and `result` for each method.

**Benefits**:
- Enables client-side validation
- Provides clear documentation for developers
- Defines expected data structure and types

**Discovery**: The mechanism for discovering the SHACL shapes graph is not defined in this specification, but it is **RECOMMENDED** that servers provide a link to the shapes graph in their API documentation.

### Example: getUser Method

#### Request Example

```json
{
  "jsonrpc": "2.0",
  "method": "getUser",
  "params": {
    "@context": {
      "id": "@id",
      "User": "http://example.org/User",
      "userId": "http://example.org/User#id"
    },
    "@type": "User",
    "userId": 123
  },
  "id": 1
}
```

#### Response Example

```json
{
  "jsonrpc": "2.0",
  "result": {
    "@context": {
      "id": "@id",
      "User": "http://example.org/User",
      "name": "http://xmlns.com/foaf/0.1/name",
      "email": "http://xmlns.com/foaf/0.1/mbox"
    },
    "@id": "http://example.org/users/123",
    "@type": "User",
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  "id": 1
}
```

#### SHACL Shapes Example

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ex: <http://example.org/> .

ex:GetUserParamsShape
  a sh:NodeShape ;
  sh:targetClass ex:User ;
  sh:property [
    sh:path ex:User#id ;
    sh:datatype xsd:integer ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .

ex:GetUserResultShape
  a sh:NodeShape ;
  sh:targetClass ex:User ;
  sh:property [
    sh:path <http://xmlns.com/foaf/0.1/name> ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] ;
  sh:property [
    sh:path <http://xmlns.com/foaf/0.1/mbox> ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

### Interoperability Note

JSON-RPC and JSON-RPC-LD are interoperable only to the degree that applications accommodate that feature. This specification itself does not allow any unconstrained data types - **all data types must be explicitly defined through JSON-LD contexts and validated against SHACL shapes**.

### Strong Typing Benefits

1. **Explicit Type Definitions**: All data types must be explicitly defined through JSON-LD contexts
2. **Validation**: SHACL shapes provide runtime validation of data structure and types
3. **Semantic Clarity**: JSON-LD contexts provide semantic meaning to data fields
4. **Machine-Readable**: Data can be processed and understood by machines without ambiguity
5. **Documentation**: SHACL shapes serve as living documentation of API contracts

### References

- [1] JSON-RPC 2.0 Specification
- [2] JSON-LD 1.1
- [3] Shapes Constraint Language (SHACL)
- [4] RFC 2119: Key words for use in RFCs to Indicate Requirement Levels

---

