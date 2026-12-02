# SecureOS

**A security-oriented, clean-slate operating system for x86-64 · v1**

![SecureOS poster](SecureOS%20Poster-1.png)

SecureOS is an operating-system kernel developed from scratch as a research operating system. It explores how a modular operating system can incorporate memory protection, privilege separation, and fault containment into its core architecture instead of treating security as a collection of optional add-ons.

SecureOS has been developed and validated in **QEMU** and has also been tested on **real hardware**, where it boots and operates normally. Version **1 (v1)** brings together the core kernel architecture and the user-space execution environment: memory management, scheduling, system calls, persistent storage, keyboard input, and framebuffer output work together to support statically linked applications running in ring 3.

> **Project status:** SecureOS v1 is a functional research operating system. It is not positioned as a production-ready security platform; its implemented capabilities, current scope, and planned extensions are described separately below.

---

## Table of Contents

- [Goals](#goals)
- [Highlights](#highlights)
- [Architecture](#architecture)
- [Security model](#security-model)
- [Repository layout](#repository-layout)
- [Building](#building)
- [Running in QEMU](#running-in-qemu)
- [Using the system](#using-the-system)
- [Current scope and implementation boundaries](#current-scope-and-implementation-boundaries)
- [Future work](#future-work)
- [Contributions](#contributions)

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a detailed, subsystem-by-subsystem walkthrough (boot sequence, memory management, scheduling, syscalls, storage, console/keyboard/graphics, networking status, and test coverage).

## Goals

SecureOS was created to investigate whether a clean-slate kernel can provide a coherent and extensible foundation for operating-system research while keeping its implementation understandable and modular.

The main goals are to:

1. Build a bootable 64-bit operating system with a controlled firmware-to-kernel handoff.
2. Implement physical and virtual memory management, including demand paging.
3. Provide isolated process address spaces and a preemptive thread scheduler.
4. Expose kernel services through a defined user-to-kernel system-call interface.
5. Support persistent files and ordinary compiled C applications.
6. Enforce foundational memory and privilege protections in the kernel architecture.
7. Keep subsystem boundaries clear so that future capabilities can be added incrementally.

## Highlights

- **x86-64 kernel:** boots through a UEFI/GRUB/Multiboot2 path and enters 64-bit long mode.
- **Higher-half layout:** the kernel uses a higher-half virtual address layout and a direct physical-memory map.
- **Layered memory management:** bootstrap memory discovery, bitmap tracking, a buddy frame allocator, four-level paging, virtual regions, demand paging, and a slab-backed kernel heap.
- **Protected execution:** independent process address spaces, ring-3 application execution, separate user and kernel stacks, and controlled privilege transitions.
- **Preemptive scheduling:** timer-driven scheduling, context switching, sleep queues, and blocking keyboard reads.
- **ELF64 loading:** validates executable metadata and creates file-backed mappings for statically linked applications.
- **System calls:** a bounded dispatcher entered through software interrupt vector `0x80`.
- **FAT32 storage:** IDE PIO-backed block access and basic file and directory operations.
- **User-space C runtime:** newlib integration and a collection of C applications, including a Doom port used as a broad integration workload.
- **Text and graphics I/O:** serial diagnostics, a framebuffer console, interrupt-driven keyboard input, and a user-space framebuffer presentation interface.

## Architecture

SecureOS is a monolithic kernel: core services such as memory management, scheduling, interrupt handling, executable loading, and filesystem operations execute in kernel space. User applications execute with reduced privilege and request kernel services through the system-call boundary.

```text
+------------------------------------------------------+
|                  User applications                   |
|       C utilities, tests, interactive programs       |
+------------------------------------------------------+
|              Newlib / user-space runtime             |
+------------------------------------------------------+
|             System-call ABI (int 0x80)               |
+------------------------------------------------------+
|                    Kernel (ring 0)                   |
|                                                      |
|  Process & thread manager       Scheduler            |
|  ELF loader                     Interrupt handlers   |
|  Virtual memory                 FAT32 / block I/O    |
|  Physical memory & heap         Console / input      |
+------------------------------------------------------+
|                 x86-64 architecture                 |
|       Paging | GDT | IDT | TSS | PIT | PIC           |
+------------------------------------------------------+
|              GRUB / Multiboot2 / UEFI                |
+------------------------------------------------------+
|                     Hardware                         |
+------------------------------------------------------+
```

The key integration path is:

1. The bootloader loads the kernel and supplies Multiboot2 information.
2. The kernel establishes its permanent paging layout and initializes physical memory management.
3. The virtual-memory manager creates process address spaces and records virtual regions.
4. The ELF loader validates an executable and creates file-backed regions and a user stack.
5. The scheduler dispatches the new thread and enters ring 3.
6. Page faults materialize demand-paged memory as the application accesses it.
7. Applications use system calls for file I/O, timing, keyboard input, memory growth, process exit, and graphics presentation.

## Security model

Security in the current implementation is primarily enforced through processor privilege levels and memory-management rules.

| Mechanism | Purpose |
|---|---|
| Ring-3 user execution | Runs applications at a lower privilege level than the kernel. |
| Independent process address spaces | Separates user mappings between processes. |
| Supervisor-only kernel mappings | Prevents ring-3 code from directly accessing kernel pages. |
| NX protection | Prevents execution from pages not marked executable. |
| W^X-oriented page permissions | Keeps writable data separate from executable code where mappings are established. |
| CR0.WP write protection | Enforces read-only page permissions during supervisor execution. |
| User-pointer validation | Checks application-provided buffers and strings before kernel access. |
| ELF validation | Rejects malformed executable metadata and out-of-range segments. |
| Zero-filled anonymous pages | Prevents newly allocated anonymous memory from exposing stale frame contents. |
| User-fault containment | Terminates a faulty user process instead of automatically halting the entire kernel. |
| Separate user/kernel stacks | Keeps privileged exception and interrupt handling on a kernel-controlled stack. |

These are meaningful low-level protections, but they do not make SecureOS a production security platform — see [Current scope](#current-scope-and-implementation-boundaries) below for what's not yet implemented.

## Repository layout

The repository is organized around the kernel source, architecture-specific code, shared headers, boot assets, user applications, and supporting material. The build rules identify the following key paths:

```text
SecureOS/
├── assets/
│   └── elf_tests/          # Hand-written ring-3 ELF test programs
├── backups/                # Development backups
├── docs/                   # Project documentation
├── hdr/                    # Shared kernel and ABI headers
├── src/
│   ├── boot/
│   │   └── grub/           # Multiboot2 entry, GRUB config, linker script
│   ├── arch/
│   │   └── x86_64/         # Interrupt/context-switch assembly and CPU setup
│   ├── kernel/
│   │   ├── core/           # Kernel entry, console, serial, shell, framebuffer
│   │   ├── interrupts/     # Exception, keyboard, PIC, syscall handling
│   │   ├── mm/
│   │   │   └── alloc/      # PMM, buddy, slab, heap, VMM
│   │   ├── fs/             # Block device, IDE PIO, FAT32, TAR, filesystem calls
│   │   └── proc/
│   │       ├── ds/         # Process and thread data structures
│   │       ├── loader/     # ELF loader
│   │       └── sched/      # Scheduler, queues, context management
│   └── userland/
│       ├── apps/           # User-space applications
│       └── libc_glue/      # Newlib syscall/runtime adaptation
├── Makefile                # Kernel, userland, disk-image and ISO build rules
└── README.md
```

The exact contents may evolve. The Makefile is the authoritative reference for the source files included in the active build.

## Building

### Host requirements

The build is driven by GNU Make and uses a freestanding GCC toolchain, NASM, GNU binutils, and GRUB's ISO-generation utilities. Running the system requires QEMU. The UEFI run targets also require OVMF firmware files.

On a Debian/Ubuntu-based host, the following package set covers the tools referenced by the build rules on a typical installation:

```bash
sudo apt update
sudo apt install build-essential gcc binutils make nasm grub-common grub-pc-bin \
  grub-efi-amd64-bin xorriso mtools dosfstools qemu-system-x86 ovmf curl
```

Package names and OVMF firmware paths can vary by distribution. The Makefile defaults to:

- `/usr/lib/grub/x86_64-efi` for GRUB's x86-64 EFI modules.
- `/usr/share/OVMF/OVMF_CODE_4M.fd` for UEFI firmware code.
- `/usr/share/OVMF/OVMF_VARS_4M.fd` for the writable UEFI variables template.

If your distribution installs these files elsewhere, override the corresponding Make variables when invoking `make`.

### Clone and build

```bash
git clone https://github.com/hoarah-loux/SecureOS.git
cd SecureOS
make
```

The default target (`make`) builds the kernel and bootable ISO at the repository root:

```text
secureos-uefi.iso
```

The intermediate objects and staged ISO tree are placed under `src/boot/build/`. The QEMU run targets additionally build userland applications and a FAT32 disk image.

### Clean build artifacts

```bash
make clean
```

This removes the generated build directory and ISO. It does not remove source files.

## Running in QEMU

### UEFI boot (recommended path)

```bash
make run-uefi
```

This target builds the userland applications and FAT32 disk image if needed, then launches `qemu-system-x86_64` with OVMF firmware, the generated ISO, the FAT32 disk image, and 2 GiB of guest memory.

The FAT32 image includes the Doom data file. If `assets/DOOM1.WAD` is absent, the Makefile downloads the expected shareware v1.9 file and verifies its SHA-256 checksum before using it. The WAD is not committed to the repository.

### UEFI boot with serial output

```bash
make run-uefi-serial
```

This redirects the guest serial port to the host terminal and is useful for observing boot diagnostics and kernel test output.

### Default QEMU run

```bash
make run
```

This starts QEMU with the generated ISO and FAT32 disk image using the default firmware configuration.

### Debug with GDB

```bash
make run-debug
```

The debug target starts QEMU paused with a GDB stub enabled (`-s -S`). In another terminal, connect with:

```bash
gdb
(gdb) target remote :1234
```

Use the kernel ELF and available debug symbols when setting breakpoints. The exact GDB executable/target configuration may need adjustment for your local toolchain.

## Using the system

After boot, SecureOS presents its kernel shell. The shell provides filesystem and process-launching functionality. The report describes support for filesystem inspection and modification commands and launching executable paths prefixed with `./`.

The userland application set includes utilities and test programs for standard output, file operations, dynamic allocation, timing, keyboard input, framebuffer presentation, and fault handling. A Doom port is included as a demanding integration workload that exercises several of these interfaces together.

The exact command list and available application filenames are determined by the applications copied into the FAT32 image during the current build. Use the shell's built-in help, if available in the checked-out revision, to inspect commands rather than assuming a fixed command set.

## Current scope and implementation boundaries

SecureOS v1 focuses on a coherent, working kernel and user-space environment. The items below describe capabilities that are outside the current v1 scope or are present in the source tree but are not yet part of the active runtime. They are not a list of general project shortcomings; several are natural next steps for an operating system that is being developed incrementally:

- **Single-processor execution:** v1 uses one active CPU. SMP bring-up, inter-processor coordination, and multiprocessor scheduling are the immediate next milestone.
- **Limited process-control API:** there is no complete Unix-style `fork`, `exec`, and `wait` model; some conventional calls remain stubs.
- **Static executables:** dynamic linking, shared libraries, and full position-independent executable support are not available in the described runtime.
- **Synchronous storage:** IDE PIO uses polling and can occupy the processor during transfers; asynchronous DMA and interrupt-driven completion are future improvements.
- **FAT32 constraints:** no journaling, filesystem ACLs, encryption, or robust crash-recovery mechanism is provided.
- **Networking not active end-to-end:** protocol and driver code exists but is not integrated into the active kernel path.
- **Incomplete higher-level security services:** authentication, identities, capabilities, auditing, sandboxing, full ASLR, and active network filtering are not implemented as a complete system.
- **Test automation:** subsystem tests exist, but a unified automated regression and metrics framework remains incomplete.

SecureOS remains a research and educational operating system rather than a hardened general-purpose platform. The current security mechanisms should be understood in the context of the features listed here; they are not a guarantee of protection against malicious code or real-world attacks.

## Future work

The next stage of development extends the v1 foundation while preserving its existing kernel, memory, scheduler, and filesystem abstractions.

The immediate priority is **symmetric multiprocessing (SMP)**: bringing up application processors, per-CPU state, synchronization primitives, inter-processor interrupts, and per-CPU scheduling to evolve the current single-CPU kernel into a coordinated multiprocessor one.

Beyond SMP, planned work includes a centralized automated test harness, kernel/memory-safety hardening, DMA-based storage I/O, richer process-control interfaces (`fork`/`exec`/`wait`), connecting the existing networking stack to the active kernel path (plus TCP and IP fragmentation/reassembly), concrete security-monitoring services, and continued hardware-compatibility validation.

## Contributions

- **Hoarah Loux:** bootloader, physical/virtual memory management, heap, process management, user space, and interrupt handling.
- **5pky:** filesystem, physical memory management, user space, interrupt handling, shell, and system-call interface.
- **FalconABD:** networking stack and user space.
- **TheWmountain:** networking stack and user space.

---

*SecureOS is a research project. Its security mechanisms are experimental and should not be interpreted as a guarantee of protection against malicious code or real-world attacks.*
