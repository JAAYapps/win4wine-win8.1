# Windows 8.1 shell notes

Notes from the Windows 8.1 clean-room work (branch win81-cleanroom) that
belong in git. The working log stays in localres/, which git ignores.

## Rule: class 134 is off limits

`NtQuerySystemInformation` class 134 (`SystemPolicyInformation` in Wine's
`include/winternl.h`) is Windows license checking. Do not probe it on real
Windows, do not decode its data, and do not fake a license answer to it in
Wine. Any fix for the thread pile-up below must leave class 134 and its
answer alone. (Decided 2026-12-28.)

## Open problem: explorer's threads pile up

Seen with the 8.1 explorer and the taskbar test tree, with patch
`combase-ftm-class-object-other-apartment` turned off. No code was changed.

| time  | explorer threads | Wine wait-queue threads |
|-------|------------------|-------------------------|
| 5 s   | 147              | 138                     |
| 15 s  | 500              | 492                     |
| 35 s  | 1072             | 1065                    |
| 60 s  | 1591             | 1583                    |

The loop, from Wine relay logs (calls that explorer.exe makes into Wine):

```
explorer.exe: CreateThread  ------------------------------------+
     |                                                          |
     v                                                          |
short thread: NtQuerySystemInformation(class 134, 32 bytes)     |
     |        Wine answers c0000003 (class not supported)       |
     v                                                          |
thread ends about 4 milliseconds later                          |
     |                                                          |
     v                                                          |
thread-pool wait on that thread's handle fires                  |
     callback: CloseHandle, CreateThread again, and a           |
     new CreateThreadpoolWait  ---------------------------------+
     (the old wait object is never released)
```

- About 1,400 restarts a second; 84,005 wait objects in a 60-second run.
- Wine keeps every thread-pool wait object in a group of 63 handled by one
  wait thread (`dlls/ntdll/threadpool.c`, `waitqueue_thread_proc`) until the
  program releases it, so each 63 restarts cost one more thread.
- Not caused by the uncommitted taskbar scratch changes (branch
  win81-taskbar-scratch): none of them is called on these threads, and no
  patch mentions `SystemPolicyInformation`. The scratch changes only get
  explorer far enough to reach this loop.
