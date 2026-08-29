# KeionsOperation — Design Doc

**Status:** Pre-implementation (toolchain setup in progress)
**Stack:** C (freestanding) · x86 · NASM · GRUB/Multiboot2 · QEMU + real hardware validation

---

## 1. What We're Building & Use Case

KeionsOperation is a minimal operating system kernel, written in C, that boots directly on x86 hardware (via QEMU for development, and a real machine via USB for validation) with no OS underneath it. It is not a general-purpose OS for daily use — it has no filesystem, GUI, or app support. Its purpose is to demonstrate, from first principles, the core responsibilities every operating system has: managing the CPU, memory, and hardware I/O on behalf of running code.

**Primary use case:** a resume/portfolio project that proves hands-on, from-scratch systems programming ability — the kind of low-level understanding that's normally hidden behind a full OS — plus the engineering discipline to test, debug, and instrument that work rather than just make it boot once and stop.

**Explicit non-goals:** networking, GUI, multi-core (SMP) support, a real filesystem, user-mode process isolation. Naming these outright is itself a design decision worth being able to explain.

---

## 2. Why This Architecture / Why We're Starting Here

- **Why C:** C is the language nearly all OS-dev learning material (the OSDev wiki, the Linux kernel itself) is written in, giving direct hardware control with no runtime getting in the way. It's also the most universally recognized systems language for resume purposes — an interviewer needs no extra context to evaluate it. (We considered Rust; its main advantage — memory safety — is diluted at the kernel level anyway, since raw pointers, port I/O, and inline assembly all require dropping into unsafe territory regardless of language. C avoids fighting a borrow checker while also learning entirely new concepts like interrupts and paging for the first time.)
- **Why bare-metal with real-hardware validation, not QEMU-only:** anyone can get code running in an emulator. Booting on real hardware forces correctness that emulators sometimes paper over (timing, real device quirks), and it's a stronger, more concrete claim to make in an interview.
- **Why we start with boot + minimal kernel first:** nothing else is possible until the CPU is reliably executing our code and we can get feedback out (via screen or serial). This is also the phase with the least conceptual surface area — it's the right place to get comfortable with the toolchain (cross-compiler, linker script, GRUB) before adding CPU-level complexity on top.
- **Why interrupts/exceptions come before memory management:** a working exception handler (specifically a double-fault handler on its own stack) is what turns a bug from "silent reboot with zero information" into "a diagnosable error." We want that safety net in place *before* we start doing memory management, which is exactly where subtle bugs are most likely to appear.
- **Why memory management comes before multitasking:** multitasking requires giving each task its own stack and managing that memory safely. Attempting a scheduler before memory management is solid would mean debugging two hard problems (memory corruption and race conditions) at once, with no way to tell which one caused a given failure.
- **Why telemetry is last, not first:** structured logging only has value once there are real kernel events (exceptions, faults, task switches) worth logging. Building it early would mean instrumenting code that doesn't exist yet.

---

## 3. Tech Stack

| Component | Choice | Why |
|---|---|---|
| Language | C (freestanding, `-ffreestanding`, no hosted standard library) | Direct hardware control, industry-standard, most reference material available |
| Assembly | NASM | Needed for the boot entry stub, ISR entry points, and context-switch code — the small handful of things C genuinely cannot do |
| Cross-compiler | `i686-elf-gcc` (built via a cross-compiler build script, typically inside WSL on Windows) | A normal Windows/Linux-targeting compiler can't produce freestanding kernel code correctly |
| Bootloader | GRUB, via the Multiboot2 spec | Handles the real-mode → protected-mode transition for us, so we can focus on kernel logic rather than hand-rolling every step of the boot process for v1 |
| Build system | Makefile | Standard for this kind of project, full manual control over compile/link flags |
| Dev emulator | QEMU (`qemu-system-i386`) | Fast iteration loop, supports GDB attachment |
| Debugger | GDB attached to QEMU (`-s -S`) | Breakpoints and memory inspection during interrupt/paging bugs |
| Hardware validation | USB boot via Rufus (Windows) | Periodic real-hardware checkpoints, not the primary dev loop |
| Version control | Git + GitHub | Sync between PC and laptop, portfolio visibility |
| Telemetry | Hand-written serial (UART) driver → structured log lines → host-side parser | No crate/library handles this for us in C — we write the driver ourselves, which is more learning, not less |

*A deliberate scoping decision: GRUB handles the bootloader for v1, rather than us hand-writing a boot sector in raw assembly. Writing a bootloader from scratch is a legitimate and deep learning exercise, but combined with everything else already in scope (memory management, multitasking), it risks weeks stuck before any "real" kernel code exists. It's flagged here as an optional stretch goal, not a v1 requirement.*

---

## 4. How — Implementation Plan, Failure Handling, and Verification

### Phase 1 — Minimal Bootable Kernel
- **Build:** NASM boot stub with a Multiboot2 header, jumping into a C `kernel_main()`; text output to the VGA buffer; a panic/halt routine.
- **Expected roadblocks:** linker script mistakes (wrong entry point/section layout), GRUB failing to recognize the Multiboot header, immediate triple-faults from bad initial CPU state.
- **Debugging approach:** QEMU's `-d int` flag logs every CPU exception/reset to the terminal — this is the first tool to reach for on any unexplained reboot. `objdump -d` to inspect what the compiled binary actually contains when behavior doesn't match the source.
- **Completion criteria:** boots identically on QEMU and on real hardware via USB, with visible text output.
- **Verification:** documented, reproducible QEMU launch command as the baseline test; visual confirmation on real hardware as the milestone checkpoint.

### Phase 2 — CPU Exceptions & Interrupts
- **Build:** GDT, IDT, ISR stubs (NASM) + C-side handlers, a dedicated exception stack via the TSS for double faults, PIC remapping, timer and keyboard IRQ handlers.
- **Expected roadblocks:** incorrect IDT gate flags causing silent failures, triple-faults from an unhandled double fault, keyboard scancode-to-character mapping bugs.
- **Debugging approach:** GDB attached to QEMU, single-stepping through ISR entry to confirm the CPU state at fault time matches expectations.
- **Completion criteria:** a deliberate breakpoint exception is caught and logged without halting; a deliberate double fault is caught (not a triple-fault reboot); keyboard input is echoed; timer IRQs fire at a measurable rate.
- **Verification:** a debug build path that deliberately triggers each exception type, with the handler logging which exception fired over serial — this becomes your first real automated-ish check rather than "watch the screen and hope."

### Phase 3 — Memory Management
- **Build:** parse the memory map GRUB provides, a physical frame allocator, paging, a kernel heap allocator (`kmalloc`/`kfree`).
- **Expected roadblocks:** misaligned page tables, off-by-one errors in the frame allocator, heap corruption from bad free-list bookkeeping.
- **Debugging approach:** guard/canary values around heap blocks to catch corruption early; GDB memory inspection; serial-dumping the parsed memory map to sanity-check it against what QEMU reports.
- **Completion criteria:** an alloc/free stress loop runs for many iterations with no corruption; a deliberate invalid memory access produces a page-fault handler report (faulting address, not a silent crash); an out-of-memory condition is handled predictably.
- **Verification:** a scripted stress test, results captured over serial and checked for corruption markers. *This phase will likely produce your best "how it broke and how I found it" interview material — allocator and paging bugs are classic hard-to-reproduce failures.*

### Phase 4 — Multitasking
- **Build:** task control blocks, a hand-written context switch (NASM), a timer-interrupt-driven round-robin scheduler.
- **Expected roadblocks:** incomplete register save/restore corrupting task state, stack overflows between tasks, race conditions between the timer ISR and the switch code itself.
- **Debugging approach:** serial-logged task IDs and tick counts to visually confirm real interleaving; GDB watchpoints on stack pointers to catch corruption at the moment it happens, not after.
- **Completion criteria:** two or more tasks demonstrably interleave; a task survives being preempted mid-execution with no corrupted state; a sustained multi-minute run shows no crashes.
- **Verification:** a sustained-run test, serial log reviewed for anomalies (missed switches, corrupted task IDs, drift in expected timing).

### Phase 5 — Telemetry Layer
- **Build:** a hand-written serial (UART) driver emitting structured log lines (tick count, event type, context) for every exception, fault, and task switch from Phases 2–4; a host-side script that parses that stream into something queryable (SQLite + a small dashboard, or a real cloud logging target if you want that story for interviews).
- **Why it matters:** this is what turns "I built an OS" into "I built an OS with observability" — a rarer, more senior-sounding claim, and a natural place to cite real numbers (task-switch latency, fault frequency).
- **Completion criteria:** every Phase 2–4 failure mode produces a structured log entry, not just a screen message.
- **Verification:** you can answer "how many page faults occurred in the last test run and why" from the log data alone, without re-reading source.

---

## 5. Resume Bullets (draft — revise as the project progresses)

These reflect the target end-state (through Phase 5). Consider a lighter "in progress" version until multitasking + telemetry are actually working.

- Designed and implemented a bare-metal x86 kernel in C from scratch — including a custom interrupt/exception system (GDT/IDT), physical and virtual memory management with a hand-written allocator, and a preemptive multitasking scheduler — validated on both QEMU and physical hardware via USB boot.
- Built a serial-based telemetry pipeline capturing kernel-level events (page faults, task switches, exceptions) to enable automated failure diagnosis and performance measurement throughout development.
