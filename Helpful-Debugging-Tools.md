# Helpful resources for diagnosing deadlocked servers
The Hytale Server is an extremely parallel application that can make effective use of multicore compute, but as a result diagnosing potential deadlocks becomes significantly more difficult. To aid in diagnosing these deadlocks, it's helpful to have two things:
* A snapshot of the current state of the threads (jstack)
* A snapshot of the memory of the server (jmap)

By combining these, more in-depth analysis can occur on what threads are waiting on what other threads and, if that's not enough information, what tasks are currently enqueued, what Locks may have unintentionally been unreleased, etc.