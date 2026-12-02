# SecureOS Architecture

Detailed subsystem documentation for SecureOS v1. The [README](../README.md) covers goals, building, and running the system; this document covers how the kernel works internally.

## Table of Contents

- [Boot sequence](#boot-sequence)
- [Memory management](#memory-management)
- [Processes, threads, and scheduling](#processes-threads-and-scheduling)
- [User space and system calls](#user-space-and-system-calls)
- [Storage and file system](#storage-and-file-system)
- [Console, keyboard, and graphics](#console-keyboard-and-graphics)
- [Networking status](#networking-status)
- [Testing and validation](#testing-and-validation)

## Boot sequence

The boot pipeline uses UEFI firmware, GRUB, and the Multiboot2 protocol. GRUB loads the kernel ELF image and prepares boot information, including the memory map and framebuffer details. A dedicated assembly entry path then establishes the processor state expected by the kernel.

At a high level:

1. UEFI firmware starts GRUB.
2. GRUB loads the SecureOS kernel and prepares Multiboot2 information.
3. The kernel entry stub disables interrupts, establishes an initial stack and GDT, and builds bootstrap paging structures.
4. The processor transitions into x86-64 long mode.
5. Early initialization clears BSS, validates boot information, and hands control to the C kernel entry point.
6. The kernel initializes memory management, interrupt handling, storage, process management, and the shell.

The initial page tables provide the mappings needed for the transition; the virtual-memory subsystem later constructs the permanent higher-half layout. Serial output is used for early diagnostics, with framebuffer output available after the display information has been initialized.

## Memory management

Memory management is divided into cooperating layers so that each stage can operate with only the facilities available at that point in boot.

### Physical memory

- **Bootstrap discovery and bitmap:** the kernel parses the Multiboot2 memory map, tracks usable frames, and reserves memory occupied by the kernel, boot information, and allocator metadata.
- **Buddy allocator:** runtime physical allocations use power-of-two blocks. Larger blocks can be split to satisfy requests, and compatible free buddies can be coalesced on release.
- **Direct physical map:** after the permanent address space is active, physical memory and paging structures can be accessed through a stable higher-half mapping.

### Virtual memory

The virtual-memory manager uses x86-64 four-level paging (PML4, PDPT, PD, and PT). It supports address-space creation, page-table traversal, mapping and unmapping, translation, and virtual-region metadata.

Each process receives its own page-table root. User mappings are process-specific, while the kernel's higher-half mappings are present in each address space with supervisor-only permissions. This lets the CPU enter the kernel from different processes without exposing kernel pages to ring-3 code.

### Demand paging

Virtual regions can be reserved before physical frames are allocated. When a process first accesses a valid but unmapped page, the page-fault handler:

1. Identifies the faulting address and access type.
2. Locates the owning process and matching virtual region.
3. Obtains a physical frame.
4. Initializes the page from its backing source (anonymous zero-filled memory or executable file data).
5. Installs the page-table mapping with the region's permissions.
6. Returns to the faulting instruction.

The implementation includes anonymous and file-backed demand paging, ELF segment mappings, demand-paged user stacks, and a reserved process heap arena.

### Kernel heap

A kernel heap is built over reserved virtual memory. Slab caches provide fixed-size allocation classes for frequently used kernel objects, while the physical allocator supplies the backing frames.

## Processes, threads, and scheduling

SecureOS separates resource ownership from schedulable execution:

- A **process** owns an address space, virtual-region metadata, executable backing, file descriptors, heap boundaries, and its collection of threads.
- A **thread** owns the saved processor context, instruction and stack pointers, kernel and user stacks, scheduling state, and floating-point/SSE state.

The scheduler is preemptive and driven by timer interrupts. It maintains runnable and waiting states, supports sleeping until a deadline, and wakes blocked keyboard readers when input arrives. Blocking operations do not need to spin continuously while waiting for an event.

Context switching preserves the processor state needed to resume a thread, switches to the owning process's address space, and updates the Task State Segment's kernel-stack pointer for privilege transitions. The scheduler and surrounding architecture provide a foundation for multiprocessor support. SecureOS v1 currently operates with one active processor; bringing up and coordinating multiple processors is the next immediate development milestone.

User-mode faults, such as invalid memory accesses and protection violations, are attributed to the offending process and routed through process termination. Kernel-mode faults remain fatal because continuing after corruption of privileged state cannot be assumed safe.

## User space and system calls

SecureOS loads statically linked ELF64 applications and starts them in ring 3. The loader validates the ELF header, program-header table, segment bounds, entry point, and relevant alignment constraints before creating mappings. Segment permissions are derived from ELF flags. The executable remains available as backing storage while file-backed pages may still need to be loaded.

### System-call ABI

Applications enter the kernel through software interrupt vector `0x80`. The system-call number is passed in `RAX`; arguments are passed in `RDI`, `RSI`, `RDX`, `R10`, `R8`, and `R9`; and the result is returned in `RAX`.

The dispatcher checks the requested number against a bounded dispatch table. User pointers are treated as untrusted and validated before kernel code reads or writes application memory.

The implemented interface includes services for:

- File open, read, write, close, and seek operations.
- Keyboard input, including raw input support.
- Process termination.
- Anonymous and file-backed memory mapping.
- Program-break/heap growth.
- Time retrieval and sleeping.
- Framebuffer presentation.

Some conventional process-control interfaces remain stubs or are not exposed through the ordinary syscall table. In particular, SecureOS does not currently provide the full Unix `fork`/`exec`/`wait` process model.

### C runtime

The user-space startup code establishes the required ABI stack alignment, initializes runtime state, invokes constructors, calls `main()`, and routes termination through the kernel. A newlib adaptation layer connects standard C library operations to SecureOS services, including formatted output, file operations, heap allocation, time functions, and process exit.

The runtime is intentionally small. Executables are statically linked; dynamic linking is not supported, and argument/environment setup is limited.

## Storage and file system

Persistent storage is accessed through a block-device abstraction backed by an IDE PIO driver. The active filesystem path uses FAT32.

The FAT32 implementation validates volume metadata and supports:

- Mounting and volume-geometry validation.
- Root and nested-directory traversal.
- Path resolution and directory listing.
- File creation and opening.
- Reading, seeking, writing, and appending.
- Truncation and deletion.

Each process has its own descriptor table. Standard input, output, and error occupy reserved entries, and the loader retains a protected descriptor for the executable while demand-paged file-backed regions may still need it.

The repository also contains TAR-related support, but FAT32 on the IDE-backed path is the active persistent filesystem described by the project report. The current storage driver uses synchronous polling-based PIO rather than asynchronous DMA-based I/O.

## Console, keyboard, and graphics

### Console and diagnostics

SecureOS provides serial output for early boot and kernel diagnostics, alongside a framebuffer-based console. The console supports character rendering, cursor movement, line wrapping, backspace, scrolling, and configurable colors.

### Keyboard

Keyboard input is interrupt-driven. The kernel collects scan codes, buffers input, and supports cooked character input as well as raw key events for applications such as games. Foreground ownership prevents unrelated processes from consuming another application's keyboard input. Blocking reads put the caller to sleep until input arrives.

### Framebuffer presentation

Applications draw into a user-space pixel buffer and request presentation through a system call. The kernel validates the dimensions and buffer range, then copies and scales the image into the privileged framebuffer. Applications do not receive direct access to the physical framebuffer mapping.

## Networking status

The source tree contains a layered networking implementation, including an RTL8139 driver and Ethernet, ARP, IPv4, ICMP, and UDP components. The code includes packet validation, address resolution, checksums, and callback-based UDP receive handling.

**Important:** the project report's source review states that this networking code is not connected to the active kernel build and initialization path, and that no user-space socket/datagram syscall interface is present. Therefore, the current booted configuration should not be described as providing working end-to-end networking. TCP, IP fragmentation/reassembly, and network security services are also absent.

## Testing and validation

The project report documents targeted tests across subsystem and integration boundaries, including:

- Physical frame allocation, release, and reuse.
- Virtual-address translation and higher-half mappings.
- FAT32 mount validation, path resolution, file reads, and write/append/seek/truncate/delete cycles.
- System-call dispatch validation and invalid-call handling.
- ELF loading and ring-3 entry.
- Timer-driven preemption and interleaved process progress.
- Demand-paged user stacks and file-backed executable mappings, including BSS zero-fill.
- SSE/x87 state preservation across context switches.
- Monotonic time and sleep/wake-up behavior.
- Invalid-pointer handling and user-process fault containment.
- Keyboard delivery and framebuffer presentation.
- Larger user-space workloads, including Doom.

Much of the current validation is observed through serial diagnostics and application output. The report notes that a centralized automated regression harness with reproducible pass/fail records across emulator configurations remains future work.
