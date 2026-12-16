# Tickets

A ticket is an endpoint of your project that runs actions when it is called: post a record, change a user's access group, send an e-mail, call another API. Each call is a **consumption**. Tickets, their conditions and their actions are set up on skapi.com.

## Calling a ticket

[consumeTicket](/api-reference/tickets#consumeticket) calls a ticket with `data`:

::: code-group

```kotlin [Kotlin]
import com.skapi.Skapi
import com.skapi.SkapiException
import com.skapi.jsonOf

val skapi = Skapi("<Project ID>")

// anonymous GET: data becomes the query string
val coupon = skapi.consumeTicket("launch-coupon", "GET", jsonOf("code" to "LAUNCH24"))

// anonymous POST: data is the JSON body
skapi.consumeTicket("order-note", "POST", jsonOf("order" to "A-1001"))

// signed in: the consumer is the user
skapi.login("user@example.com", "password")
val unlocked = skapi.consumeTicket("unlock-guide", "POST", auth = true)
```

```java [Java]
import com.skapi.java.SkapiJava;
import com.skapi.java.SkapiJson;

SkapiJava skapi = new SkapiJava("<Project ID>");

// anonymous GET: data becomes the query string
Object coupon = skapi.consumeTicket("launch-coupon", "GET", SkapiJson.obj("code", "LAUNCH24")).get();

// anonymous POST: data is the JSON body
skapi.consumeTicket("order-note", "POST", SkapiJson.obj("order", "A-1001")).get();

// signed in: the consumer is the user
skapi.login("user@example.com", "password").get();
Object unlocked = skapi.consumeTicket("unlock-guide", "POST", null, true).get();
```

:::

The route depends on `method` and `auth`:

| call | route | consumer |
|---|---|---|
| `method = "GET"` | `GET /tg/<service_id>/<ticket_id>` | IP address and User-Agent |
| `method = "POST"` (default) | `POST /tp/<service_id>/<ticket_id>` | IP address and User-Agent |
| `auth = true` | `POST /tpa/<service_id>/<ticket_id>`, with the user's token | the signed-in user |

`<service_id>` is the project's Service ID, which the SDK reads out of the Project ID you gave it. The two are different values: a URL built with the Project ID fails (with it in the path, the answer is `INVALID_SERVICE`, `Invalid project ID.`). The dashboard shows a ticket's URLs in its **Endpoints** section.

A GET sends `data` as the query string (values that are not strings go in as compact JSON); a POST sends it as the JSON body. `auth = true` is POST only, and it is the only call that carries a user: a ticket's per-user limit, its user conditions and its record access condition see only this.

The request also carries `Accept`, `Content-Type: application/json`, the SDK's `Content-Meta` header and OkHttp's own `User-Agent` (`okhttp/<version>`), which is what a ticket's header conditions can read.

## The receipt

A successful consumption returns its receipt as a `JsonElement`:

```json
{
    "ticket_id": "unlock-guide",
    "consume_id": "UwdAhf6k3Qp",
    "user_id": "f2b6c9e1-...",
    "is_test": false,
    "timestamp": 1757721600000,
    "hash": "..."
}
```

- `consume_id`: base62 of the time in milliseconds, then 4 random characters.
- `user_id`: the user with `auth = true`, else `"<ip>(<user agent>)"`.
- `timestamp`: milliseconds, read from `consume_id`.

A ticket with a Respond action returns what that action composed instead, as it was sent. A ticket that limits how many runs go at once, with every slot taken, returns the receipt with `"queued": true` and `"position"` (1 = next); its actions run when its turn comes.

## When a consumption fails

A refused consumption throws a `SkapiException` whose `code` is the ticket's error code and whose `details` is the whole error body:

::: code-group

```kotlin [Kotlin]
try {
    skapi.consumeTicket("launch-coupon", "GET", jsonOf("code" to "WRONG"))
} catch (err: SkapiException) {
    val body = err.details?.jsonObject
    println(err.code)          // CONDITION_FAILED
    println(err.message)       // one sentence
    println(body?.get("stage"))   // "ticket", "condition" or "action"
    println(body?.get("detail"))  // {"field":"params","keys":["code"]}
    println(body?.get("action"))  // {"act":"req","path":"actions[2]"} on an action failure
}
```

```java [Java]
import com.skapi.SkapiException;
import java.util.concurrent.ExecutionException;

try {
    skapi.consumeTicket("launch-coupon", "GET", SkapiJson.obj("code", "WRONG")).get();
} catch (ExecutionException e) {
    SkapiException err = (SkapiException) e.getCause();
    Map<String, Object> body = (Map<String, Object>) SkapiJson.toJava(err.getDetails());
    System.out.println(err.getCode());     // CONDITION_FAILED
    System.out.println(err.getMessage());  // one sentence
    if (body != null) {
        System.out.println(body.get("stage"));                         // "ticket", "condition" or "action"
        System.out.println(SkapiJson.stringify(body.get("detail")));  // {"field":"params","keys":["code"]}
        System.out.println(SkapiJson.stringify(body.get("action")));  // {"act":"req","path":"actions[2]"} on an action failure
    }
}
```

:::

This is the same whether the ticket answered 400 or, with **Always answer 200** on, 200. Mistakes caught before sending (a bad `ticketId`, `auth = true` with GET) are plain `INVALID_PARAMETER` errors with no `details`.

| code | stage | when |
|---|---|---|
| `INVALID_SERVICE`, `SERVICE_DISABLED` | ticket | the project is not found or is switched off |
| `TICKET_NOT_FOUND`, `TICKET_DISABLED`, `TICKET_EXPIRED`, `TICKET_EXHAUSTED` | ticket | no such ticket, switched off, past its time to live, or no count left |
| `EVENT_ONLY` | ticket | the ticket runs on an event (a new record, a new user or an e-mail), not on a call |
| `USER_LIMIT_REACHED` | ticket | the per-user limit is used up |
| `ISSUER_CANNOT_CONSUME` | ticket | the caller is signed in as the project owner, who registered the ticket. A project user never gets this error |
| `AUTH_REQUIRED` | any | the ticket needs a user and the call has none (`auth = true` is missing), or the token is from another project |
| `METHOD_NOT_ALLOWED`, `CONDITION_FAILED` | condition | the request does not match the ticket's condition |
| `PATH_NOT_FOUND`, `PLACEHOLDER_MISSING` | action | an action read a value the request does not carry |
| `REQUEST_FAILED`, `ACTION_FAILED`, `ACTION_FORBIDDEN`, `TIMEOUT`, `QUOTA_EXCEEDED`, `ALREADY_RESPONDED` | action | an action could not be done |
| `INTERNAL_ERROR` | any | an unexpected failure |

There is no rollback: actions that ran before a failure stay done.

## Listing tickets

[getTickets](/api-reference/tickets#gettickets) lists the project's tickets for a signed-in user. Each row is the public part of a ticket:

::: code-group

```kotlin [Kotlin]
val tickets = skapi.getTickets()
// {"list":[{"ticket_id":"launch-coupon","description":"Launch coupon","count":87,"timestamp":1757721600000}, ...], ...}

val one = skapi.getTickets(jsonOf("ticket_id" to "launch-coupon"))
```

```java [Java]
Map<String, Object> tickets = skapi.getTickets().get();
// {"list":[{"ticket_id":"launch-coupon","description":"Launch coupon","count":87,"timestamp":1757721600000}, ...], ...}

Map<String, Object> one = skapi.getTickets(SkapiJson.obj("ticket_id", "launch-coupon")).get();
```

:::

`count` (consumptions left) and `time_to_live` (when it expires, in milliseconds) are there only when the ticket has them.

## Your own consumptions

[getConsumedTickets](/api-reference/tickets#getconsumedtickets) lists the signed-in user's consumptions, oldest first. Only calls made with `auth = true` belong to a user, so anonymous ones never appear. `ticket_id` narrows the list to tickets whose ID starts with it.

::: code-group

```kotlin [Kotlin]
import kotlinx.serialization.json.*

val consumed = skapi.getConsumedTickets(jsonOf("ticket_id" to "unlock-guide"))

for (r in consumed["list"]!!.jsonArray) {
    val row = r.jsonObject
    val log = Json.parseToJsonElement(row["description"]!!.jsonPrimitive.content).jsonObject
    val ok = log["outcome"]!!.jsonObject["ok"]
    println("${row["ticket_id"]} ${row["consume_id"]} ${row["timestamp"]} $ok")
}
```

```java [Java]
import java.util.List;
import java.util.Map;

Map<String, Object> consumed = skapi.getConsumedTickets(SkapiJson.obj("ticket_id", "unlock-guide")).get();

for (Object r : (List<Object>) consumed.get("list")) {
    Map<String, Object> row = (Map<String, Object>) r;
    Map<String, Object> log = (Map<String, Object>) SkapiJson.parse((String) row.get("description"));
    Object ok = ((Map<String, Object>) log.get("outcome")).get("ok");
    System.out.println(row.get("ticket_id") + " " + row.get("consume_id") + " " + row.get("timestamp") + " " + ok);
}
```

:::

| field | |
|---|---|
| `ticket_id`, `consume_id`, `timestamp` | as in the receipt |
| `user_id`, `reg` | your user ID |
| `is_test` | always `false` here: only dry runs are `true`, and they are anonymous |
| `description` | the consumption log as JSON text: the request as received (`data`, `method`, `headers`, `ip`, `user_agent`, `timestamp`) and its `outcome` (`ok`, `actions`, `error`, ...) |
| `hash` | proof string of the consumption |

Both listings page like [getRecords](/database/fetch#paging).
