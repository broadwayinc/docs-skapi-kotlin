# Realtime

See [Connecting to Realtime](/realtime/connecting) and [Groups and Messages](/realtime/groups). Every method that talks to the server is a `suspend` function and throws [`SkapiException`](/introduction/errors).

## connectRealtime

::: code-group

```kotlin [Kotlin]
suspend fun connectRealtime(callback: (JsonObject) -> Unit): Unit
```

```java [Java]
CompletableFuture<Void> connectRealtime(Consumer<Map<String, Object>> callback)  // completes with null once open
```

:::

Opens the realtime connection and returns once it is open. `callback(event)` runs on a background thread for every event; see [Events](/realtime/connecting#events). `"message"` and `"private"` events carry `sender_type` (`"owner"`, `"admin"` or `"user"`), set by the server from the sender's login; see [Trusting the Sender](/realtime/trust). On Android, post to the main thread before touching views. Called again while connected, it only swaps the callback (a connection the [request status push](/api-reference/api-bridge#onrequeststatus) opened becomes yours, and is no longer closed for you). The connection reopens on its own after a drop.

The server's request status changes (`"#code": "CSR_STATUS"`, sent to every connection of the user) never reach `callback`; listen to them with [onRequestStatus](/api-reference/api-bridge#onrequeststatus).

### Errors

| code | message |
|---|---|
| `INVALID_REQUEST` | `No access.` (not signed in) |
| `INVALID_REQUEST` | `WebSocket closed before it opened.` |

When opening fails, the callback also gets an `"error"` event: `Skapi: WebSocket connection failed.`

## closeRealtime

::: code-group

```kotlin [Kotlin]
suspend fun closeRealtime(): Unit
```

```java [Java]
CompletableFuture<Void> closeRealtime()  // completes with null
```

:::

Closes the connection. The callback gets `"close"`; the group gets `USER_DISCONNECTED` and `USER_LEFT`. Does nothing when no connection is open.

## onForeground, onNetworkAvailable and close

See [onForeground](/api-reference/connection#onforeground), [onNetworkAvailable](/api-reference/connection#onnetworkavailable) and [close](/api-reference/connection#close) on the Connection page: they also check and reconnect the realtime connection when the app returns, and close it.

## joinRealtime

::: code-group

```kotlin [Kotlin]
suspend fun joinRealtime(group: String?): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> joinRealtime(String group)
```

:::

Joins a group, leaving the current one. `null` (or `""`) leaves the group.

```json
{"type": "success", "message": "Joined realtime message group: \"lobby\"."}
{"type": "success", "message": "Left realtime message group."}
```

### Errors

| code | message |
|---|---|
| `INVALID_REQUEST` | `No realtime connection. Execute connectRealtime() before this method.` |

## postRealtime

::: code-group

```kotlin [Kotlin]
suspend fun postRealtime(message: JsonElement, recipient: String, notification: JsonObject? = null): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> postRealtime(Object message, String recipient, Map<String, ?> notification)  // notification can be left out
```

:::

Sends any JSON value to a user (`recipient` is a user ID) or to the group you joined (`recipient` is its name). Returns `{"type": "success", "message": "Message sent."}`.

`notification`: `{"title": <string>, "body": <string>, "config"?: {"always": <boolean>}}`, a web push for recipients in a browser. See [Notifications](/realtime/groups#notifications).

The return value means the message left this app. The server then checks the project's [send limits](/realtime/limits); a refusal reaches the `connectRealtime` callback as `{"type": "error", "message": ...}`, with one of:

| message | what happens |
|---|---|
| `Limit reached: a user can send N realtime messages a minute.` | The message is not delivered. |
| `This project does not allow users to send realtime messages.` | The message is not delivered. |
| `Limit reached: a user can send N notifications a minute. The notification was not sent.` | The message is delivered, without its notification. |
| `This project does not allow users to send notifications. The notification was not sent.` | The message is delivered, without its notification. |

### Errors

| code | message |
|---|---|
| `INVALID_REQUEST` | `No realtime connection. Execute connectRealtime() before this method.` |
| `INVALID_REQUEST` | `No recipient.` |
| `INVALID_REQUEST` | `User has not joined to the recipient group. Run joinRealtime("<group>")` |
| `INVALID_REQUEST` | `Realtime connection is not open. Try reconnecting with connectRealtime().` (the connection is down) |
| `INVALID_PARAMETER` | `Message is <n> bytes; a realtime message can be at most 32768 bytes including its headers.` |
| `INVALID_PARAMETER` | `Key "title" is required.` / `"title" should be type: <string>.` / `"config.always" should be type: <boolean>.` |
| `INVALID_PARAMETER` | `Notification size exceeds 3kb.` |

## getRealtimeGroups

::: code-group

```kotlin [Kotlin]
suspend fun getRealtimeGroups(params: JsonObject? = null, fetchOptions: FetchOptions? = null): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> getRealtimeGroups(Map<String, ?> params, FetchOptions fetchOptions)  // params and fetchOptions can be left out
```

:::

Groups that have members now: `{"list": [{"group", "number_of_users"}], ...}`. Left out, `params` lists every group.

| key | |
|---|---|
| `searchFor` | `"group"` (default) or `"number_of_users"` |
| `value` | a string for `"group"`, a number for `"number_of_users"` |
| `condition` | `">"`, `">="`, `"="`, `"<"`, `"<="`, `"!="` (or `gt`, `gte`, `eq`, `lt`, `lte`, `ne`) |
| `range` | an upper bound of the same type as `value`; replaces `condition` |

`fetchOptions`: see [Paging](/database/fetch#paging).

### Errors

| code | message |
|---|---|
| `INVALID_PARAMETER` | `"<value>" is invalid in "searchFor". allowed types or values are: "group", "number_of_users".` |
| `INVALID_PARAMETER` | `"<value>" is invalid in "condition". allowed types or values are: ...` |
| `INVALID_PARAMETER` | `"value" must be a number.` / `"value" must be a string.` / `"range" must be a number.` / `"range" must be a string.` |

## getRealtimeUsers

::: code-group

```kotlin [Kotlin]
suspend fun getRealtimeUsers(params: JsonObject? = null, fetchOptions: FetchOptions? = null): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> getRealtimeUsers(Map<String, ?> params, FetchOptions fetchOptions)  // params and fetchOptions can be left out
```

:::

Connections in a group: `{"list": [{"user_id", "cid"}], ...}`.

| key | |
|---|---|
| `group` | the group; left out, the one you joined |
| `user_id` | only this user's connections |

### Errors

| code | message |
|---|---|
| `INVALID_PARAMETER` | `No group has been joined. Otherwise "group" is required.` |
| `INVALID_PARAMETER` | `"<value>" is invalid in "group". allowed type or value is: Type<string>.` |
| `INVALID_PARAMETER` | `User ID in "user_id" is empty.` / `User ID in "user_id" is invalid.` |
