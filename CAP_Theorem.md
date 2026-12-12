# CAP Theorem in System Design — Interview Notes

## 1. What is the CAP Theorem?

The **CAP Theorem** explains a fundamental trade-off in distributed systems. It states that when a network partition occurs, a distributed system cannot guarantee all three of the following properties at the same time:

- **Consistency (C)**
- **Availability (A)**
- **Partition Tolerance (P)**

During a network partition, the system must choose between maintaining **Consistency** and maintaining **Availability** for requests affected by the partition.

> **Interview takeaway:** CAP does not mean that a system can freely choose any two properties at all times. The important trade-off appears when a network partition occurs. A partition-tolerant distributed system must then lean towards consistency (CP) or availability (AP).

---

## 2. The Three Properties of CAP

### 2.1 Consistency (C)

In the CAP theorem, consistency means **linearizability**: operations should appear as though they happened atomically in one order that respects real-time ordering.

In simple words:

- Once a write has successfully completed, a subsequent read should return that latest value or a newer value.
- A client should not read an older value after the system has already confirmed a newer write.
- To preserve consistency during a partition, a system may need to coordinate with other nodes or reject/delay some requests.

**Example — Bank balance**

1. An account balance is ₹5,000.
2. A withdrawal of ₹1,000 completes, updating the balance to ₹4,000.
3. A read that starts after the withdrawal completed should not return ₹5,000, assuming no newer update has occurred.

**Remember:** CAP consistency is specifically about strong, real-time consistency (linearizability). It is not the same thing as the consistency concept in ACID transactions.

### 2.2 Availability (A)

Availability means that every request received by a non-failing node eventually receives a response.

In simple words:

- The system continues responding to requests even when some nodes cannot communicate with one another.
- It does not necessarily guarantee that the response contains the latest data.
- A response may contain stale data if the system prioritizes availability over strong consistency.

**Example — Social media feed**

A user may still be able to view a feed from a nearby server even if that server has not yet received the latest posts from another server. The feed is available, but it may be out of date.

**Remember:** Availability in CAP does not promise a fixed or bounded response time. It describes whether a non-failing node can return a response.

### 2.3 Partition Tolerance (P)

Partition tolerance means that the system can continue operating despite a network failure that prevents some nodes from communicating with one another.

A **network partition** occurs when nodes in a distributed system are separated into groups and messages between those groups cannot get through.

In simple words:

- Distributed nodes may temporarily lose communication.
- The system must decide how to handle read and write requests while communication is unavailable.
- The system should be designed with the assumption that network failures can happen.

**Example — Two database servers**

Suppose two database replicas store the same data. If a network failure prevents them from exchanging updates, they are partitioned. The system must decide whether to reject/delay certain requests to preserve consistency or continue responding with locally available data.

---

## 3. Understanding the CAP Trade-Off

CAP becomes important when a network partition occurs. At that time, the system generally chooses one of these approaches:

| System type | Prioritizes | Behaviour during a network partition |
|---|---|---|
| **CP** | Consistency + Partition Tolerance | May reject or delay requests if it cannot guarantee the latest data. |
| **AP** | Availability + Partition Tolerance | Continues responding, even if some responses contain stale data. |
| **CA** | Consistency + Availability | Can provide both when there is no partition, but cannot guarantee both during an actual network partition. |

### 3.1 CP System — Consistency + Partition Tolerance

A CP system prioritizes consistency when a network partition occurs.

- It tries to prevent clients from reading or writing data in a way that could violate strong consistency.
- A request that cannot be completed safely may be rejected or delayed.
- As a result, some requests may not receive a successful response during the partition.

**Example:** Consider a banking operation where returning an incorrect or outdated balance could cause a serious problem. The system may reject a request temporarily rather than return data that could be inconsistent.

**Examples mentioned in the source article:** HBase and appropriately configured MongoDB deployments can favour consistency during partitions. Actual behaviour depends on the database configuration and operation being performed.

### 3.2 AP System — Availability + Partition Tolerance

An AP system prioritizes availability when a network partition occurs.

- Nodes continue responding to client requests.
- A node may return the data it currently has, even if that data is stale.
- When communication is restored, replicas can synchronize and resolve differences according to the system's replication and conflict-resolution rules.

**Example:** A social media feed can continue displaying posts from a local replica even if that replica has not received the latest updates.

**Example mentioned in the source article:** Apache Cassandra can be configured to favour availability and weaker consistency guarantees.

### 3.3 CA System — Consistency + Availability

A CA system aims to provide both consistency and availability when there is no network partition.

However, a distributed system cannot guarantee both of these properties during an actual partition. If nodes cannot communicate, it cannot always ensure that every node has the latest value while also allowing every node to respond.

**Example:** A single-node database can provide consistent and available behaviour while it is operating normally because it does not have communication between multiple database replicas to partition. However, this does not make it a partition-tolerant distributed system.

> **Important:** CA is not a practical third choice for a distributed system that must continue operating through network partitions.

---

## 4. Practical Example of the CAP Theorem

Imagine two database servers, **S1** and **S2**, storing the same variable:

```text
S1: X = 10
S2: X = 10
```

Initially, both servers have the same value.

### Step 1: A network partition occurs

S1 and S2 lose the ability to communicate with each other.

```text
Client A ---> S1       X       S2 <--- Client B
                       |
              Network partition
```

### Step 2: A client updates the value on S1

Client A sends a write request to S1:

```text
X = 20
```

S1 accepts the write and confirms that it has completed. S2 has not received this update because the nodes cannot communicate.

```text
S1: X = 20
S2: X = 10
```

### Step 3: Another client reads from S2

Client B sends a read request to S2. The system now has to make a choice.

**Option 1 — CP approach**

S2 cannot confirm whether its local value is the latest value. To preserve strong consistency, the system rejects or delays the read rather than returning a potentially stale value.

- Consistency: prioritised
- Availability: sacrificed for this request
- Partition tolerance: maintained

**Option 2 — AP approach**

S2 responds with its locally stored value:

```text
X = 10
```

The client receives a response, but it is older than the value already confirmed by S1.

- Availability: prioritised
- Strong consistency: sacrificed for this request
- Partition tolerance: maintained

This example demonstrates why a partitioned distributed system cannot guarantee both strong consistency and availability for every request.

---

## 5. Real-World Use Cases

Different parts of an application may have different consistency and availability requirements.

| Application / feature | Likely priority | Reason |
|---|---|---|
| Banking transactions | CP-oriented | Incorrect or conflicting balances and transactions must be avoided. Some operations may need to fail or wait when consistency cannot be guaranteed. |
| Social media newsfeed | AP-oriented | Showing a slightly outdated feed may be acceptable if users can continue accessing it. |
| Online shopping — product browsing | AP-oriented | Product information can often remain available even if a replica is temporarily behind. |
| Online shopping — inventory reservation or payment | CP-oriented | Overselling stock or processing conflicting payment state can be costly. |

**Important:** A real application does not necessarily use one CAP choice for every feature. Different services or operations may make different trade-offs. An online shopping application, for example, may favour availability for browsing but stronger consistency for inventory reservation and payment.

---

## 6. What Happens After the Network Partition Is Resolved?

When communication between the nodes is restored:

- Nodes can exchange updates that they missed.
- Replicas can synchronize.
- If different nodes accepted conflicting updates, the system needs a conflict-resolution strategy.
- The final result depends on the database's replication and consistency model.

An AP system may use eventual consistency: replicas may temporarily contain different values, but they are expected to converge when updates are successfully propagated and no new conflicting updates occur.

Do not assume that every AP system resolves conflicts in the same way. The exact mechanism depends on the database and its configuration.

---

## 7. Common Interview Misconceptions

### Misconception 1: A system can always choose any two of C, A, and P.

**Correction:** The key CAP trade-off is during a network partition. Since a distributed system is generally designed to tolerate network failures, it must decide whether to prioritize consistency or availability for affected requests.

### Misconception 2: Consistency in CAP means ACID consistency.

**Correction:** CAP consistency refers to linearizability — reads must respect completed writes in real-time order. ACID consistency is a different database transaction concept.

### Misconception 3: An AP system always returns the latest data.

**Correction:** An AP system may return stale data during a partition so that it can continue responding.

### Misconception 4: A CP system is always unavailable.

**Correction:** A CP system can serve requests when it can do so consistently. It may reject or delay only those requests that cannot safely be completed during a partition.

### Misconception 5: CA is a normal option for a partition-tolerant distributed database.

**Correction:** A system may provide consistency and availability when there is no partition. But when a partition occurs, it cannot guarantee both for all affected requests. A single-node database avoids replica-to-replica partitions, but it does not provide distributed partition tolerance.

---

## 8. Frequently Asked Interview Questions

### Q1. What is the CAP theorem?

The CAP theorem states that when a network partition occurs, a distributed system cannot guarantee Consistency, Availability, and Partition Tolerance simultaneously. It must choose between consistency and availability for requests affected by the partition.

### Q2. What are the three properties of CAP?

- **Consistency:** A read after a completed write sees that write or a newer value, according to linearizability.
- **Availability:** Every request to a non-failing node eventually receives a response.
- **Partition Tolerance:** The system can continue operating despite communication failures between nodes.

### Q3. What is the difference between CP and AP systems?

A CP system prioritizes strong consistency during a partition and may reject or delay requests that cannot be completed safely. An AP system prioritizes availability and may return stale data while nodes are unable to synchronize.

### Q4. Why is CA not a practical choice during a network partition?

When nodes cannot communicate, a node cannot always know whether another node has accepted a newer write. Returning local data may violate consistency; refusing to respond sacrifices availability. Therefore, a partition-tolerant distributed system cannot guarantee both C and A during that partition.

### Q5. Give a real-world example of CP and AP.

A banking transaction is often designed with a strong preference for consistency because incorrect balances or conflicting updates are unacceptable. A social media feed may favour availability because showing slightly older posts is often better than showing no feed at all.

### Q6. Does an AP system return incorrect data?

It can return stale data — data that is older than an update held by another node. Whether that is acceptable depends on the application's requirements. The application may later converge after replicas synchronize.

### Q7. Can an application use both CP and AP approaches?

Yes. Different application features can have different requirements. For example, an e-commerce application may favour availability for product browsing but consistency for inventory reservation and payment processing.

### Q8. Is CAP relevant only to databases?

No. CAP is a concept for distributed systems. Distributed databases are a common example because they replicate data across nodes, but the same consistency and availability trade-offs can arise in other distributed services.

---

## 9. Quick Revision — CAP Cheat Sheet

| Term | Remember this |
|---|---|
| CAP | Consistency, Availability, Partition Tolerance |
| C | Reads respect completed writes in real-time order (linearizability). |
| A | A non-failing node returns a response to each request. |
| P | The system tolerates network communication failures between nodes. |
| CP | Preserve consistency; some requests may be rejected or delayed during a partition. |
| AP | Keep responding; some responses may be stale during a partition. |
| CA | C + A can be achieved when there is no partition, but not guaranteed during one. |
| Main trade-off | During a partition, choose between C and A while tolerating P. |

### One-line answer to remember

**When a network partition occurs, a distributed system must choose whether to prioritise consistency or availability for affected requests; it cannot guarantee both at the same time while tolerating the partition.**

---

## 10. Source

These notes are based primarily on the following article:

- GeeksforGeeks — [CAP Theorem in System Design](https://www.geeksforgeeks.org/system-design/cap-theorem-in-system-design/)
- Article's displayed last-updated date: 21 November 2026
- Notes prepared: 12 December 2026

The examples and interview-oriented explanations have been reorganized and simplified for revision. Database behaviour can depend on configuration, consistency level, and operation type; avoid treating a database name alone as a guarantee of CP or AP behaviour.
