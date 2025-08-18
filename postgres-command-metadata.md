# Proposal: Extending the PostgreSQL Protocol with Command Metadata

## Motivation

My background is in running/extending MySQL, and coming into Postgres ecosystem I was surprised to see no way to carry metadata from the server to client on query result. For the context, MySQL comes with support for [session state tracking](https://dev.mysql.com/doc/refman/8.0/en/session-state-tracking.html) which allowed us to carry all sorts of metadata back to the client as part of query response: CPU/IO time consumed by the query, tenant quotas, server utilization etc.

The benefit of having this included as part of the result set is that the the client could immediately act on that information, e.g. back off if the server utilization metadata on the result set if higher than a certain threshold.

Or in a multi-tenant system, the client application could inspect CPU/IO time incurred for a query, accumulate that in a time window in memcache, and serve HTTP 429 Too Many Requests if needed. All of this could be designed without having to build a separate system to poll the stats from DB server -- and without sending extra queries to server to ask for the health or stats.

Drawing inspiration from MySQL's session tracking capabilities, this proposal outlines a clean, backward-compatible extension to the PostgreSQL Frontend/Backend Protocol to deliver out-of-band command metadata.

## Guiding Principles

The proposed extension must adhere to the following principles:

1.  **Backward Compatibility:** Old clients must continue to work with new servers without any modification. New clients should work with old servers, just without the new feature.
2.  **Flexibility:** The mechanism must be generic. It should support arbitrary key-value metadata and not be tied to a specific use case (e.g., only server utilization).
3.  **Minimal Performance Impact:** The feature must have a negligible performance cost when not in use.

## 3. High-Level Overview

The solution involves a complete, end-to-end flow:

1.  **Client Opt-In:** A client signals its capability and desire to receive metadata during the connection startup sequence.
2.  **Server-Side Injection:** A new SQL-level function allows an application or tool to inject key-value metadata into the current transaction's context.
3.  **New Protocol Message:** A new, dedicated backend message is defined to carry the metadata to the client.
4.  **New Client-Side API:** The client library (`libpq`) provides new functions to parse and consume this metadata.

## Detailed Design

### Client Opt-In via Startup Message

To ensure backward compatibility, the feature is opt-in. A client enables metadata by including a special parameter in the `StartupMessage`.

*   **Parameter Name:** `_pq_.send_command_metadata`
*   **Parameter Value:** `'on'`

The `_pq_.` prefix is reserved for protocol extensions. If a server receives this parameter and does not understand it, it will report it back in the `NegotiateProtocolVersion` message, and the client will know the feature is unavailable. If the server supports it, it enables metadata reporting for the session.

### New Protocol Message (`CommandMetadata`)

We will define a new backend message, `CommandMetadata`, to carry the metadata. This message will be sent immediately before the `CommandComplete` message for a given command.

*   **Message Type Byte:** `'m'` (assuming 'm' is available)
*   **Message Format:**

| Field | Data Type | Description |
| :--- | :--- | :--- |
| Message Type | `Byte1('m')` | Identifies the message as `CommandMetadata`. |
| Length | `Int32` | Length of message contents in bytes, including self. |
| Field Count | `Int16` | The number of key-value metadata fields that follow. |
| Fields | `n*` | A series of key-value pairs. |

Each field in the `Fields` section consists of:

| Field | Data Type | Description |
| :--- | :--- | :--- |
| Key | `String` | The metadata key (null-terminated). |
| Value | `String` | The metadata value (null-terminated). |

This format is intentionally similar to the `ErrorResponse` and `NoticeResponse` messages, providing a flexible, forward-compatible structure.

**Note that I am keeping the assumption of `Value` always being a string.** The core philosophy of the PostgreSQL protocol has always favored simplicity and forward-compatibility. The minor overhead and inconvenience of string parsing seems to be a small price to pay for the immense flexibility and simplicity of a (String, String) key-value system. An alternative option would be to carry another `Type` field on the metadata payload.

### Server-Side Implementation

#### Metadata Injection

To demo this, a new SQL-level function can be introduced to allow applications to add metadata to the current command's context.

```sql
-- Adds or updates a metadata key for the current command.
pg_add_command_metadata(key TEXT, value TEXT)
```

The backend process would store this metadata in a transaction-scoped hash map.

#### Sending Logic

After a command is executed but before sending `CommandComplete`, the server will:
1.  Check if the client opted-in via the `_pq_.send_command_metadata` startup parameter.
2.  Check if the transaction's metadata map is non-empty.
3.  If both are true, it serializes the map into a `CommandMetadata` ('m') message and sends it to the client.
4.  The server then clears the metadata map to prepare for the next command.

### Client-Side API (`libpq`)

To make this feature accessible to developers, a new set of functions would be added to `libpq`. This API would be modeled after the existing `PGresult` interface for familiarity.

```c
/*
 * Checks if a CommandMetadata message was received for the last command
 * and is available to be read.
 */
int PQcommandMetadataIsAvailable(PGconn *conn);

/*
 * Returns a handle to the metadata structure from the last command.
 * The handle must be freed with PQclearMetadata().
 * Returns NULL if no metadata was received.
 */
PGmetadata *PQgetCommandMetadata(PGconn *conn);

/*
 * Returns the number of fields in the metadata object.
 */
int PQm_nfields(const PGmetadata *meta);

/*
 * Returns the key for the given field number.
 */
char *PQm_fname(const PGmetadata *meta, int field_num);

/*
 * Returns the value for the given field number.
 */
char *PQm_fvalue(const PGmetadata *meta, int field_num);

/*
 * Frees a PGmetadata object.
 */
void PQclearMetadata(PGmetadata *meta);
```

## Example Message Flow (Simple Query)

1.  **Client → Server:** `StartupMessage` (with `_pq_.send_command_metadata='on'`)
2.  **Server → Client:** `AuthenticationOk`, `ParameterStatus`..., `ReadyForQuery`
3.  **Client → Server:** `Query` (`PERFORM pg_add_command_metadata('buffer_pool_hits', '1'); SELECT * FROM tbl;`)
4.  **Server → Client:** `CommandComplete` (`PERFORM`)
5.  **Server → Client:** `RowDescription`
6.  **Server → Client:** `DataRow`
7.  **Server → Client:** `DataRow`
8.  **(NEW)** **Server → Client:** `CommandMetadata` (`'m'`), containing the `buffer_pool_hits` key and value.
9.  **Server → Client:** `CommandComplete` (`SELECT 2`)
10. **Server → Client:** `ReadyForQuery` (`'Z'`)

The client application would then use the new `PQgetCommandMetadata()` API to retrieve the trace ID.
