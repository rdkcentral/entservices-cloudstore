# CloudStore

## Purpose

Provide Thunder/WPEFramework applications with secure cloud-backed key-value storage across account and device scopes.

## Overview

The CloudStore plugin provides Thunder/WPEFramework applications with secure cloud-backed key-value storage. It exposes account- and device-scoped storage through JSON-RPC and the `Exchange::IStore2` interface, and forwards operations to a distributed secure-storage gRPC service.

## Description

CloudStore is a Thunder/WPEFramework-based service that enables RDK applications to store, retrieve, and manage data with account and device-level scoping through a secure gRPC connection to a distributed gateway secure storage service. The plugin reads an endpoint URI and optional RFC override, obtains credentials from the SecurityAgent when available, creates an implementation instance, and exposes generated JSON-RPC and C++ storage interfaces.

The implementation is divided into three layers:

- The CloudStore Thunder plugin manages lifecycle, configuration, JSON-RPC registration, notifications, and remote implementation connections.
- The CloudStore implementation delegates storage operations to the gRPC-backed `IStore2` implementation.
- The gRPC Store2 client builds secure-storage requests with partner, account, and device identity fields and communicates with the secure-storage service.

## Requirements

### Requirement: Plugin lifecycle and configuration

The system SHALL initialize and expose the CloudStore plugin as Thunder service `org.rdk.CloudStore` and SHALL tear down implementation resources cleanly.

#### Scenario: Initialize with a configured storage endpoint

- **WHEN** the plugin receives an activated Thunder shell service
- **THEN** it SHALL read the `uri` configuration and SHALL obtain an RFC override for `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.CloudStore.Uri` when RFC support is enabled and the parameter is available
- **AND** it SHALL set `CLOUDSTORE_URI` for the implementation
- **AND** it SHALL create and configure the out-of-process `CloudStoreImplementation`
- **AND** it SHALL register the JSON-RPC and value-change notification surfaces

#### Scenario: Initialize SecurityAgent credentials

- **WHEN** the SecurityAgent plugin is available during initialization
- **THEN** the plugin SHALL request a service token and SHALL publish it as `CLOUDSTORE_TOKEN`
- **AND** it SHALL release the SecurityAgent interface after token acquisition

#### Scenario: Deinitialize the plugin

- **WHEN** the plugin is deinitialized
- **THEN** it SHALL unregister notification sinks
- **AND** it SHALL release and terminate the implementation remote connection
- **AND** it SHALL release the Thunder shell reference

#### Scenario: Implementation process fails

- **WHEN** the implementation remote connection matching the plugin connection ID is deactivated
- **THEN** the plugin SHALL schedule its own deactivation with failure state

### Requirement: Account and device storage operations

The system SHALL provide set, get, delete-key, and delete-namespace operations for account and device scopes.

#### Scenario: Set a value

- **WHEN** a caller sets a namespace/key/value with account or device scope
- **THEN** the system SHALL send an `UpdateValue` request to the secure-storage service
- **AND** it SHALL include partner, account, and device identities
- **AND** it SHALL map account scope to `SCOPE_ACCOUNT` and device scope to `SCOPE_DEVICE`
- **AND** it SHALL include TTL as a protobuf duration only when TTL is non-zero

#### Scenario: Set a value successfully

- **WHEN** the secure-storage `UpdateValue` response succeeds
- **THEN** the system SHALL return `ERROR_NONE`
- **AND** it SHALL dispatch a value-change notification asynchronously to registered listeners

#### Scenario: Get a value

- **WHEN** a caller gets a namespace/key with account or device scope
- **THEN** the system SHALL send a `GetValue` request containing the composite key and identity fields
- **AND** it SHALL return the stored value and remaining TTL

#### Scenario: Get a value without expiration

- **WHEN** the secure-storage response contains a value with neither TTL nor an expiration timestamp
- **THEN** the system SHALL return the value with TTL zero

#### Scenario: Get a value with TTL

- **WHEN** the secure-storage response contains a TTL duration
- **THEN** the system SHALL return the TTL duration in seconds

#### Scenario: Get a value with expiration time

- **WHEN** the secure-storage response contains an expiration timestamp
- **AND** system time is synchronized
- **THEN** the system SHALL return the remaining lifetime as expiration time minus the current time

#### Scenario: Get a value while time is unsynchronized

- **WHEN** the secure-storage response contains an expiration timestamp
- **AND** system time is not synchronized
- **THEN** the system SHALL return `ERROR_PENDING_CONDITIONS`

#### Scenario: Delete one key

- **WHEN** a caller deletes a namespace/key
- **THEN** the system SHALL send a `DeleteValue` request for the corresponding composite key
- **AND** it SHALL return success only when the secure-storage response succeeds

#### Scenario: Delete an entire namespace

- **WHEN** a caller deletes a namespace
- **THEN** the system SHALL send a `DeleteAllValues` request for the namespace and selected scope
- **AND** it SHALL remove all key/value pairs covered by that namespace and scope

### Requirement: JSON-RPC and C++ interfaces

The plugin SHALL expose storage operations through generated Thunder JSON-RPC stubs and the `Exchange::IStore2` interface.

#### Scenario: Invoke storage operation over JSON-RPC

- **WHEN** a Thunder JSON-RPC caller invokes `getValue`, `setValue`, `deleteKey`, or `deleteNamespace`
- **THEN** the plugin SHALL route the invocation to the corresponding `IStore2` implementation operation
- **AND** it SHALL preserve the requested scope, namespace, key, value, and TTL

#### Scenario: Delegate storage operations within the plugin

- **WHEN** the CloudStore implementation receives an `IStore2` operation
- **THEN** it SHALL delegate the operation to its account/device storage backend
- **AND** account-scoped calls SHALL remain account-scoped for the backend

### Requirement: Secure transport and authentication

The system SHALL use authenticated secure transport for remote secure-storage endpoints and SHALL attach device identity to every storage request.

#### Scenario: Connect to a remote endpoint

- **WHEN** the configured gRPC URI is not localhost or `0.0.0.0`
- **THEN** the system SHALL create the channel with TLS/SSL credentials
- **AND** it SHALL add `Bearer <token>` authorization metadata to storage requests

#### Scenario: Connect to a local development endpoint

- **WHEN** the configured gRPC URI is localhost or `0.0.0.0`
- **THEN** the system SHALL use insecure channel credentials
- **AND** it SHALL omit bearer authorization metadata

#### Scenario: Resolve a live service access token

- **WHEN** an authorized storage request requires authentication
- **THEN** the gRPC client SHALL acquire the current token from `org.rdk.AuthService`
- **AND** it SHALL include the token as bearer authorization metadata

#### Scenario: Attach device identity

- **WHEN** the system builds a secure-storage request
- **THEN** it SHALL read the partner ID from `/opt/www/authService/partnerId3.dat`
- **AND** it SHALL read the account ID from `/opt/www/authService/said.dat`
- **AND** it SHALL read the device ID from `/opt/www/authService/xdeviceid.dat`

#### Scenario: Apply request and idle deadlines

- **WHEN** a secure-storage RPC is issued
- **THEN** it SHALL have a 3000 ms RPC deadline
- **AND** the gRPC channel SHALL use a 30000 ms idle timeout

### Requirement: Notifications

The system SHALL notify registered storage listeners when a value is updated successfully.

#### Scenario: Register and unregister listeners

- **WHEN** a listener registers or unregisters with `IStore2`
- **THEN** the system SHALL track the listener in a synchronized listener collection
- **AND** it SHALL add and release listener references according to registration lifecycle

#### Scenario: Dispatch a value-change event

- **WHEN** `SetValue` succeeds
- **THEN** the system SHALL submit an asynchronous worker-pool dispatch
- **AND** the dispatch SHALL emit scope, namespace, key, and value to every registered listener
- **AND** the JSON-RPC surface SHALL emit the corresponding `valueChanged` event

### Requirement: gRPC error mapping

The system SHALL translate secure-storage failures into Thunder error codes without discarding diagnostics.

#### Scenario: Map invalid input

- **WHEN** a get, set, or delete-key request receives gRPC `INVALID_ARGUMENT`
- **THEN** the system SHALL return `ERROR_INVALID_INPUT_LENGTH`
- **AND** it SHALL log the gRPC function, status code, message, and details

#### Scenario: Map a missing key

- **WHEN** a get request receives gRPC `NOT_FOUND` or a successful response with no value
- **THEN** the system SHALL return `ERROR_UNKNOWN_KEY`

#### Scenario: Map other backend failures

- **WHEN** a storage RPC fails with a status other than invalid argument or not found
- **THEN** the system SHALL return `ERROR_GENERAL`
- **AND** it SHALL log backend diagnostic information

## Architecture / Design

- Architectural diagram:

```text
+-------------------+       JSON-RPC / IStore2
| Thunder CloudStore|<--------------------------------
+---------+---------+
          |
          | IConfiguration / IStore2
          v
+-----------------------+
| CloudStoreImplementation|
+-----------+-----------+
            | IStore2
            v
+-----------------------+
| gRPC Store2 gateway   |
+-----------+-----------+
            | TLS or insecure gRPC
            v
+-----------------------+
| SecureStorageService  |
+-----------------------+
```

- The main plugin implements `PluginHost::IPlugin` and `PluginHost::JSONRPC`.
- The plugin creates `CloudStoreImplementation` in its own process or as configured through the Thunder root configuration.
- `CloudStoreImplementation` implements `Exchange::IStore2` and `Exchange::IConfiguration`.
- The gRPC Store2 client implements `Exchange::IStore2` and `Exchange::IConfiguration`.
- Notifications travel from the gRPC Store2 client through a Thunder worker-pool dispatch to registered `IStore2` listeners and the JSON-RPC event sink.
- The secure-storage proto defines `GetValue`, `UpdateValue`, `DeleteValue`, and `DeleteAllValues` operations.
- Traceability:
  - `plugin/CloudStore.cpp` implements plugin lifecycle and JSON-RPC registration.
  - `plugin/CloudStoreImplementation.cpp` implements the intermediate module.
  - `plugin/grpc/Store2.h` implements the secure-storage gateway.

## External Interfaces

- Thunder call sign: `org.rdk.CloudStore`
- JSON-RPC methods: `getValue`, `setValue`, `deleteKey`, and `deleteNamespace`
- JSON-RPC event: `valueChanged`
- C++ interfaces: `Exchange::IStore2` and `Exchange::IConfiguration`
- Authentication dependency: `org.rdk.AuthService` using `Exchange::IAuthService`
- gRPC service: `distp.gateway.secure_storage.v1.SecureStorageService`
- Configuration: `uri`, optional `mode`, and optional `startuporder`
- Optional RFC override: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.CloudStore.Uri`
- Identity files: `/opt/www/authService/partnerId3.dat`, `/opt/www/authService/said.dat`, and `/opt/www/authService/xdeviceid.dat`

### Interface inputs and outputs

| Interface method | Inputs | Output |
|---|---|---|
| `SetValue` | `ScopeType scope`, `string ns`, `string key`, `string value`, `uint32_t ttl` | Thunder `uint32_t` result |
| `GetValue` | `ScopeType scope`, `string ns`, `string key` | `string value`, `uint32_t ttl`, Thunder `uint32_t` result |
| `DeleteKey` | `ScopeType scope`, `string ns`, `string key` | Thunder `uint32_t` result |
| `DeleteNamespace` | `ScopeType scope`, `string ns` | Thunder `uint32_t` result |

### Usage example

```cpp
uint32_t result = store->SetValue(
    Exchange::IStore2::ScopeType::ACCOUNT,
    "com.example.app",
    "userPreference",
    "darkMode",
    86400);
```

## Performance

- Secure-storage RPC operations SHALL use a 3000 ms client deadline.
- The gRPC channel SHALL use a 30000 ms client idle timeout.
- Successful value updates SHALL be delivered asynchronously through the Thunder worker pool so notification dispatch does not execute directly in the RPC update path.
- Performance test coverage SHALL include TTL get/set, expiration-time calculation, missing values, and gRPC error responses.
- The target SHALL be RPC completion within 3000 ms and channel idle timeout at 30000 ms; pass/fail results SHALL be tracked by the test runner.

## Security

- Remote gRPC endpoints SHALL use TLS/SSL credentials.
- Localhost and `0.0.0.0` development endpoints SHALL use insecure gRPC credentials.
- Remote storage requests SHALL carry bearer authorization metadata.
- Live bearer tokens SHALL be obtained from `org.rdk.AuthService` when available.
- Partner, account, and device identities SHALL be attached to secure-storage requests.
- The plugin SHALL release authentication and implementation interface references after use.

Threat model: unauthorized remote access, bearer-token disclosure, identity substitution, unsafe endpoint selection, stale implementation interfaces, and remote-process failure.

Mitigations: TLS for remote endpoints, bearer authorization metadata, live AuthService tokens, identity-file reads per request, localhost-only insecure transport, and remote-connection failure deactivation.

Validation: run L0 mock tests and gRPC stub tests for invalid input, missing values, authentication payloads, and secure endpoint behavior. Security test results SHALL pass before release.

## Versioning & Compatibility

- The CloudStore Thunder plugin is registered as version 1.0.1.
- The CloudStore implementation service is registered as version 1.0.
- Account and device storage scopes SHALL remain compatible with `IStore2::ScopeType::ACCOUNT` and `IStore2::ScopeType::DEVICE`.
- TTL SHALL be represented as seconds in the public `IStore2` API and as a protobuf duration in gRPC requests.
- The plugin SHALL preserve existing JSON-RPC method names and generated `IStore2` signatures for backward compatibility.
- Breaking interface changes require a major-version increment and a migration or compatibility implementation.
- Migration/upgrade path: deployments SHALL read the existing URI configuration or RFC override, retain current identity files, and replace only the implementation locator while CloudStore call signs and JSON-RPC method names remain unchanged.

## Conformance Testing & Validation

- Plugin L0 tests SHALL cover JSON-RPC get, set, delete-key, and delete-namespace account-scope routing.
- gRPC L0 tests SHALL cover TTL get/set, expiration timestamps, missing values, invalid arguments, not-found keys, key deletion, namespace deletion, and Thunder error mapping.
- gRPC L2/stub tests SHALL cover secure-storage validation behavior and TTL and unknown-key cases against the live service contract.
- A strict OpenSpec validation SHALL pass for this spec.
- Run conformance tests with the repository test suites and inspect failures through the test runner report.
- Validation result target: all applicable CloudStore L0/L2 conformance tests SHALL pass, and strict OpenSpec validation SHALL report no errors.

## Covered Code

- plugin/CloudStore.cpp:
    - CloudStore::Initialize
    - CloudStore::Deinitialize
    - CloudStore::Information
- plugin/CloudStore.h:
    - CloudStore::Initialize
    - CloudStore::Deinitialize
    - CloudStore::Information
    - CloudStore::CloudStore
    - CloudStore::~CloudStore
    - CloudStore::Config::Config
    - CloudStore::Store2Notification::Store2Notification
    - CloudStore::~Store2Notification
    - CloudStore::Store2Notification::ValueChanged
    - CloudStore::RemoteConnectionNotification::RemoteConnectionNotification
    - CloudStore::~RemoteConnectionNotification
    - CloudStore::RemoteConnectionNotification::Activated
    - CloudStore::RemoteConnectionNotification::Deactivated
- plugin/CloudStoreImplementation.cpp:
    - CloudStoreImplementation::CloudStoreImplementation
    - CloudStoreImplementation::~CloudStoreImplementation
    - CloudStoreImplementation::Configure
- plugin/CloudStoreImplementation.h:
    - CloudStoreImplementation::Configure
    - CloudStoreImplementation::Register
    - CloudStoreImplementation::Unregister
    - CloudStoreImplementation::SetValue
    - CloudStoreImplementation::GetValue
    - CloudStoreImplementation::DeleteKey
    - CloudStoreImplementation::DeleteNamespace
- plugin/grpc/Store2.h:
    - Grpc::Store2::Job::Job
    - Grpc::Store2::Job::~Job
    - Grpc::Store2::Job::Dispatch
    - Grpc::Store2::Store2
    - Grpc::Store2::~Store2
    - Grpc::Store2::SafeGetEnv
    - Grpc::Store2::Open
    - Grpc::Store2::IsTimeSynced
    - Grpc::Store2::GetToken
    - Grpc::Store2::GetPartnerId
    - Grpc::Store2::GetAccountId
    - Grpc::Store2::GetDeviceId
    - Grpc::Store2::Register
    - Grpc::Store2::Unregister
    - Grpc::Store2::SetValue
    - Grpc::Store2::GetValue
    - Grpc::Store2::DeleteKey
    - Grpc::Store2::DeleteNamespace
    - Grpc::Store2::Configure
    - Grpc::Store2::OnValueChanged
    - Grpc::Store2::OnError
- plugin/grpc/secure_storage/secure_storage.proto:
    - SecureStorageService.GetValue
    - SecureStorageService.UpdateValue
    - SecureStorageService.DeleteValue
    - SecureStorageService.DeleteAllValues
- plugin/l0test/CloudStoreTest.cpp:
    - ACloudStore.GetsValueInAccountScopeViaJsonRpc
    - ACloudStore.SetsValueInAccountScopeViaJsonRpc
    - ACloudStore.DeletesKeyInAccountScopeViaJsonRpc
    - ACloudStore.DeletesNamespaceInAccountScopeViaJsonRpc
- plugin/grpc/l0test/Store2Test.cpp:
    - AStore2
- plugin/grpc/l2test/StubTest.cpp:
    - AStub
    - ADevStub

---

## Open Queries

- The `CloudStoreImplementation` currently delegates set, get, delete-key, and delete-namespace calls with `ScopeType::ACCOUNT`, regardless of the caller-provided scope. Confirm whether device scope is intentionally unsupported by this implementation or whether it should be preserved.
- Confirm whether the 3000 ms RPC deadline and 30000 ms idle timeout are product requirements or implementation defaults that may vary by deployment.
- Confirm whether RFC and static URI configuration precedence is fully specified for deployments that use both.
- Confirm whether account and namespace data should be deleted across all devices by `DeleteAllValues` in every deployment configuration.

## References

- [ARCHITECTURE.md](/home/balaji/Dec22-openspec/entservices-cloudstore/ARCHITECTURE.md)
- [PRODUCT.md](/home/balaji/Dec22-openspec/entservices-cloudstore/PRODUCT.md)
- [plugin/CloudStore.cpp](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/CloudStore.cpp)
- [plugin/CloudStoreImplementation.h](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/CloudStoreImplementation.h)
- [plugin/grpc/Store2.h](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/grpc/Store2.h)
- [plugin/grpc/secure_storage/secure_storage.proto](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/grpc/secure_storage/secure_storage.proto)
- [plugin/CloudStore.config](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/CloudStore.config)
- [plugin/CloudStore.conf.in](/home/balaji/Dec22-openspec/entservices-cloudstore/plugin/CloudStore.conf.in)

## Change History

- 2026-12-22 - openspec-templater - Restructured to match spec template.
- 2026-12-22 - openspec-coverage - Expanded covered-code traceability and architecture, interface, security, performance, compatibility, and conformance detail.
