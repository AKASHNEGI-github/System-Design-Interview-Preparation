# Rate Limiter — System Design Interview Notes

> **Goal:** Understand how a rate limiter works, why systems need it, which algorithms are available, and how to design one for a distributed backend.
>
> **Source:** [ByteByteGo — Design a Rate Limiter](https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter)  
> These notes explain the article in simpler language and add a few practical interview clarifications. No images are included.

---

## 1. What Is a Rate Limiter?

A **rate limiter** controls how many requests a user, client, IP address, or service can make during a specific amount of time.

For example:

- A user can create at most **5 posts per minute**.
- An IP address can create at most **10 accounts per day**.
- A user can make at most **100 API calls per hour**.

Suppose an API allows 5 requests per minute. If a client sends 8 requests during that time, the rate limiter allows requests within the limit and rejects the extra requests.

The HTTP status code normally used for this is **`429 Too Many Requests`**.

### Why Do We Need a Rate Limiter?

1. **Protect the server:** Stops one user, bot, or faulty client from sending too many requests and overloading the backend.
2. **Reduce the effect of DoS traffic:** Helps limit excessive requests, whether they are intentional or accidental. Rate limiting alone is not a complete DDoS solution.
3. **Control cost:** Some external APIs charge for every request. A rate limiter can prevent unnecessary calls and unexpected bills.
4. **Share resources fairly:** Prevents one client from using most of the available resources, leaving other users with slow or failed requests.

---

## 2. Requirements for a Rate Limiter

A system design question may expect the following requirements:

| Requirement | Meaning in simple language |
|---|---|
| Accurate limiting | Do not allow more requests than the configured rule permits, except where an approximate or soft limit is intentionally accepted. |
| Low latency | Checking the limit should add very little time to an API request. |
| Low memory usage | Do not store more request information than necessary. |
| Distributed support | Multiple API servers must be able to apply the same limit consistently. |
| Clear response | Tell the client when it has exceeded the limit and, when possible, when it can retry. |
| Fault tolerance | A problem in the rate limiter or its storage should not unexpectedly take down the whole application. |

### Questions to Clarify in an Interview

Before designing the system, ask:

- Should the limit be applied by **user ID, IP address, API key, device, endpoint**, or a combination?
- Is the limit the same for every endpoint, or should different endpoints have different limits?
- Must the limit be exact, or can it allow a small temporary overage?
- Should short bursts of requests be allowed?
- Is the application running on one server or multiple servers / data centres?
- What should happen when the rate limiter or Redis is unavailable?
- Should an excess request be rejected immediately or queued for later processing?

---

## 3. Where Should We Put the Rate Limiter?

There are two common places to implement it.

### A. On the Client Side

The client checks how many requests it is sending and tries to stay within the limit.

**Why this is not enough:** We cannot trust the client. A user can modify the application or send requests directly using a script or API tool, bypassing the client-side check.

Client-side limiting can improve user experience, but it should not be the main security or traffic-control mechanism.

### B. On the Server Side

The request reaches the backend, and the server checks the rate limit before processing the actual API operation.

This is more reliable because the backend controls whether the request is allowed.

### C. API Gateway or Middleware

A rate limiter can also be placed in an **API Gateway** or backend middleware.

An API Gateway is a component through which API traffic passes before reaching backend services. It may also handle authentication, routing, SSL termination, IP restrictions, and rate limiting.

A typical request path is:

```text
Client
  |
  v
API Gateway / Rate Limiter Middleware
  |
  +---- Limit exceeded ----> HTTP 429 response
  |
  +---- Within limit ------> API Server
```

**Which option should we choose?**

- Use gateway-level rate limiting when the application already has an API Gateway and common rules should apply to many services.
- Use application-level middleware when the rules need application-specific information or custom logic.
- A system can use both: a gateway for broad protection and application-level limits for business-specific rules.

---

## 4. Rate Limiting Algorithms

There are five commonly discussed algorithms:

1. Token Bucket
2. Leaky Bucket
3. Fixed Window Counter
4. Sliding Window Log
5. Sliding Window Counter

Each algorithm controls request traffic in a different way.

### 4.1 Token Bucket Algorithm

This is one of the most widely used rate-limiting algorithms.

Imagine a bucket that can hold tokens. A token is like permission to make one API request.

**How it works:**

1. The bucket has a fixed maximum capacity.
2. Tokens are added to the bucket at a fixed rate.
3. When a request arrives, the rate limiter checks whether a token is available.
4. If a token is available, it removes one token and allows the request.
5. If no token is available, the request is rejected or delayed, depending on the design.
6. If the bucket is already full, newly added tokens are discarded.

**Example:**

- Bucket capacity = 5 tokens.
- Refill rate = 2 tokens per second.
- Each request consumes 1 token.

If the bucket is full, the client can make 5 requests quickly. After those tokens are consumed, it can make more requests as new tokens are added at 2 per second.

This means the algorithm allows a short burst of requests, but controls the average request rate over time.

**Two important parameters:**

- **Bucket size:** Maximum number of tokens the bucket can store. It controls how large a burst can be.
- **Refill rate:** How many tokens are added per second (or another time unit). It controls the long-term request rate.

**Where are buckets maintained?**

It depends on the rule. A system may maintain:

- One bucket per user and endpoint.
- One bucket per IP address.
- One global bucket for the whole service.

**Advantages:**

- Easy to understand and implement.
- Uses relatively little memory.
- Allows short bursts when tokens have built up.

**Disadvantages:**

- Choosing the correct bucket size and refill rate may take some testing.
- If configured incorrectly, it may allow too large a burst or reject valid traffic too often.

**Remember:** Token Bucket = tokens are refilled over time; each accepted request spends a token.

### 4.2 Leaky Bucket Algorithm

Imagine a bucket with a small hole at the bottom. Water enters the bucket, but it leaves at a steady rate.

In rate limiting:

- Incoming requests are placed in a queue (a waiting line).
- The queue has a fixed maximum size.
- Requests are taken from the queue and processed at a fixed rate.
- If the queue is full, newly arriving requests are rejected.

**Example:**

- Queue capacity = 10 requests.
- Processing rate = 2 requests per second.

Even if 10 requests arrive at almost the same time, the system processes them at 2 requests per second. Requests wait in the queue instead of all reaching the backend together.

**Two important parameters:**

- **Bucket size / queue size:** Maximum number of waiting requests.
- **Outflow rate:** Number of requests processed per second (or another time unit).

**Advantages:**

- Uses limited memory because the queue has a fixed size.
- Produces a steady flow of requests to the backend.
- Useful when the system should process work at a predictable rate.

**Disadvantages:**

- Requests may have to wait in the queue, increasing response time.
- A sudden burst can fill the queue. New requests may be rejected even after the burst has passed if older requests are still waiting.
- Choosing the queue size and processing rate requires tuning.

**Remember:** Leaky Bucket = requests wait in a queue and leave at a fixed rate.

### 4.3 Fixed Window Counter Algorithm

This is one of the simplest algorithms.

The system divides time into fixed blocks, such as one-minute windows. It maintains a counter for each window.

**How it works:**

1. Divide time into fixed windows (for example, 10:00:00–10:00:59, then 10:01:00–10:01:59).
2. Start a counter for each window.
3. Every incoming request increases the counter.
4. If the counter is below the limit, allow the request.
5. Once the limit is reached, reject extra requests until the next window starts.
6. When the next window begins, its counter starts again.

**Example:**

Limit = 3 requests per minute.

- During the 10:00 minute, the first 3 requests are allowed.
- The 4th and later requests in that same minute are rejected.
- At 10:01, a new window starts and the counter resets.

**The main problem: traffic at the window boundary**

Suppose the limit is 5 requests per minute:

- A client sends 5 requests at 10:00:59.
- The next window begins at 10:01:00.
- The client immediately sends another 5 requests at 10:01:00.

Both groups are within their own fixed windows, so all 10 requests are accepted. But the client has made 10 requests in a very short period, even though the intended limit is 5 per minute.

This is called the **boundary burst problem**.

**Advantages:**

- Very easy to understand and implement.
- Memory efficient: usually only a counter and expiry time are needed for each key.
- Works well when fixed reset times are acceptable, such as a daily quota.

**Disadvantage:**

- Requests around the boundary between two windows can create a much larger short-term burst than expected.

**Remember:** Fixed Window = one counter for each fixed time block. It is simple, but has a boundary burst problem.

### 4.4 Sliding Window Log Algorithm

This algorithm addresses the boundary problem of the Fixed Window Counter.

Instead of only keeping a counter, it stores the timestamp (time) of each request.

A **sliding window** means we always look back from the current time. For example, at 10:01:30, a one-minute window covers 10:00:30 up to 10:01:30.

**How it works:**

1. Store the timestamp of each accepted request.
2. When a new request arrives, remove timestamps that are older than the current time window.
3. Count the timestamps that remain.
4. If the count is below the limit, store the new timestamp and allow the request.
5. Otherwise, reject the request.

A Redis Sorted Set is one possible way to store timestamps in order.

**Example:**

Limit = 2 requests per minute.

| Incoming request time | Timestamps still within the last minute | Decision |
|---|---|---|
| 10:00:01 | 10:00:01 | Allow |
| 10:00:30 | 10:00:01, 10:00:30 | Allow |
| 10:00:50 | 10:00:01, 10:00:30 | Reject (limit already reached) |
| 10:01:40 | Old timestamps 10:00:01 and 10:00:30 have expired; then 10:01:40 is added | Allow |

The important point is that the window moves with the current time. It does not reset at a round minute.

**Advantages:**

- Very accurate for a rolling time window.
- Avoids the fixed-window boundary burst problem.

**Disadvantages:**

- Requires storing individual request timestamps, so memory usage can be high.
- Removing old timestamps and counting the current window adds work.

**Implementation note:** A careful implementation normally records accepted requests. Some implementations may also record rejected attempts for abuse monitoring, but those records should not accidentally affect the accepted-request quota unless that is the intended policy.

**Remember:** Sliding Window Log = store request timestamps and count only those inside the latest time window.

### 4.5 Sliding Window Counter Algorithm

This is a combination of the Fixed Window Counter and Sliding Window Log.

It tries to get two benefits:

- Lower memory usage than storing every request timestamp.
- Smoother and more accurate limiting than a simple fixed window.

Instead of storing every timestamp, it stores the request count for the previous window and the current window.

It estimates how many requests belong to the latest rolling window by using the part of the previous window that overlaps with it.

**Formula:**

```text
Estimated requests in the rolling window =
    Current window request count
    + (Previous window request count × Previous window overlap percentage)
```

**Example:**

Assume:

- Limit = 7 requests per minute.
- Previous minute count = 5.
- Current minute count = 3.
- We are 30% into the current minute.
- Therefore, 70% of the previous minute overlaps with the latest rolling one-minute period.

Calculation:

```text
Estimated count = 3 + (5 × 0.70)
                = 3 + 3.5
                = 6.5
```

The example rounds this down to 6. Since 6 is below the limit of 7, the new request is allowed. After that request, the estimated usage reaches the limit.

> **Percentage clarification:** The overlap is 70%, so the multiplier is `0.70` (not `0.7%`).

**Why is it only an estimate?**

The algorithm does not know exactly when each request from the previous window arrived. It assumes those requests were spread evenly across that window. The real distribution may be different.

**Advantages:**

- Uses much less memory than storing every request timestamp.
- Reduces large traffic spikes around fixed-window boundaries.
- Often provides a useful balance between speed, memory, and accuracy.

**Disadvantage:**

- It is an approximation, not an exact count for every rolling window.
- It may allow or reject a small number of requests differently from an exact sliding log, depending on traffic patterns and rounding.

**Remember:** Sliding Window Counter = previous-window count plus current-window count, adjusted for how much of the previous window overlaps.

---

## 5. Compare the Five Algorithms

| Algorithm | What does it store? | Allows bursts? | Accuracy / main trade-off |
|---|---|---|---|
| Token Bucket | Available token count and refill information | Yes, up to the available tokens | Good balance; bucket size controls burst size. |
| Leaky Bucket | Queue of waiting requests | It can accept a burst into the queue, but processes at a steady rate | Smooth output; requests may wait or be rejected if the queue fills. |
| Fixed Window Counter | Counter for each fixed time window | Can allow a large burst at a window boundary | Very simple and memory efficient, but has the boundary problem. |
| Sliding Window Log | Timestamp for each request | No boundary-based extra burst beyond the configured rolling limit | Very accurate, but uses more memory. |
| Sliding Window Counter | Counts for the previous and current windows | Smooths boundary bursts | Memory efficient, but approximate. |

### Which Algorithm Should We Choose?

There is no single best algorithm for every system.

- **Token Bucket:** A good general choice when short bursts are acceptable, but the average rate must be controlled.
- **Leaky Bucket:** Useful when requests should reach a service at a steady rate and can wait in a queue.
- **Fixed Window:** Useful when simplicity and low memory usage matter and boundary bursts are acceptable.
- **Sliding Window Log:** Useful when the limit must be accurate over any rolling time period.
- **Sliding Window Counter:** Useful when a balance between memory use and accuracy is needed.

In an interview, explain the trade-off and connect your choice to the product requirement. Do not just say that one algorithm is always the best.

---

## 6. High-Level Architecture

A rate limiter needs to remember how much traffic a client has used. In a distributed backend, that information should not exist only inside one API server's local memory.

### Why Use Redis?

Redis is often used because:

- It stores data in memory, so reads and writes are fast.
- It supports atomic operations such as `INCR`.
- Keys can automatically expire after a specified time using `EXPIRE`.
- Multiple API servers can use the same Redis data.

A relational database is generally not suitable for every request-counter update on the hot path because it can add unnecessary database load and latency.

### Useful Redis Commands

| Command | What it does |
|---|---|
| `INCR key` | Increases the integer value stored at a key by 1. |
| `EXPIRE key seconds` | Deletes the key automatically after the specified number of seconds. |

For example:

```text
INCR rate_limit:user:42:posts
EXPIRE rate_limit:user:42:posts 60
```

This is only an illustration. In a real implementation, the increment, limit check, and expiry setup should be designed carefully and made atomic where necessary. For example, setting an expiry only on the first increment avoids repeatedly extending the window by accident.

### Basic Request Flow

1. A client sends an API request.
2. The request reaches rate-limiting middleware or the API Gateway.
3. The rate limiter identifies the rule that applies (for example, user 42 creating a post).
4. It reads or updates the corresponding state in Redis.
5. It checks whether the request is within the configured limit.
6. If allowed, the request continues to the API server.
7. If the limit has been exceeded, the request is rejected with HTTP `429`.

```text
                  +----------------+
                  |     Client     |
                  +-------+--------+
                          |
                          v
              +-----------------------+
              | Rate Limiter /        |
              | Middleware / Gateway  |
              +-----------+-----------+
                          |
                   Check/update state
                          |
                          v
                   +-------------+
                   |    Redis    |
                   +-------------+
                          |
                 Is request allowed?
                    /           \
                  Yes            No
                   |              |
                   v              v
             +-----------+   +----------------+
             | API Server|   | HTTP 429       |
             +-----------+   | Too Many       |
                             | Requests       |
                             +----------------+
```

---

## 7. Rate-Limiting Rules

The system should support different rules for different APIs and users.

Examples:

| Rule | Meaning |
|---|---|
| `user_id=42`, endpoint=`create_post`, 1 per second | User 42 can create at most one post per second. |
| `ip=203.0.113.10`, endpoint=`register`, 10 per day | That IP can make at most 10 registration attempts per day. |
| `api_key=abc`, endpoint=`search`, 100 per hour | That API key can make at most 100 search requests per hour. |
| `user_id=42`, endpoint=`send_marketing_message`, 5 per day | User 42 can send at most 5 marketing messages per day. |

Rules can be stored in configuration files or a configuration store. Background workers can load the rules and put a cached copy where the rate limiter can read them quickly.

A rule generally needs information such as:

- **Scope / identity:** User ID, IP, API key, device, or global service.
- **Endpoint or action:** Which API or operation the rule applies to.
- **Limit:** Maximum number of requests.
- **Time unit:** Second, minute, hour, day, etc.
- **Algorithm and settings:** For example, token bucket capacity and refill rate.

### Choosing the Rate-Limit Key

A key identifies whose usage is being counted. For example:

```text
rate_limit:{user_id}:{endpoint}
rate_limit:{ip_address}:{endpoint}
rate_limit:{api_key}:{endpoint}
```

The exact key depends on the rule. You may need more than one rule for the same request, such as a per-user limit and a global limit.

For an authenticated API, a user ID or API key is often more reliable than an IP address. Many users can share one public IP address, and an attacker may use multiple IP addresses. IP-based limits are still useful for anonymous traffic and broad protection.

---

## 8. What Happens When a User Exceeds the Limit?

The usual response is:

- HTTP status: **`429 Too Many Requests`**
- A clear message explaining that too many requests were sent.
- A retry time, where possible.

Example response:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
```

```json
{
  "success": false,
  "message": "Too many requests. Please try again later.",
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "details": {
      "retryAfterSeconds": 30
    }
  }
}
```

### Useful Rate-Limit Headers

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Maximum number of requests allowed in the time window. |
| `X-RateLimit-Remaining` | Number of requests remaining in the current window. |
| `Retry-After` or `X-RateLimit-Retry-After` | How many seconds the client should wait before retrying. |

Header names and conventions can vary between APIs. The important point is to give clients a clear retry instruction.

### Should We Queue Rejected Requests?

It depends on the type of work.

- For normal interactive APIs (such as fetching a profile), return `429` rather than keeping the HTTP request waiting in a queue.
- For background work that can safely happen later (such as processing certain order or report jobs), a message queue may be suitable.

Do not automatically queue every rate-limited request. Queues need their own capacity limits, retry rules, and protection against duplicate processing.

---

## 9. Detailed Architecture: Rules Cache and Redis Counters

A more complete design separates the configuration rules from the frequently updated counters.

### Components

1. **Rules / Configuration:** Stores rate-limit policies, such as 5 login attempts per minute.
2. **Workers:** Read rule changes and update the cache.
3. **Rules Cache:** Holds rules so middleware can read them quickly.
4. **Rate Limiter Middleware:** Checks each request against the matching rule.
5. **Redis:** Stores counters, timestamps, or token-bucket state, depending on the algorithm.
6. **API Servers:** Process requests that pass the limit.
7. **Message Queue (optional):** Holds selected work that can be processed later.

### Request Flow

1. Rules are stored in configuration and loaded into a cache by workers.
2. A client sends a request to the rate limiter middleware.
3. Middleware finds the matching rule in the rules cache.
4. It checks and updates the client's usage state in Redis.
5. If the request is allowed, it goes to the API server.
6. If the request is over the limit, middleware returns `429` or sends eligible background work to a queue, depending on the design.

Keeping rules in a cache avoids repeatedly reading configuration from disk or a database for every request.

---

## 10. Challenges in a Distributed Environment

A rate limiter is easier to build when there is only one server. In a real system, many API servers and rate-limiter instances may handle requests at the same time.

Two important problems are:

1. Race condition
2. Synchronization between rate limiter instances

### 10.1 Race Condition

A **race condition** happens when two or more requests access and update the same data at nearly the same time, and the final result depends on the order in which they run.

**Example:**

- Current counter in Redis = 3.
- Maximum allowed count = 4.
- Request A reads the counter and sees 3.
- Request B reads the counter before A updates it and also sees 3.
- Both decide that one more request is allowed.
- Both write 4 as the new counter value.

The final counter is 4, but two requests were allowed when only one slot was available.

This can cause the rate limiter to allow more requests than the configured limit.

**How can we solve it?**

The check and update must happen as one atomic operation. Atomic means other requests cannot interrupt the operation halfway through.

Common approaches include:

- **Redis Lua script:** Run the read/check/update logic together inside Redis as one atomic script.
- **Redis sorted-set operations:** Useful for timestamp-based sliding-window designs; related operations should be made atomic.
- **Transactions or other atomic primitives:** Depending on the algorithm and data store.

A Redis `INCR` command is atomic by itself, but a separate `GET`, check, and `INCR` sequence is not automatically atomic as one complete rate-limit decision. For strict limits, make the entire decision and update atomic.

Using a traditional lock can also prevent concurrent updates, but locks add complexity and can reduce performance.

### 10.2 Synchronization Issue

Imagine there are two rate limiter instances:

- Rate Limiter 1
- Rate Limiter 2

A user's first few requests reach Rate Limiter 1, but later requests reach Rate Limiter 2.

If each instance stores counters only in its own local memory, Rate Limiter 2 does not know how many requests were already handled by Rate Limiter 1. It may allow too many requests.

**Possible solution: use a shared store such as Redis.**

Both rate limiter instances read and update the same rate-limit state in Redis:

```text
Client requests
   |                 |
   v                 v
Rate Limiter 1    Rate Limiter 2
   |                 |
   +--------+--------+
            |
            v
          Redis
     Shared counters
```

Now, both instances see the shared usage data.

**What about sticky sessions?**

Sticky sessions try to send a client to the same rate limiter every time. This can reduce the synchronization problem, but it is less flexible and can create problems when instances are added, removed, or fail. A shared data store is generally a better approach for a scalable design.

---

## 11. Performance and Multi-Region Design

### A. Use Nearby Rate-Limiting Infrastructure

If all users must contact one far-away data centre to check their limits, the extra network distance can increase response time.

Large systems may use edge locations or regional infrastructure so a user's request can be checked closer to where it originates.

### B. Decide How Much Consistency Is Needed

In a multi-region system, keeping every counter perfectly synchronized across the world can add network delay.

One possible choice is **eventual consistency**: updates may not be visible in every region immediately, but the copies become consistent over time.

This can reduce coordination and latency, but a strict global limit may be exceeded temporarily while regions are catching up.

Use the right trade-off:

- For a soft limit, small temporary overages may be acceptable.
- For a strict limit, stronger coordination or a carefully designed central authority may be required, even if it adds latency.

Do not claim that eventual consistency guarantees an exact global limit at every instant. It does not.

---

## 12. Monitoring the Rate Limiter

After deployment, monitor whether the rate limiter is working as intended.

Useful measurements include:

- Number of accepted requests.
- Number of rejected requests (`429` responses).
- Rejection rate by endpoint, user group, API key, or IP range.
- Redis latency, errors, and availability.
- Rate-limiter processing time.
- Queue size and queue delay, if a queue is used.
- Requests rejected by each rule.

Why is monitoring important?

- If too many valid users are blocked, the rules may be too strict.
- During a flash sale or sudden traffic spike, the current algorithm may not handle bursts as expected.
- If Redis becomes slow, the rate limiter may increase API response time.
- If almost no requests are rejected despite abusive traffic, the rules may be too loose or incorrectly applied.

Use these measurements to adjust limits, algorithms, capacity, or infrastructure.

---

## 13. Additional Interview Topics

### 13.1 Hard Limit vs Soft Limit

**Hard rate limit:** The system strictly prevents requests from going over the configured threshold.

Example: A payment provider must not accept more than a specified number of operations in a strict time window.

**Soft rate limit:** The system generally applies the threshold but may allow a small temporary overage.

Example: A general browsing API may accept a few extra requests during a short burst rather than rejecting valid traffic immediately.

The choice depends on the business requirement.

### 13.2 Rate Limiting at Different Network Layers

Rate limiting can happen at different layers:

- **Application layer (Layer 7):** Limit HTTP requests by user, API key, endpoint, or IP address. This is the main focus of these notes.
- **Network layer (for example, Layer 3):** Limit traffic based on network-level information such as IP addresses. Firewall or operating-system tools can help here.

Application-level limiting understands API and user information. Network-level limiting can help block unwanted traffic earlier, before it reaches the application.

### 13.3 How Should a Client Avoid Being Rate Limited?

A well-designed client should:

- Cache data when possible instead of repeatedly requesting the same information.
- Understand and respect the API's documented rate limits.
- Handle HTTP `429` responses correctly.
- Wait for the `Retry-After` period before retrying.
- Use a backoff strategy (often exponential backoff with random jitter) so many clients do not retry at exactly the same time.
- Handle errors gracefully rather than retrying continuously.

---

## 14. What If Redis or the Rate Limiter Goes Down?

This is a useful follow-up question in a system design interview.

The system must decide whether to **fail open** or **fail closed**.

### Fail Open

If Redis is unavailable, allow the request to continue without the normal rate-limit check.

- Advantage: Legitimate users can continue using the application.
- Risk: Excessive traffic may reach the backend and overload it.

### Fail Closed

If Redis is unavailable, reject requests because the system cannot confirm that they are within the limit.

- Advantage: Protects the backend from uncontrolled traffic.
- Risk: Legitimate users may be unable to use the application even when the backend itself is healthy.

### Which Should We Choose?

It depends on the endpoint and business risk.

- For a low-risk read API, failing open for a short time may be acceptable.
- For sensitive or expensive operations, failing closed or using a conservative local fallback may be safer.

A practical design can use timeouts, circuit breakers, alerts, and a limited local fallback. The decision should be explicit; there is no universal answer.

---

## 15. Interview Walkthrough: Design a Basic Rate Limiter

Here is a simple way to explain the design in an interview.

### Step 1: Clarify the Requirements

I would first ask whether limits are per user, IP, API key, or endpoint, whether short bursts are allowed, and whether the limit must be strict.

### Step 2: Choose the Location

I would place the rate limiter in API Gateway or backend middleware so every relevant request is checked before reaching the business logic.

### Step 3: Choose an Algorithm

For a general API that should allow occasional bursts, I could start with Token Bucket. If the requirement needs a strict rolling-window count, I would consider Sliding Window Log. The choice depends on accuracy, memory, and burst requirements.

### Step 4: Store Shared State

I would use Redis because it is fast and can be shared by multiple API servers. The key would be based on the client identity and the rule, for example:

```text
rate_limit:user:42:create_post
```

### Step 5: Make the Update Atomic

The rate-limit check and state update must be atomic so concurrent requests cannot all read the same old counter and exceed the limit. For Redis, I could use a Lua script for the complete operation.

### Step 6: Handle Excess Requests

If a request exceeds the limit, return HTTP `429 Too Many Requests` and include a retry time where possible. Only queue work if the operation can safely be processed later.

### Step 7: Handle Distributed Traffic and Failures

All rate limiter instances should use shared state. I would also define what happens if Redis is unavailable and monitor rejection rates, latency, and errors.

---

## 16. Common Interview Questions and Answers

### Q1. What is a rate limiter?

A rate limiter controls how many requests a client can make in a given time period. It protects services from excessive traffic and helps share resources fairly.

### Q2. Why should rate limiting be done on the server instead of only on the client?

A client can be modified or bypassed. Server-side rate limiting is controlled by the backend, so a user cannot avoid the check simply by changing their application.

### Q3. What is the difference between Token Bucket and Leaky Bucket?

Token Bucket adds tokens at a fixed rate, and each accepted request consumes one token. It can allow short bursts if tokens have built up. Leaky Bucket puts requests into a queue and processes them at a fixed rate, creating a steady output flow.

### Q4. What is the main problem with Fixed Window Counter?

It can allow too many requests around the boundary of two windows. For example, a client may send the full limit just before a window ends and another full limit just after the next window starts.

### Q5. How does Sliding Window Log solve the boundary problem?

It stores request timestamps and counts only requests that fall inside the latest rolling time window. The window moves with the current time, so it does not reset at a fixed clock boundary.

### Q6. What is the difference between Sliding Window Log and Sliding Window Counter?

Sliding Window Log stores each request's timestamp and is accurate, but uses more memory. Sliding Window Counter stores counts for adjacent windows and estimates the rolling total, so it uses less memory but is approximate.

### Q7. Why is Redis commonly used for rate limiting?

Redis is an in-memory data store, so it is fast. It supports atomic counter operations and key expiration, and multiple application servers can share the same rate-limit data.

### Q8. Why should we not store rate-limit counters only in application memory?

In a multi-server deployment, each server would have a different counter. A client could send requests to different servers and get more requests accepted than the configured limit. A shared store such as Redis helps solve this.

### Q9. What is a race condition in rate limiting?

It happens when multiple requests read and update the same counter at the same time. They may all see the same old count and all believe there is room for another request. The check and update should be atomic.

### Q10. How can we solve the race condition with Redis?

Use an atomic operation for the complete rate-limit decision. A Redis Lua script can read the current state, check the limit, and update the state as one operation. `INCR` alone is atomic, but a separate read-check-increment sequence is not one atomic decision.

### Q11. What status code should be returned when the limit is exceeded?

HTTP `429 Too Many Requests`. A response can also include a `Retry-After` header to tell the client when to retry.

### Q12. What is the difference between hard and soft rate limiting?

A hard limit strictly prevents requests from exceeding the threshold. A soft limit may allow a small temporary overage depending on the system's policy.

### Q13. What is the synchronization problem in a distributed rate limiter?

If multiple rate limiter instances keep separate local counters, one instance may not know what another instance has already allowed. Using shared state in Redis helps all instances see the same counters.

### Q14. What is the difference between fail open and fail closed?

Fail open means requests are allowed when the rate limiter is unavailable. This improves availability but can expose the backend to excess traffic. Fail closed means requests are rejected when the check cannot be completed. This protects resources but may block valid users.

### Q15. Should every rate-limited request be placed in a queue?

No. Interactive requests usually receive `429` immediately. Queues are useful only for work that can safely wait and be processed later.

---

## 17. Quick Revision — Remember These Points

- **Rate limiter:** Controls how many requests a client can send in a time period.
- **Main purpose:** Protect backend resources, reduce abuse, control costs, and ensure fair usage.
- **Common response:** HTTP `429 Too Many Requests`.
- **Token Bucket:** Tokens refill over time; requests consume tokens; short bursts are allowed.
- **Leaky Bucket:** Requests wait in a queue and are processed at a steady rate.
- **Fixed Window:** One counter per fixed time block; simple but has a boundary burst problem.
- **Sliding Window Log:** Stores request timestamps; accurate but uses more memory.
- **Sliding Window Counter:** Uses previous and current window counts; efficient but approximate.
- **Redis:** Fast shared storage for counters, timestamps, or token-bucket state.
- **Race condition:** Solve with an atomic check-and-update operation, such as a Redis Lua script.
- **Synchronization:** Use shared state so multiple rate limiter instances see the same usage.
- **Distributed trade-off:** Eventual consistency can reduce latency but may allow temporary overages.
- **Hard vs soft:** Strictly enforce the limit versus allowing a small temporary overage.
- **Failure handling:** Decide deliberately between fail open and fail closed.
- **Monitoring:** Track allowed requests, rejected requests, Redis health, and rate-limiter latency.

### One-Minute Interview Explanation

A rate limiter controls how many requests a user or client can make in a given time period. It helps protect backend services from excessive traffic, prevents one client from using too many resources, and can reduce API costs. It is usually placed in an API Gateway or backend middleware so requests are checked before reaching the application logic. There are several algorithms, such as Token Bucket, Leaky Bucket, Fixed Window, Sliding Window Log, and Sliding Window Counter. In a distributed system, I would use a shared store such as Redis so multiple API servers can access the same rate-limit state. I would also make the check and update atomic to avoid race conditions. When a client exceeds the limit, the API returns HTTP 429 and can tell the client when to retry.

---

## Source

- [ByteByteGo — Design a Rate Limiter](https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter)
