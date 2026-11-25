# SSE vs WebSocket vs Polling

> A practical guide to understanding three approaches for real-time
> communication between a frontend and backend.

## 1. The core problem: how does the frontend get fresh data?

Imagine a dashboard where a new order, notification, or AI response can
arrive at any moment. The frontend needs a way to receive that update.

There are three common approaches:

-   **Polling:** The client repeatedly asks the server whether anything
    changed.
-   **SSE (Server-Sent Events):** The client opens an HTTP connection
    and the server pushes events to it.
-   **WebSocket:** The client and server establish a persistent, two-way
    communication channel.

------------------------------------------------------------------------

## 2. Polling

### What is Polling?

Polling is a technique in which the frontend sends an HTTP request to
the backend at a fixed interval to check whether new data is available.

For example, the frontend can call `/api/notifications` every five
seconds.

### Mermaid sequence diagram

``` mermaid
sequenceDiagram
    autonumber
    participant B as Browser / Frontend
    participant S as Server / Backend

    loop Every 5 seconds
        B->>S: GET /api/notifications
        S-->>B: Current notifications (or no changes)
    end
```

### How it works

1.  The frontend sends an HTTP request.
2.  The backend checks for new data.
3.  The backend returns the current result.
4.  The frontend waits for the configured interval.
5.  The process repeats, even if nothing has changed.

### Example

``` javascript
// React example: basic polling
useEffect(() => {
  const fetchNotifications = async () => {
    const response = await fetch("/api/notifications");
    const data = await response.json();
    setNotifications(data);
  };

  fetchNotifications();

  const intervalId = setInterval(fetchNotifications, 5000);

  return () => clearInterval(intervalId);
}, []);
```

### Advantages

-   Easy to understand and implement.
-   Uses ordinary HTTP requests.
-   Works with most existing backend infrastructure.
-   Useful when updates do not need to appear instantly.

### Disadvantages

-   Sends requests even when there is no new data.
-   Updates may be delayed until the next polling interval.
-   Frequent polling can increase server load and network traffic.

### When should you use it?

Use polling when: - Updates can be delayed by a few seconds. - The
feature is simple and does not need a persistent connection. - You want
the simplest implementation.

Examples: periodically refreshing analytics, checking a background job's
status, or refreshing a dashboard.

------------------------------------------------------------------------

## 3. SSE (Server-Sent Events)

### What is SSE?

SSE is a browser technology that lets a server continuously send events
to a client over a long-lived HTTP connection.

The browser starts the connection using `EventSource`. The server keeps
the response open and sends an event whenever new information is
available.

SSE is **one-way**: data flows from the server to the browser. If the
browser needs to send data to the server, it uses a separate HTTP
request (such as `fetch`).

### Mermaid sequence diagram

``` mermaid
sequenceDiagram
    autonumber
    participant B as Browser / Frontend
    participant S as Server / Backend

    B->>S: GET /events (EventSource)
    Note over B,S: HTTP response remains open
    S-->>B: Content-Type: text/event-stream
    S-->>B: event: notification, data: New order
    S-->>B: event: status, data: Processing
    S-->>B: event: status, data: Completed
    Note over B,S: Connection stays open for future events
```

### How it works

1.  The browser opens an HTTP connection to an SSE endpoint.
2.  The server responds with `Content-Type: text/event-stream`.
3.  The response remains open instead of ending after one payload.
4.  Whenever an event occurs, the server writes it to the response
    stream.
5.  The browser receives the event and can update the UI.
6.  The browser's `EventSource` normally attempts to reconnect if the
    connection drops.

### Basic event format

An SSE message is text. A simple event looks like this:

``` text
event: notification
data: {"message":"New order received"}
```

The blank line after an event marks the end of that event. A server can
also send a simple `data:` field without a custom event name.

### Backend example (Node.js + Express)

``` javascript
app.get("/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  // Send an initial event
  res.write(`event: connected\ndata: ${JSON.stringify({
    message: "SSE connection established"
  })}\n\n`);

  const intervalId = setInterval(() => {
    res.write(`data: ${JSON.stringify({
      message: "Server update",
      timestamp: new Date().toISOString()
    })}\n\n`);
  }, 3000);

  req.on("close", () => {
    clearInterval(intervalId);
  });
});
```

This is a learning example that sends a demo event every three seconds.
In a real application, send events when actual application data changes,
rather than creating an unnecessary timer.

### Frontend example (React)

``` javascript
useEffect(() => {
  const eventSource = new EventSource("/events");

  eventSource.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log("Received:", data);
  };

  eventSource.addEventListener("connected", (event) => {
    console.log("Connection:", JSON.parse(event.data));
  });

  eventSource.onerror = (error) => {
    console.error("SSE connection error:", error);
  };

  return () => {
    eventSource.close();
  };
}, []);
```

### Advantages

-   Server can push updates as soon as they are available.
-   Uses HTTP and is relatively straightforward to implement.
-   Browser `EventSource` supports automatic reconnection.
-   Good fit for server-to-client streams, including text/token
    streaming.

### Disadvantages

-   The event stream is one-way: server to client.
-   Native browser `EventSource` does not provide a general way to set
    arbitrary request headers.
-   Connection limits and proxy buffering/timeouts need consideration,
    especially with HTTP/1.1 and production infrastructure.
-   It is not designed for frequent two-way interactive messaging.

### When should you use it?

Use SSE when: - The server mostly needs to push updates to the
browser. - The browser does not need to send frequent messages over the
same connection. - You need live notifications, progress updates, logs,
or streamed AI output.

Examples: live order status, admin notifications, background-task
progress, server logs, and AI-generated text streaming.

------------------------------------------------------------------------

## 4. WebSocket

### What is WebSocket?

WebSocket is a communication protocol that establishes a persistent,
full-duplex connection between a client and a server.

**Full-duplex** means both sides can send messages independently over
the same connection. The client does not need to make a new HTTP request
for every message.

A WebSocket connection commonly starts with an HTTP handshake and then
upgrades to the WebSocket protocol.

### Mermaid sequence diagram

``` mermaid
sequenceDiagram
    autonumber
    participant B as Browser / Frontend
    participant S as Server / Backend

    B->>S: WebSocket handshake request
    S-->>B: 101 Switching Protocols
    Note over B,S: Persistent, full-duplex connection

    B->>S: Client message
    S-->>B: Server response

    S-->>B: New notification
    B->>S: Acknowledgement

    Note over B,S: Either side can send messages at any time
```

### How it works

1.  The browser requests a WebSocket connection.
2.  The server accepts the handshake and switches protocols.
3.  A persistent connection is established.
4.  The client can send messages to the server at any time.
5.  The server can also send messages to the client at any time.
6.  The connection stays open until one side closes it or the network
    fails.

### Backend example (Node.js + `ws`)

Install:

``` bash
npm install ws
```

Server:

``` javascript
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (socket) => {
  console.log("Client connected");

  socket.on("message", (message) => {
    console.log("Client says:", message.toString());

    socket.send(JSON.stringify({
      type: "reply",
      message: "Message received by server"
    }));
  });

  socket.on("close", () => {
    console.log("Client disconnected");
  });
});
```

### Frontend example

``` javascript
useEffect(() => {
  const socket = new WebSocket("ws://localhost:8080");

  socket.onopen = () => {
    socket.send("Hello from browser");
  };

  socket.onmessage = (event) => {
    console.log("Server says:", event.data);
  };

  socket.onerror = (error) => {
    console.error("WebSocket error:", error);
  };

  return () => {
    socket.close();
  };
}, []);
```

### Advantages

-   Two-way communication over one connection.
-   Low-latency message exchange after the connection is established.
-   Suitable for interactive, frequently changing data.
-   Supports a wide range of real-time application patterns.

### Disadvantages

-   More connection lifecycle management than ordinary HTTP.
-   Production systems need to handle reconnection, heartbeats,
    authentication, and stale connections.
-   Scaling across multiple server instances may require shared
    messaging infrastructure or a pub/sub system.
-   Some proxies, firewalls, or hosting environments need WebSocket
    support configured correctly.

### When should you use it?

Use WebSocket when: - Both client and server need to send messages
frequently. - The application is interactive and real-time. - A single
persistent, two-way channel is useful.

Examples: chat applications, multiplayer games, collaborative editors,
live trading interfaces, and real-time collaboration tools.

------------------------------------------------------------------------

## 5. Quick comparison

  -------------------------------------------------------------------------
  Feature           Polling            SSE                WebSocket
  ----------------- ------------------ ------------------ -----------------
  Communication     Repeated           One-way server to  Two-way,
  model             request-response   client             full-duplex

  Connection        Separate requests  Long-lived HTTP    Persistent
                                       response           WebSocket

  Server pushes     No                 Yes                Yes
  without a new                                           
  client request                                          

  Client sends data HTTP request       Separate HTTP      Same connection
                                       request            

  Browser API       `fetch` / timers   `EventSource`      `WebSocket`

  Reconnection      Your code / next   Built-in           Usually your code
                    poll               `EventSource`      or a library
                                       behavior           

  Complexity        Low                Low to medium      Medium to high

  Best fit          Periodic refresh   Server-to-client   Interactive
                                       updates            two-way updates
  -------------------------------------------------------------------------

## 6. One real-world example: an online store

Imagine an online store with an order-tracking dashboard.

### Polling

The dashboard asks the server every five seconds:

"Has the order status changed?"

### SSE

The dashboard opens an event stream. When the order changes from
`PLACED` to `SHIPPED`, the server pushes that update to the browser.

### WebSocket

The customer and server exchange messages over one persistent
connection. This is useful if the feature also needs frequent
client-to-server messages, such as live support chat.

------------------------------------------------------------------------

## 7. Which one should you choose?

Use this simple decision flow:

``` mermaid
flowchart TD
    A[Need fresh data in the frontend?] --> B{How does data need to flow?}
    B -->|Only periodic checks are needed| C[Polling]
    B -->|Mostly server to client| D{Need a simple HTTP event stream?}
    D -->|Yes| E[SSE]
    D -->|No / special transport needs| F[Evaluate another approach]
    B -->|Frequent two-way communication| G[WebSocket]
```

A practical rule:

-   Choose **Polling** for simple periodic checks.
-   Choose **SSE** for one-way server updates.
-   Choose **WebSocket** for interactive two-way communication.

Do not choose a technology just because it sounds more advanced. Choose
the simplest approach that satisfies the product's communication
requirements.

------------------------------------------------------------------------

## 8. Important production considerations

Regardless of the approach:

-   **Authentication:** Protect endpoints and connections. Do not expose
    private events to unauthorized users.
-   **Authorization:** Verify that a user is allowed to receive the
    specific order, account, or workspace updates.
-   **Reconnection:** Decide how the client recovers after a network
    interruption.
-   **Duplicate events:** Design event handling so that receiving an
    event more than once does not corrupt application state.
-   **Scaling:** If multiple backend instances are running, make sure an
    event created on one instance can reach clients connected to another
    instance when required.
-   **Cleanup:** Close connections and clear listeners/timers when
    clients disconnect.
-   **Backpressure:** Consider what happens if events are produced
    faster than a client can consume them.

### SSE-specific notes

-   SSE uses `text/event-stream` and messages are separated by a blank
    line.
-   The server can send an `id:` field; `EventSource` can use the last
    event ID when reconnecting.
-   Native `EventSource` supports credentials through its options, but
    does not expose arbitrary custom request headers.
-   Configure reverse proxies to avoid buffering the event stream where
    necessary.

### WebSocket-specific notes

-   Use `wss://` in production over TLS.
-   Validate the connection's origin where appropriate.
-   Authenticate and authorize messages, not just the initial
    connection.
-   Add heartbeat/ping-pong handling and a reconnection strategy where
    needed.

------------------------------------------------------------------------

## 9. Final mental model

Think of the three approaches this way:

-   **Polling:** "Server, anything new? Server, anything new? Server,
    anything new?"
-   **SSE:** "Server, keep this connection open and tell me when
    something happens."
-   **WebSocket:** "Let's keep a two-way communication line open so
    either of us can talk whenever needed."

That is the fundamental difference.
