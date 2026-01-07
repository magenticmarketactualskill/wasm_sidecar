# wasm_sidecar Architecture Analysis

## System Overview

The **wasm_sidecar** is a WebAssembly-based sidecar component designed to complement ActiveDataFlow by providing peer-to-peer bidirectional data synchronization with strong typing enforcement through JSON-RPC-LD.

## Core Design Principles

### 1. Complementary Architecture

wasm_sidecar is designed to **complement** ActiveDataFlow, not replace it. The relationship can be understood as:

- **ActiveDataFlow**: Provides stream processing framework with source-sink-runtime pattern for data flows within a centralized system
- **wasm_sidecar**: Extends ActiveDataFlow's capabilities by adding decentralized peer-to-peer synchronization capabilities

### 2. Sidecar Pattern Application

Following the sidecar pattern principles, wasm_sidecar operates as an auxiliary service that:

- **Runs alongside** the main application (ActiveDataFlow)
- **Shares resources** with the primary application (same POD/container)
- **Remains logically independent** from the core business logic
- **Handles operational concerns** (data synchronization, type validation, peer communication)

### 3. WebAssembly Foundation

Built with wasm-sdk, the sidecar leverages WebAssembly's key advantages:

- **Portability**: Runs across different platforms and environments
- **Performance**: Near-native execution speed
- **Security**: Sandboxed execution environment
- **Language Agnostic**: Can be called from Ruby, Python, TypeScript, JavaScript, Rust
- **WASI Preview 2**: Modern system interface for WebAssembly components

## Architectural Components

### Component 1: WASM Runtime Layer

**Purpose**: Provides the execution environment for WebAssembly modules

**Key Technologies**:
- wasm-sdk-core (WASI Preview 2 compatible)
- Wasmtime runtime integration
- Component Model support

**Configuration**:
```rust
RuntimeConfig {
    wasi_enabled: true,
    max_memory: Some(512 * 1024 * 1024), // 512MB
    component_model: true,
}
```

**Responsibilities**:
- Initialize and manage WASM runtime
- Load and execute WASM modules
- Provide cross-language interoperability
- Enforce memory and resource limits

### Component 2: Data Synchronization Engine

**Purpose**: Manages peer-to-peer bidirectional data synchronization

**Architecture Pattern**: Inspired by ActiveDataFlow's source-sink pattern, but adapted for P2P

**Key Capabilities**:

1. **Bidirectional Sync**
   - Push changes to peers
   - Pull changes from peers
   - Conflict resolution strategies
   - Eventually consistent state

2. **Multi-Point Sync**
   - Support for multiple peer connections
   - Mesh topology for distributed synchronization
   - Gossip protocol for state propagation
   - Quorum-based consistency

3. **Sync Strategies**
   - Real-time sync (immediate propagation)
   - Batch sync (periodic synchronization)
   - Delta sync (only changed data)
   - Full sync (complete state transfer)

**Integration with ActiveDataFlow**:
```
ActiveDataFlow DataFlow
├── Source (e.g., ActiveRecord)
├── Sink (e.g., Local Database)
└── Runtime (e.g., Heartbeat)
    └── wasm_sidecar (Peer Sync)
        ├── Sync to Peer A
        ├── Sync to Peer B
        └── Sync to Peer C
```

### Component 3: JSON-RPC-LD Communication Layer

**Purpose**: Provides strongly-typed, semantically-rich communication between peers

**Key Features**:

1. **Strong Typing Enforcement**
   - All data types explicitly defined via JSON-LD contexts
   - SHACL shapes for runtime validation
   - Type safety across language boundaries

2. **Semantic Clarity**
   - JSON-LD contexts provide semantic meaning
   - Machine-readable data structures
   - Linked Data principles

3. **Validation Pipeline**
   ```
   Data → JSON-LD Context → SHACL Validation → Transmission → Peer
   ```

**Message Structure**:
```json
{
  "jsonrpc": "2.0",
  "method": "syncData",
  "params": {
    "@context": {
      "DataSync": "http://wasm-sidecar.org/DataSync",
      "timestamp": "http://schema.org/DateTime",
      "payload": "http://wasm-sidecar.org/DataSync#payload"
    },
    "@type": "DataSync",
    "timestamp": "2026-01-06T12:00:00Z",
    "payload": { /* data */ }
  },
  "id": 1
}
```

### Component 4: Peer Discovery and Management

**Purpose**: Discovers and manages peer connections

**Capabilities**:

1. **Discovery Mechanisms**
   - Static configuration (known peers)
   - DNS-based discovery
   - mDNS for local network discovery
   - Distributed hash table (DHT) for decentralized discovery

2. **Connection Management**
   - WebSocket connections for bidirectional communication
   - Connection pooling and reuse
   - Automatic reconnection on failure
   - Heartbeat/keepalive mechanisms

3. **Peer Registry**
   - Active peers list
   - Peer capabilities and versions
   - Sync state per peer
   - Health monitoring

### Component 5: State Management and Persistence

**Purpose**: Manages local state and synchronization metadata

**Storage Backend Options** (leveraging ActiveDataFlow patterns):
- ActiveRecord (default)
- Redis (via Redcord)
- In-memory cache

**Data Structures**:

1. **Sync State**
   ```ruby
   {
     peer_id: "peer-abc-123",
     last_sync_timestamp: "2026-01-06T12:00:00Z",
     sync_vector_clock: { "self": 42, "peer-abc-123": 38 },
     pending_changes: []
   }
   ```

2. **Change Log**
   ```ruby
   {
     change_id: "change-xyz-789",
     timestamp: "2026-01-06T12:00:00Z",
     operation: "update",
     entity_type: "User",
     entity_id: 123,
     data: { /* changed data */ },
     vector_clock: { "self": 42 }
   }
   ```

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     Application Container/POD                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              ActiveDataFlow (Primary Service)              │ │
│  │                                                            │ │
│  │  ┌──────────┐    ┌──────────┐    ┌─────────────────┐    │ │
│  │  │  Source  │───▶│   Sink   │    │  Runtime        │    │ │
│  │  │          │    │          │    │  (Heartbeat)    │    │ │
│  │  └──────────┘    └──────────┘    └────────┬────────┘    │ │
│  │                                            │              │ │
│  └────────────────────────────────────────────┼──────────────┘ │
│                                               │                 │
│                                               ▼                 │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              wasm_sidecar (Sidecar Service)                │ │
│  │                                                            │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │           WASM Runtime Layer                        │  │ │
│  │  │  (wasm-sdk-core + Wasmtime + Component Model)      │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                            │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │      Data Synchronization Engine                    │  │ │
│  │  │  • Bidirectional Sync                               │  │ │
│  │  │  • Multi-Point Sync                                 │  │ │
│  │  │  • Conflict Resolution                              │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                            │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │      JSON-RPC-LD Communication Layer                │  │ │
│  │  │  • Strong Typing (JSON-LD + SHACL)                  │  │ │
│  │  │  • Semantic Validation                              │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                            │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │      Peer Discovery and Management                  │  │ │
│  │  │  • Discovery Mechanisms                             │  │ │
│  │  │  • Connection Management                            │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                            │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │      State Management and Persistence               │  │ │
│  │  │  • Sync State                                       │  │ │
│  │  │  • Change Log                                       │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                   │
│                    Shared Resources:                              │
│                    • Network                                      │
│                    • Filesystem                                   │
│                    • Memory                                       │
│                                                                   │
└───────────────────────────┬───────────────────────────────────────┘
                            │
                            │ P2P Sync
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐         ┌─────────┐         ┌─────────┐
   │ Peer A  │         │ Peer B  │         │ Peer C  │
   │ (wasm_  │         │ (wasm_  │         │ (wasm_  │
   │ sidecar)│         │ sidecar)│         │ sidecar)│
   └─────────┘         └─────────┘         └─────────┘
```

## Data Flow Patterns

### Pattern 1: Local Data Flow (ActiveDataFlow)

```
Source (DB) → Transform → Sink (Backup DB)
     ↓
  wasm_sidecar
     ↓
  Sync to Peers
```

### Pattern 2: Peer-to-Peer Sync Flow

```
Peer A                    wasm_sidecar                    Peer B
  │                             │                             │
  │  1. Local Change            │                             │
  ├────────────────────────────▶│                             │
  │                             │                             │
  │  2. JSON-LD Context         │                             │
  │     + SHACL Validation      │                             │
  │                             │                             │
  │  3. JSON-RPC-LD Message     │                             │
  │                             ├────────────────────────────▶│
  │                             │                             │
  │                             │  4. Receive & Validate      │
  │                             │                             │
  │                             │  5. Apply Change            │
  │                             │◀────────────────────────────┤
  │                             │                             │
  │  6. Acknowledgment          │                             │
  │◀────────────────────────────┤                             │
```

### Pattern 3: Multi-Point Sync Flow

```
         Peer A
            │
            │ Sync
            ▼
    wasm_sidecar (Central)
       ╱    │    ╲
      ╱     │     ╲
   Sync   Sync   Sync
    ╱       │       ╲
   ▼        ▼        ▼
Peer B   Peer C   Peer D
```

## Strong Typing Implementation

### Type Definition Workflow

1. **Define JSON-LD Context**
   ```json
   {
     "@context": {
       "User": "http://wasm-sidecar.org/User",
       "id": "@id",
       "name": "http://schema.org/name",
       "email": "http://schema.org/email",
       "createdAt": "http://schema.org/dateCreated"
     }
   }
   ```

2. **Define SHACL Shape**
   ```turtle
   @prefix sh: <http://www.w3.org/ns/shacl#> .
   @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
   @prefix ws: <http://wasm-sidecar.org/> .
   
   ws:UserShape
     a sh:NodeShape ;
     sh:targetClass ws:User ;
     sh:property [
       sh:path ws:User#id ;
       sh:datatype xsd:integer ;
       sh:minCount 1 ;
       sh:maxCount 1 ;
     ] ;
     sh:property [
       sh:path <http://schema.org/name> ;
       sh:datatype xsd:string ;
       sh:minCount 1 ;
       sh:maxCount 1 ;
     ] ;
     sh:property [
       sh:path <http://schema.org/email> ;
       sh:datatype xsd:string ;
       sh:pattern "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$" ;
       sh:minCount 1 ;
       sh:maxCount 1 ;
     ] .
   ```

3. **Runtime Validation**
   ```rust
   // In WASM module
   fn validate_and_sync(data: &str) -> Result<(), ValidationError> {
       // Parse JSON-LD
       let json_ld = parse_json_ld(data)?;
       
       // Load SHACL shape
       let shape = load_shacl_shape("UserShape")?;
       
       // Validate
       let validation_result = validate_shacl(&json_ld, &shape)?;
       
       if validation_result.is_valid() {
           // Proceed with sync
           sync_to_peers(&json_ld)?;
           Ok(())
       } else {
           Err(ValidationError::ShaclViolation(validation_result.errors()))
       }
   }
   ```

## Integration Points

### Integration with ActiveDataFlow

```ruby
# In ActiveDataFlow runtime
class WasmSidecarRuntime < ActiveDataFlow::Runtime::Base
  def initialize(config)
    @wasm_runtime = WasmSdkCore::Runtime.new(
      wasi_enabled: true,
      max_memory: 512 * 1024 * 1024,
      component_model: true
    )
    @sidecar_module = @wasm_runtime.load_module("wasm_sidecar.wasm")
  end
  
  def execute(data_flow)
    # Execute normal data flow
    result = super(data_flow)
    
    # Trigger sidecar sync
    @sidecar_module.call("sync_data", {
      data: result,
      context: data_flow.context,
      shape: data_flow.shape
    })
    
    result
  end
end
```

### Multi-Language Support

**Ruby**:
```ruby
require 'wasm_sdk_core'

runtime = WasmSdkCore::Runtime.new
sidecar = runtime.load_module('wasm_sidecar.wasm')
sidecar.sync_data(user_data)
```

**Python**:
```python
from wasm_sdk_core import Runtime

runtime = Runtime()
sidecar = runtime.load_module('wasm_sidecar.wasm')
sidecar.sync_data(user_data)
```

**TypeScript**:
```typescript
import { Runtime } from 'wasm-sdk-core';

const runtime = new Runtime();
const sidecar = await runtime.loadModule('wasm_sidecar.wasm');
await sidecar.syncData(userData);
```

## Benefits of the Architecture

### 1. Separation of Concerns
- **ActiveDataFlow**: Handles stream processing and data transformation
- **wasm_sidecar**: Handles peer synchronization and type validation

### 2. Reusability
- Same sidecar can be used across multiple ActiveDataFlow instances
- Standardized sync protocol via JSON-RPC-LD

### 3. Performance
- WASM provides near-native performance
- Efficient binary format for module distribution
- Sandboxed execution prevents interference

### 4. Type Safety
- JSON-LD provides semantic clarity
- SHACL ensures runtime validation
- Prevents type-related bugs in distributed systems

### 5. Portability
- WASM runs on any platform with a compatible runtime
- Language-agnostic interface
- Easy deployment across heterogeneous environments

### 6. Scalability
- Peer-to-peer architecture scales horizontally
- No single point of failure
- Eventually consistent distributed state

## Challenges and Mitigations

### Challenge 1: Conflict Resolution

**Problem**: Multiple peers may modify the same data simultaneously

**Mitigation**:
- Vector clocks for causality tracking
- Last-write-wins (LWW) strategy
- Operational transformation (OT) for complex types
- Conflict-free replicated data types (CRDTs)

### Challenge 2: Network Partitions

**Problem**: Peers may become temporarily disconnected

**Mitigation**:
- Local buffering of changes
- Automatic reconnection with exponential backoff
- Sync queue persistence
- Eventual consistency guarantees

### Challenge 3: Schema Evolution

**Problem**: JSON-LD contexts and SHACL shapes may change over time

**Mitigation**:
- Versioned contexts and shapes
- Backward compatibility checks
- Migration strategies
- Graceful degradation

### Challenge 4: Performance Overhead

**Problem**: Validation and serialization may introduce latency

**Mitigation**:
- Async validation pipeline
- Batch processing of changes
- Caching of parsed contexts and shapes
- Optimized WASM modules

## Deployment Scenarios

### Scenario 1: Kubernetes Deployment

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: activedataflow-with-sidecar
spec:
  containers:
  - name: activedataflow
    image: activedataflow:latest
    ports:
    - containerPort: 3000
  - name: wasm-sidecar
    image: wasm-sidecar:latest
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: shared-data
      mountPath: /data
  volumes:
  - name: shared-data
    emptyDir: {}
```

### Scenario 2: Docker Compose

```yaml
version: '3.8'
services:
  activedataflow:
    image: activedataflow:latest
    ports:
      - "3000:3000"
    volumes:
      - shared-data:/data
  
  wasm-sidecar:
    image: wasm-sidecar:latest
    ports:
      - "8080:8080"
    volumes:
      - shared-data:/data
    environment:
      - PEERS=peer-a:8080,peer-b:8080

volumes:
  shared-data:
```

### Scenario 3: Standalone Deployment

```bash
# Start ActiveDataFlow
rails server -p 3000 &

# Start wasm_sidecar
wasm-sidecar --port 8080 --peers peer-a:8080,peer-b:8080 &
```

## Future Enhancements

1. **Advanced Conflict Resolution**
   - CRDT implementations for common data types
   - Custom conflict resolution strategies
   - Interactive conflict resolution UI

2. **Enhanced Discovery**
   - Blockchain-based peer discovery
   - Decentralized identity (DID) integration
   - Zero-knowledge proofs for privacy

3. **Performance Optimizations**
   - WASM SIMD for faster validation
   - Parallel processing of sync operations
   - Incremental validation

4. **Monitoring and Observability**
   - Distributed tracing across peers
   - Sync metrics and dashboards
   - Anomaly detection

5. **Security Enhancements**
   - End-to-end encryption
   - Peer authentication and authorization
   - Audit logging

---

## Summary

The wasm_sidecar architecture provides a robust, scalable, and type-safe solution for peer-to-peer data synchronization that complements ActiveDataFlow's stream processing capabilities. By leveraging WebAssembly for portability and performance, the sidecar pattern for separation of concerns, and JSON-RPC-LD for strong typing, the system achieves a balance between flexibility, safety, and efficiency.
