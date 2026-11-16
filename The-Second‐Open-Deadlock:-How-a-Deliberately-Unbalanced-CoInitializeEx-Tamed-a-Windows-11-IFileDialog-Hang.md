On Windows 11, native common file dialogs (`IFileDialog` via `windows.storage.dll`) can deadlock a Qt/desktop STA application after a close/open cycle of the dialog. Two wait-chain and raw-stack captures showed the dialog machinery running on an internal host thread while the calling GUI thread sat in a COM-only wait — a mutual wait nobody's code could break. After falsifying two plausible root causes with controlled experiments, we found that holding **one extra, deliberately unbalanced `CoInitializeEx(NULL, COINIT_APARTMENTTHREADED)` reference** on the GUI thread per native dialog open eliminates the deadlock: 18 consecutive dialog opens across two sessions with zero hangs, against five independent observations of the unpatched build hanging within two cycles. This post walks the evidence, the experiment ladder (including the leg that falsified our favorite explanation), the fix, and what we still don't know.

## The symptom

The application is FCEUX11, a desktop NES emulator with a Qt 6 / SDL2 front end on Windows 11 (build 26100). Its native file dialog is `QFileDialog` backed by the Windows common item dialog, toggleable via a config knob (`SDL.UseNativeFileDialog`, default on — i.e., Qt's `DontUseNativeDialog` off).

The hang sequence:

1. Open a ROM — works.
2. **File → Close ROM** — works.
3. **File → Open ROM**, pick a file — it loads, works.
4. **File → Close ROM** — works.
5. **File → Open ROM** — the window freezes forever.

Not a crash: menus dead, the last painted frame stays on screen, the process stays alive, and further clicks earn the "(Not Responding)" suffix. The only exit is killing the process — and with autosave-on-close configured, unsaved progress goes with it.

Every observed trigger involved the **native** dialog, and the hang always arrived within the first two close/open cycles of a session.

## First evidence: wait chains and raw stacks

We built a small recorder: launch the app with stdout/stderr teed to files, poll the main window every 250 ms with `SendMessageTimeoutW(hwnd, WM_NULL, ..., SMTO_ABORTIFHUNG)`, and on the first failed probe capture — in order — a Wait Chain Traversal (WCT) dump, raw stack scans of every thread, a screenshot, and the app's own log tail. The hung process is deliberately kept alive for further observation.

Two independent reproductions produced **byte-identical** stacks:

**The dialog's worker thread:**

```
rip = win32u.dll+0x9604   →  NtUserEnableWindow
USER32.dll+0x20f1b
COMDLG32.dll+0x13620
windows.storage.dll  →  combase.dll  →  RPCRT4.dll
```

blocked in `SendMessage` targeting the GUI thread (WCT: `SendMessage status=6`, unchanged across six snapshots ten seconds apart).

**The GUI thread:**

```
rip = ntdll (ZwWaitForMultipleObjects)
KERNELBASE  →  combase.dll+0xc6259   →  CoWaitForMultipleHandles
OneCoreUAPCommonProxyStub.dll          (proxy/stub for a shell interface)
RPCRT4.dll                             (an outgoing marshaled call, still in flight)
```

frozen — context switches grew by four per ten seconds, and two scans five seconds apart were identical.

Three facts fell out of these stacks:

1. **The ring.** The dialog's worker needs the GUI thread to pump a plain Win32 message (`EnableWindow` on the owner window); the GUI thread is parked inside a COM-only wait (`CoWaitForMultipleHandles`) that does not dispatch ordinary window messages. Neither side can proceed.
2. **The GUI thread's stack contained no COMDLG32 frames at all.** In a healthy STA, `IFileDialog::Show` runs the dialog *on the calling thread*. Ours didn't: the dialog machinery lived on another thread while the caller waited on the remoted call.
3. **None of our own frames appeared on either stack** — no emulator code, no locks (the WCT node for the GUI thread carried no mutex or critical section). Our first written-down "root cause" — a wrapper-lock protocol imbalance we had honestly flagged as unproven — was innocent, and the stacks are what killed it.

One debugging nugget worth its own sentence: **automation could not trigger this bug**. Keyboard-driven dialog confirmation never reproduced it across many cycles; a human clicking the dialog's Open button with the mouse did, within two cycles. We eventually ran all decisive reproductions as *human operates, machine records*.

## Hypothesis 1 — our own heavy work inside the dialog's unwind window (falsified)

Our ROM-open handler did the suspicious thing every desktop app has shipped at some point: the moment `dialog.exec()` returned, it synchronously closed the previous game and loaded the next one — heavy, non-pumping work on the GUI thread:

```cpp
ret = dialog.exec();
// ... read selectedFiles() ...
FCEU_WRAPPER_LOCK();
CloseGame();
LoadGame(filename.toStdString().c_str());
FCEU_WRAPPER_UNLOCK();
```

We deferred the load out of the dialog's call stack entirely:

```cpp
QTimer::singleShot(0, this, [this, filename] {
    FCEU_WRAPPER_LOCK();
    CloseGame();
    LoadGame(filename.toStdString().c_str());
    FCEU_WRAPPER_UNLOCK();
});
```

This is correct hygiene regardless — but the deadlock persisted with byte-identical stacks. The deferred load hadn't even been *posted* at hang time. The ring did not need us.

## Hypothesis 2 — wrong COM apartment on the main thread (falsified with probes)

A sibling project's freeze (BeeWare's `briefcase` issue #930) was caused by the main thread's COM being initialized with the wrong threading model before `main()` even ran. With the caller in the wrong apartment, `IFileDialog::Show` gets remoted to an internal STA host thread — **exactly** the topology our stacks showed.

So we instrumented the apartment state directly, with a probe that classifies `CoInitializeEx`'s answer:

```cpp
HRESULT hr = CoInitializeEx(NULL, COINIT_APARTMENTTHREADED);
// S_OK               -> thread had NO apartment
// S_FALSE            -> already STA
// RPC_E_CHANGED_MODE -> already MTA
if (hr == S_OK) CoUninitialize();
fprintf(stderr, "APTPROBE tid=%lu %s => 0x%08lX\n", ...);
```

Probe points: process entry, after `QApplication` construction, after `SDL_Init(SDL_INIT_VIDEO)`, and before/after **every** dialog open. Result across a full non-hanging session: `NO-APARTMENT` at entry (normal), `STA(S_FALSE)` at every other point, every time. Qt does `OleInitialize` on the GUI thread, and nothing in our process flipped it. Falsified.

## The accident: the instrumentation stopped the bug

Then the bug simply **stopped reproducing** on the probe build. Our operator — who had been reproducing it on demand for two days — flagged it: *"did you change anything?"*

The only delta between the hanging build and the quiet one was the probe. And the probe had one behavioral quirk: it called `CoInitializeEx(NULL, COINIT_APARTMENTTHREADED)` before every dialog open but balanced the result **only on `S_OK`**. On a thread that is already STA, `CoInitializeEx` returns `S_FALSE` — which per the COM contract should still be paired with `CoUninitialize`. Ours wasn't. Every dialog open silently left one extra, unreleased STA reference on the GUI thread.

## Controlled experiments

Four builds, same machine, same operator, same ROMs, same config:

| Build | Extra STA reference per dialog open | Outcome |
|---|---|---|
| **B** — release code | none | hang within 1–2 cycles (five independent observations, including the original field report) |
| **A** — probe, unbalanced | +1, **kept** (twice per open: before and after exec) | 4 opens, no hang |
| **C** — probe, balanced | +1 then −1 → **net 0** | no hang for 5+ cycles, then hung |
| **D** — final shim | +1, **kept** | 14 opens, no hang |

Reading the table:

- **A/D vs B**: 18 consecutive dialog opens across two sessions without a single hang, against five independent observations of a ≤2-cycle hang. Under the same distribution that's roughly a 0.1% coincidence.
- **C vs B**: net reference counts are *identical*, yet C survived meaningfully longer. This **falsified our favorite mechanism** — "the dialog implementation drops caller-side apartment references; the count reaches zero; the STA is torn down; the next `Show()` gets remoted" — or at least proves it is not the whole story, because a transient balanced pair near the dialog also shifted the odds.
- We therefore shipped the fix with the inner mechanism only partially understood, on the strength of the statistics and a worst-case argument: the shim cannot make anything worse (it is one extra integer on a reference count), and it was the only variant that eliminated the hang.

## The fix

```cpp
{
    // BUG-V205-03: hold one EXTRA reference on the GUI thread's STA for
    // the lifetime of the native dialog -- deliberately NOT balanced
    // with CoUninitialize.
    //
    // On Windows 11 the modern common file dialog (windows.storage.dll)
    // can end up running its machinery on an internal host thread instead
    // of the caller's STA; its close-time EnableWindow(owner) then becomes
    // a cross-thread SendMessage that the GUI thread -- parked inside the
    // remoted Show() in a COM-only wait -- never pumps. Permanent mutual
    // deadlock.  Holding one extra STA reference keeps the caller's
    // apartment alive and the dialog on the calling thread.
    CoInitializeEx(NULL, COINIT_APARTMENTTHREADED);
}

ret = dialog.exec();
```

That is the entire fix: one unbalanced `CoInitializeEx`, taken before each native dialog, held for the life of the process.

Notes on the shape:

- The tested builds held the extra reference **twice** per open (probes ran before and after exec); the shipped fix holds it **once**, taken before exec — the same protection with half the bookkeeping.
- Each open leaves one more unit on the STA reference count. There is no resource behind that integer, and OLE does not require the count to reach zero at process exit, so the "leak" is pure bookkeeping.
- We kept the config escape hatch: `SDL.UseNativeFileDialog=0` routes to Qt's own widget dialog with no COM machinery at all — still the right move for anyone who would rather not carry the shim.
- Scope: applied to the two dialog paths we could actually exercise in experiments (ROM open, NSF open). The app's other native-dialog call sites (state save/load, cheat import, …) are candidates for the same shim and are tracked as follow-ups.

## What we still don't know

- The precise mis-management inside `windows.storage.dll`: why the caller's STA stops hosting the dialog after a close/open cycle, and why a transient balanced `CoInitializeEx`/`CoUninitialize` pair shifts the probability at all (C's leg).
- Whether Windows builds other than 26100 behave the same way, and whether the classic `GetOpenFileNameW` path is immune (likely, but untested here).
- Whether Microsoft considers any of this a bug. We did not find a public fix or advisory; the closest public analogue we found was BeeWare's issue — same freeze, different poisoning, same class of *instrumentation-reveals-the-apartment* debugging.

## The toolkit, so you can do this too

- **Responsiveness probe**: `SendMessageTimeoutW(hwnd, WM_NULL, 0, 0, SMTO_ABORTIFHUNG, timeout, &res)` every 250 ms from a watcher process; a hung GUI thread stops answering within the timeout.
- **Wait Chain Traversal**: `OpenThreadWaitChainSession` — note that the `Flags` argument must be `0`; passing `WCTP_OPEN_ALL_FLAGS` returns `ERROR_INVALID_PARAMETER`.
- **Raw stack scan**: `ReadProcessMemory` the target thread's stack and list every pointer that lands inside a loaded module, printed as `module+offset` — *deliberately not* using the unwinder, which produces confident garbage when symbol resolution isn't configured. Resolve the offsets against your own copies of the same DLLs (RVAs are identical across processes).
- **Keep the hung process alive.** Two snapshots ten seconds apart upgrade "probably stuck" to "frozen": compare context-switch deltas and stack identity.
- **Automate what you can, hand the trigger to a human when you must.** Our recorder captured everything automatically, but the reproducible trigger was a human mouse click on the dialog's Open button; keyboard automation never hit it in dozens of cycles.

## Lessons

1. **"It stopped reproducing" is data.** When a bug stops reproducing after a "diagnostic-only" change, treat the instrument as a suspect — this time, the instrument was the fix.
2. **Kill hypotheses with single-variable experiments — and include a leg that should move the outcome in a *predicted direction*.** Our C build was exactly that mutation leg; its result falsified the mechanism we liked best and forced the honest "partially understood" label on the fix.
3. **The absence of your own frames in a stack is evidence.** It relocated the entire ring into the OS's dialog implementation and told us to stop auditing our own locks.
4. **Two byte-identical stacks from independent repros upgrade a story into a fact.** One stack is an anecdote; the second one is a ring.
5. **Don't flip user-facing defaults on the first hypothesis that survives.** We were one approval away from making the non-native dialog the default. The ladder found a real fix instead.
6. **Ship the shape you measured.** The final shim is deliberately the unbalanced form that survived 18 consecutive opens, not the theoretically tidier balanced form that experiment C showed to be weaker.

*Investigated and fixed in the FCEUX11 project (a Windows-focused FCEUX fork), November 2026. The Windows-side behavior was observed on Windows 11 build 26100 with the modern common file dialog (`windows.storage.dll` / `COMDLG32` / `IFileDialog`), a Qt 6 front end, and a single-threaded-apartment GUI thread.*