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

```
$ java --source 21 cpe.java 8080     # Terminal 1
$ python3 TopologySimulator.py --port 8080  # Terminal 2

PASS  initial tables (generation 1)
PASS  generation 2: R4-R5 down
PASS  generation 3: R2-R3 down
PASS  generation 4: R5-R4 up
PASS  generation 5: R2-R3 up
PASS  generation 6: R2-R3 up
PASS  generation 7: R4-R5 up
PASS  rejection preserves installed state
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
