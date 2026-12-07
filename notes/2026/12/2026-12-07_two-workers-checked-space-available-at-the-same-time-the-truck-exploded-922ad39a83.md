# 🚛 Two Workers Checked "Space Available" at the Same Time — The Truck Exploded

> Automatically generated interview-preparation note.

## Original problem

I designed the entities — Dock, Truck, Package, TruckState — and walked through the loading flow. The interviewer said....

## Interview-ready answer

## Problem understanding
We need to design a concurrency-safe system to manage the loading process of trucks at docks. The core problem is to prevent race conditions when multiple workers simultaneously check if there is available space on a truck and then try to load packages. For example, two workers might check "space available" at the same time, both find space available, and then overload the truck when both proceed to load packages, potentially causing a failure ("truck exploded").

Key constraints and design goals:
- Ensure atomicity of checking available capacity and loading packages, preventing inconsistent state.
- Support multiple docks, trucks, and workers operating concurrently.
- Model domain entities: Dock, Truck, Package, and TruckState.
- Optimize for correctness and reasonable performance.
- Handle state transitions of trucks (e.g., EMPTY, LOADING, LOADED).

## Interview answer

### Core design approach:

1. **Entities:**
   - **Truck:** Has a fixed capacity and current load status.
   - **Package:** Has a size.
   - **Dock:** Can assign trucks to work on.
   - **TruckState:** Enum representing states like EMPTY, LOADING, LOADED.

2. **Concurrency considerations:**
   The main race condition is the check-then-act operation when multiple workers read the truck space and decide to load packages.

3. **Solution:**
   - Synchronize the critical section that involves "checking available space" and "loading the package" to make the atomic operation. Use locks or synchronized blocks in Java.
   - Alternatively, use optimistic concurrency control with versioning or compare-and-swap (CAS) if performance requires more complex scaling.
   - Maintain truck state transitions atomically to prevent invalid states.

4. **Trade-offs:**
   - **Coarse locking:** Simplest approach, but may reduce throughput since workers compete for the same lock on the truck.
   - **Fine-grained locking or optimistic locking:** More complicated but may scale better for a high concurrency system.
   - **Atomic variables:** Use AtomicInteger for available capacity to simplify concurrency.

5. **Edge cases:**
   - Loading a package larger than remaining capacity.
   - Truck becoming FULL during concurrent operations.
   - Deadlocks if multiple locks are acquired; keep locking order consistent if multiple entities are locked.

## Java implementation

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

enum TruckState {
    EMPTY,
    LOADING,
    LOADED
}

class Package {
    private final int size;

    public Package(int size) { this.size = size; }

    public int getSize() { return size; }
}

class Truck {
    private final int capacity;
    private int usedCapacity = 0;
    private TruckState state = TruckState.EMPTY;

    // Lock to guard the state and capacity modifications
    private final Lock lock = new ReentrantLock();

    public Truck(int capacity) {
        this.capacity = capacity;
    }

    /**
     * Attempts to load a package atomically.
     * Returns true if loaded successfully; false if insufficient space.
     */
    public boolean loadPackage(Package pkg) {
        lock.lock();
        try {
            int pkgSize = pkg.getSize();
            if (capacity - usedCapacity < pkgSize) {
                // Not enough space
                return false;
            }
            // Update usedCapacity atomically
            usedCapacity += pkgSize;
            // Update state logically
            if (usedCapacity == capacity) {
                state = TruckState.LOADED;
            } else if (usedCapacity > 0) {
                state = TruckState.LOADING;
            }
            return true;
        } finally {
            lock.unlock();
        }
    }

    /**
     * Check available capacity atomically.
     */
    public int getAvailableCapacity() {
        lock.lock();
        try {
            return capacity - usedCapacity;
        } finally {
            lock.unlock();
        }
    }

    public TruckState getState() {
        lock.lock();
        try {
            return state;
        } finally {
            lock.unlock();
        }
    }
}

class Dock {
    private Truck currentTruck;

    public Dock(Truck truck) {
        this.currentTruck = truck;
    }

    public Truck getCurrentTruck() {
        return currentTruck;
    }
}
```

### Explanation

- The `Truck` class uses a `ReentrantLock` to guard all state changes related to capacity and truck state.
- The method `loadPackage()` performs check-then-act operations atomically inside a lock to prevent race conditions.
- Workers attempting to load packages must call `loadPackage()`; if it succeeds, the package fits; otherwise, the worker must retry or skip.
- `getAvailableCapacity()` also locks to read consistent capacity.
- This locking strategy serializes conflicting updates but is simple and avoids races.

### Concurrency, Failure modes, and edge cases

- Multiple threads calling `loadPackage()` will be safely serialized by the lock.
- If two workers check available capacity concurrently outside the lock, they may see stale data; hence always check + load inside the atomic method.
- No deadlock because only one lock is acquired (the truck lock).
- If a very large package arrives (larger than truck capacity), loading will fail.
- This design assumes trucks are assigned on docks and workers interact with trucks via docks.

## Key follow-up questions

1. **Q: How would you improve throughput if many workers need to load packages concurrently?**  
   A: Consider finer-grained locking or non-blocking concurrency controls like `AtomicInteger` for capacity combined with CAS operations, or partition truck loading by package type to different queues. Optimistic concurrency with retries could reduce contention.

2. **Q: What if the system involves multiple trucks per dock? How would you design assignment?**  
   A: Maintain a thread-safe queue or pool of trucks per dock. Use locking or concurrent data structures for assignments. Enforce atomic "assign truck to worker" steps to avoid conflicts.

3. **Q: How do you handle rollbacks or failed package loads?**  
   A: Introduce compensation transactions or explicit unload operations. Maintain transactional logs if needed to revert partial loads on failure.

4. **Q: What state transitions are valid for TruckState?**  
   A: EMPTY → LOADING → LOADED. Reverse transitions require unload or reset operations if implemented.

5. **Q: How to test concurrency correctness in this system?**  
   A: Use multithreaded stress tests with concurrent load attempts; validate that total loaded packages never exceed capacity. Use concurrency testing tools like ThreadSanitizer or Java Concurrency Testing libraries.

## Takeaways

- Prevent race conditions in stateful systems by synchronizing check-then-act operations.
- Use locks to maintain atomic updates in shared mutable state.
- Understand state transitions and enforce them via controlled mutability.
- Balance simplicity of locking with throughput requirements.
- Always consider edge cases like oversize packages and truck state resets.
- Testing concurrency involving multiple threads is critical to avoid subtle bugs.
