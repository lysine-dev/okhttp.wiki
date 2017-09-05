Events allow you to capture metrics on your application’s HTTP calls. Use this to monitor the size and frequency of the HTTP calls your application makes, and the performance of these calls on the underlying network.

### EventListener

Subclass [EventListener](https://square.github.io/okhttp/3.x/okhttp/okhttp3/EventListener.html) and override methods for whichever events you are interested in. In a successful HTTP call with no redirects or retries the sequence of events is described by this flow.

![Events Diagram](https://raw.githubusercontent.com/wiki/square/okhttp/events@2x.png)

Notice that no connect events are fired if the call gets its connection from the pool.

### Events with Failures

When an operation fails, a failure method is called. This is `connectFailed()` for failures while building a connection to the server, and `callFailed()` when the HTTP call fails permanently.

![Events Diagram](https://raw.githubusercontent.com/wiki/square/okhttp/events_with_failures@2x.png)

### Events with Retries and Follow-Ups

OkHttp is resilient and can automatically recover from certain connectivity failures. In this case, the `connectFailed()` event is not terminal and not followed by `callFailed()`. Event listeners will receive multiple events for the same call when retries are attempted.

A single HTTP call may trigger follow-up calls to be made to handle authentication challenges, redirects, and HTTP-layer timeouts. In such cases multiple connections, requests, and responses may be attempted. Follow-ups are another reason a single call may trigger multiple events of the same type.

![Events Diagram](https://raw.githubusercontent.com/wiki/square/okhttp/events_with_failures_and_retries@2x.png)