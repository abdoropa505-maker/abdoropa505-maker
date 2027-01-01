# Ten fixes in iDroid

[iDroid](https://github.com/tiann/iDroid) runs iOS apps on Android. I work on the parts under the app: the kernel, the sandbox, the file system, the loader, and the services the guest talks to. iDroid has 80 of my merged pull requests; these are the ten I would point at first. All ten shipped in a release.

**A task port went to whoever asked** ([#5900](https://github.com/tiann/iDroid/pull/5900), v0.15.0)

A task port is the process: with it you can read and write another process's memory and run code in it. `M_task_for_pid` handed one out for any pid to any caller. It now answers only for the caller's own task, or for uid 0.

**Mach calls acted on the wrong task** ([#6073](https://github.com/tiann/iDroid/pull/6073), v0.15.0)

Routines like suspend and resume, the special-port calls and `mach_vm_map` used the number in the destination port as a task id. For a port that is not a task port that number means something else, and a request sent to an eventlink end came back with a send right to task 0's task port. They now act on the task the request was actually sent to.

**O_NOFOLLOW_ANY was dropped on the way in** ([#5845](https://github.com/tiann/iDroid/pull/5845), v0.15.0)

It was the one Darwin open flag with no mapping, so `open()` with it followed a symlink in a middle path component like a plain open. The resolver could already refuse that. The flag is now wired through `open()`, the open actions of `posix_spawn`, and `openbyid_np`.

**One app could write into another app's bundle** ([#5895](https://github.com/tiann/iDroid/pull/5895), v0.15.0)

The path policy protected another app's Data container but not its bundle, so a write inside another app's `.app` directory reached the file's mode check as an ordinary file. A bundle is protected the same way now.

**Any app could open the raw disk** ([#5896](https://github.com/tiann/iDroid/pull/5896), v0.15.0)

`/dev/disk0s1` went straight to the disk image beside the guest tree, in any mode, for any caller, while `stat` described the node as root, group operator, 0640. The open now answers what the node says: uid 0, or group operator for reading, and `EACCES` for everyone else.

**A malformed image killed the process** ([#5723](https://github.com/tiann/iDroid/pull/5723), v0.15.0)

The segment range check compared against a base that is zero for a thin image, so for thin images it never ran. A segment past the end of the file passed, `mmap` took it, and zeroing the tail touched a page past EOF: SIGBUS, and the host process died. The check now compares against the file's own size.

**Memory reporting counted pages the app does not own** ([#5575](https://github.com/tiann/iDroid/pull/5575), v0.15.0)

`task_info` built `phys_footprint` from `VmRSS`, which includes every file-backed page a process maps, the dyld shared cache among them. A guest asking about its own memory was told it held hundreds of megabytes more than it does, and that it had no file-backed pages at all. The task's own pages are now counted apart from the shared ones.

**Stopping a camera recording could hang** ([#6140](https://github.com/tiann/iDroid/pull/6140), v0.15.0)

`invalidate()` drained the encoder's serial queue with `dispatch_sync`, and `encode()` runs its callback on that same queue, so a stop from inside the callback waited on the queue it was already on. The CarPlay branch already skipped the drain there. The camera branch does too.

**The status bar sat below the camera on some phones** ([#5609](https://github.com/tiann/iDroid/pull/5609), v0.14.0)

The bar and the Dynamic Island are placed from the camera cutout. A cutout whose own outline is a window in the panel's top edge was read as a punch hole with the camera at the bottom, which put the island 110 px down in a 144 px window, under the lens. A rectangle that is the outline itself is now read as a window, and the island sits level with the camera.

**A socket could stop reporting readiness** ([#4715](https://github.com/tiann/iDroid/pull/4715), v0.14.0)

A socket connected or put into listen through a descriptor held elsewhere kept a stale waiting entry in its first process, so filters registered after that never fired. A small change in `kernel/kevent.cpp` arms them, and a host test fails without it.

Each one came with a test where a host test could reach the code. The rest of my merged work is on [my profile](https://github.com/abdoropa505-maker).
