# Link-State-Router

A control-plane routing engine that maintains a live network model, recomputes forwarding tables when topology changes, and publishes complete snapshots atomically.

## Build & Run

```sh
# Terminal 1 — start the engine
java --source 21 cpe.java 8080

# Terminal 2 — run the topology simulator (after READY port=8080 appears)
python3 TopologySimulator.py --port 8080
```

Run the focused forwarding-table unit tests independently of the controller:

```sh
javac --release 21 cpe.java ForwardingTests.java
java ForwardingTests
```

Requires Java 21+ and Python 3.10+. No external libraries needed.

## Architecture

Every topology event passes through a five-stage pipeline inside `RoutingController.handle()`:

```
Topology Event (INIT / LINK_DOWN / LINK_UP)
   |
   +--> [1. Lifecycle check]    duplicate INIT or pre-INIT link event → error
   |
   +--> [2. Model update]       graph.initialize() or graph.change()
   |
   +--> [3. Coherent snapshot]  graph.snapshot() → immutable GraphSnapshot
   |
   +--> [4. Route computation]  for each router: solver.compute() + builder.build()
   |
   +--> [5. Atomic publish]     new ForwardingSnapshot → forwarding.publish()
   |
   '--> AuditRecord (acceptedNanos, computeStartNanos, computeEndNanos, publishedNanos)
```

`handle()` is `synchronized` so events are processed one at a time. `ForwardingStore` uses an `AtomicReference` so concurrent `QUERY` and `SNAPSHOT` handlers read the active snapshot without blocking on the controller lock.

## Test Output

```
$ javac --release 21 cpe.java ForwardingTests.java && java ForwardingTests

PASS  self route
PASS  direct neighbor
PASS  multi-hop route
PASS  unreachable destination
PASS  complete table
PASS  selected equal-cost predecessor tree
PASS  large path cost
PASS  unmodifiable result
PASS  rebuild without obsolete routes
9/9 cases passed
```

On this five-router topology:

```
R1 ──10── R2 ──20── R3
 │                    │
 5                    5
 │                    │
R4 ───────15───────── R5
```

R1's forwarding entry for R3 across each topology transition:

| Generation | Event         | Next Hop | Cost | Reachable |
|-----------|---------------|----------|------|-----------|
| 1         | INIT          | R4       | 25   | true      |
| 2         | R4–R5 down    | R2       | 30   | true      |
| 3         | R2–R3 down    | null     | null | false     |
| 4         | R4–R5 up      | R4       | 25   | true      |
| 5         | R2–R3 up      | R4       | 25   | true      |

Generation 5 does not change R1's route to R3 — the lower-cost path through R4 is already installed — but the generation still advances because every accepted event publishes a new snapshot.

End-to-end verification via the topology simulator:

```sh
java --source 21 cpe.java 8080          # Terminal 1
python3 TopologySimulator.py --port 8080 # Terminal 2

TCP baseline, failure, partition, recovery, rejection, and framing: PASS
```

## What I Implemented vs. Starter Scaffold

**My implementation (`RoutingController` and `ForwardingTableBuilder` in `cpe.java`):**
- `RoutingController.handle()` — full control-plane pipeline: lifecycle validation, model update, graph snapshot, per-router Dijkstra + table build, atomic publish, timing record
- `ForwardingTableBuilder.build()` — walks predecessor chains to derive first-hop entries, handles self-routes and unreachable destinations, returns unmodifiable table
- `resolveFirstHop()` — memoized chain walker so shared path prefixes are computed once and reused

**Provided as scaffold:**
- `cpe` — TCP socket server, virtual-thread connection handling, JSON message dispatch
- `TopologyGraph` — thread-safe graph storage, link validation, snapshot export
- `DijkstraSolver` — shortest-path computation returning distances and predecessors
- `ForwardingStore` — `AtomicReference`-based atomic snapshot publication
- `AuditRecord`, `ForwardingSnapshot`, `RouteEntry`, all data records
- `Fields`, `Json` — wire format helpers
- `ForwardingTests.java` — unit test harness
- `TopologySimulator.py` — end-to-end topology simulator
