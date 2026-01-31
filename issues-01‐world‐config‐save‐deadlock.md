Found a bug in HytaleServer that can cause deadlocks if multiple players join simultaneously to a server on a device with very few cores, or if many players join simultaneously on a server under heavy load.

# Temporary remediation
Launch your server with `java -Djava.util.concurrent.ForkJoinPool.common.parallelism=16 -jar HytaleServer.jar`.
This will dramatically increase the threadpool size, making it unlikely for everything to totally deadlock.


# Technical details of the bug
World thread occasionally invokes `WorldConfigSaveSystem::delayedTick()`, while possessing the `AssetRegistry.ASSET_LOCK` readLock. This is a blocking method that awaits a disk save, which is deferred to ForkJoinPool:commonPool in `BsonUtil::writeDocument`. Player joins defer some logic in the SetupPacketHandler to the ForkJoinPool:commonPool, but awaits the `AssetRegistry.ASSET_LOCK` writeLock. Because of this, joins cannot occur while `tick()` is executing. If the parallelism of the ForkJoinPool:commonPool is too low, there will be no threads to execute the call to save to disk, therefore World.tick() can never complete, therefore players can never join, and the server is deadlocked. Increasing parallelism *mitigates* this, but does not resolve it, as it's always going to be possible to have enough players join in short succession to induce the deadlock.

### Suggested fixes, one of:
* Drop the `.join()` within `WorldConfigSaveSystem::delayedTick()`. It's a lockless method that doesn't mind being async, and we probably shouldn't .join() on IO the world thread once every 10 seconds anyway for TPS stability reasons, or
* Pass an Executor down into the `Store::saveAllResources()` (although pretty messy, lots of call signatures would be changed), or
* Defer BsonUtil to a dedicated Executor

### An example of a server deadlocked in this way
World Thread is waiting forever for WorldConfigSaveSystem to finish saving:
```
"WorldThread - default" #78 [133] prio=5 os_prio=0 cpu=54870.02ms elapsed=1538.39s tid=0x00007e1fb024c6d0 nid=133 waiting on condition  [0x00007e1f90bfc000]
   java.lang.Thread.State: WAITING (parking)
	at jdk.internal.misc.Unsafe.park(java.base@25.0.1/Native Method)
	- parking to wait for  <0x00000006df4000e0> (a java.util.concurrent.CompletableFuture$Signaller)
	at java.util.concurrent.locks.LockSupport.park(java.base@25.0.1/LockSupport.java:223)
	at java.util.concurrent.CompletableFuture$Signaller.block(java.base@25.0.1/CompletableFuture.java:1885)
	at java.util.concurrent.ForkJoinPool.unmanagedBlock(java.base@25.0.1/ForkJoinPool.java:4364)
	at java.util.concurrent.ForkJoinPool.managedBlock(java.base@25.0.1/ForkJoinPool.java:4310)
	at java.util.concurrent.CompletableFuture.waitingGet(java.base@25.0.1/CompletableFuture.java:1919)
	at java.util.concurrent.CompletableFuture.join(java.base@25.0.1/CompletableFuture.java:2138)
	at com.hypixel.hytale.server.core.universe.system.WorldConfigSaveSystem.delayedTick(WorldConfigSaveSystem.java:27)
	at com.hypixel.hytale.component.system.DelayedSystem.tick(DelayedSystem.java:61)
	at com.hypixel.hytale.component.Store.tickInternal(Store.java:1930)
	at com.hypixel.hytale.component.Store.tick(Store.java:1900)
	at com.hypixel.hytale.server.core.universe.world.World.tick(World.java:406)
	at com.hypixel.hytale.server.core.util.thread.TickingThread.run(TickingThread.java:89)
	at java.lang.Thread.runWith(java.base@25.0.1/Thread.java:1487)
	at java.lang.Thread.run(java.base@25.0.1/Thread.java:1474)
```
The **only** `ForkJoinPool.commonPool-worker` thread is waiting for the world to complete tick():
```
"ForkJoinPool.commonPool-worker-1" #35 [89] daemon prio=5 os_prio=0 cpu=32080.81ms elapsed=1548.23s tid=0x00007e20451adde0 nid=89 waiting on condition  [0x00007e2014cfd000]
   java.lang.Thread.State: WAITING (parking)
	at jdk.internal.misc.Unsafe.park(java.base@25.0.1/Native Method)
	- parking to wait for  <0x0000000689a2a4f0> (a java.util.concurrent.locks.ReentrantReadWriteLock$NonfairSync)
	at java.util.concurrent.locks.LockSupport.park(java.base@25.0.1/LockSupport.java:223)
	at java.util.concurrent.locks.AbstractQueuedLongSynchronizer.acquire(java.base@25.0.1/AbstractQueuedLongSynchronizer.java:410)
	at java.util.concurrent.locks.AbstractQueuedLongSynchronizer.acquire(java.base@25.0.1/AbstractQueuedLongSynchronizer.java:650)
	at java.util.concurrent.locks.ReentrantReadWriteLock$WriteLock.lock(java.base@25.0.1/ReentrantReadWriteLock.java:966)
	at com.hypixel.hytale.server.core.asset.AssetRegistryLoader.sendAssets(AssetRegistryLoader.java:295)
	at com.hypixel.hytale.server.core.io.handlers.SetupPacketHandler.lambda$handle$0(SetupPacketHandler.java:225)
	at com.hypixel.hytale.server.core.io.handlers.SetupPacketHandler$$Lambda/0x00000000822449e8.accept(Unknown Source)
	at java.util.concurrent.CompletableFuture$UniAccept.tryFire(java.base@25.0.1/CompletableFuture.java:739)
	at java.util.concurrent.CompletableFuture.postComplete(java.base@25.0.1/CompletableFuture.java:531)
	at java.util.concurrent.CompletableFuture.postFire(java.base@25.0.1/CompletableFuture.java:635)
	at java.util.concurrent.CompletableFuture$UniCompose.tryFire(java.base@25.0.1/CompletableFuture.java:1184)
	at java.util.concurrent.CompletableFuture$Completion.exec(java.base@25.0.1/CompletableFuture.java:504)
	at java.util.concurrent.ForkJoinTask.doExec(java.base@25.0.1/ForkJoinTask.java:511)
	at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(java.base@25.0.1/ForkJoinPool.java:1450)
	at java.util.concurrent.ForkJoinPool.runWorker(java.base@25.0.1/ForkJoinPool.java:2019)
	at java.util.concurrent.ForkJoinWorkerThread.run(java.base@25.0.1/ForkJoinWorkerThread.java:187)
```

A careful inspection of a jmap memory dump reveals that the CompletableFuture that the WorldThread is waiting for the completion of, is enqueued in the ForkJoinPool, waiting for BsonUtil to write bytes to disk:
<img width="1601" height="379" alt="Screenshot 2026-01-31 at 10 20 56 AM" src="https://github.com/user-attachments/assets/3ba3b367-2e1d-41a3-bf0e-75e9f5b33704" />
