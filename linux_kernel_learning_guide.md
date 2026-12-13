# Linux Kernel Development: Study Guide

**Path:** MIT 6.1810 (xv6-riscv) as the backbone, plus your own kernel written from scratch, plus Linux bridge exercises.
**Created:** 2026-12-11

---

## 0. How to use this guide

You run three tracks side by side:

| Track | What it is | What it gives you |
|---|---|---|
| **A. MIT 6.1810 labs** | Extend the xv6 teaching kernel, one lab at a time | Solid OS concepts, auto-graded |
| **B. Your own kernel** | A RISC-V kernel written from an empty folder | The "built it from nothing" experience of the Udemy course (bootloader, heap, FAT16, ELF loader, shell) |
| **C. Linux bridge** | Read how Linux does the same thing, then write a small Linux module | Real Linux skills: modules, drivers, memory management, debugging, patches |

**Loop for every phase:**
1. Read the xv6 book chapter or lecture notes on the 6.1810 schedule page.
2. Do the MIT lab (Track A).
3. Build the matching milestone in your own kernel (Track B).
4. Read the Linux code that does the same job (Section 7 map).
5. Do the Linux exercise (Track C).

**Pace:** at about 8–10 hours a week, expect 6–8 months. Track A sets the pace; B and C can run one phase behind.

**Rules:**
- Don't look at lab solutions online. The struggle is the learning.
- In Track B, write the code yourself first. Read xv6 only when you're stuck, and don't copy it.
- Keep a journal: one paragraph per lab covering what broke, how you found it, and what you'd do differently.
- Use GDB from day one (`make qemu-gdb` in xv6, `-s -S` in QEMU).

---

## 1. Comparison: MIT 6.1810 vs Udemy "Developing a Multithreaded Kernel From Scratch!"

| Topic | Udemy (Daniel McCarthy, PeachOS) | MIT 6.1810 (xv6-riscv) |
|---|---|---|
| Architecture | x86, 32-bit (a separate Part 2 covers 64-bit long mode with a GUI) | **RISC-V 64-bit, Sv39 paging** |
| Starting point | Empty folder | Working xv6 kernel (about 6–7k lines) that you extend |
| Boot | You write a bootloader and switch from real mode to protected mode | QEMU loads the kernel; you read `entry.S` and `start.c` |
| Interrupts | IDT + PIC | `stvec` + PLIC (traps lab) |
| Paging | You implement it | Deeper: pgtbl, cow and mmap labs |
| Kernel heap | You write one † | Page allocator only (`kalloc.c`) |
| Processes and multitasking | Yes, one CPU | Yes, **several CPUs** |
| System calls | `int 0x80` † | `ecall` (syscall lab) |
| Disk driver | ATA, you write it | virtio, given; you read it |
| Filesystem | FAT16 | xv6's own logged filesystem; you extend it (fs lab) |
| ELF loader | You write it | You read `exec.c` |
| Keyboard | PS/2 keyboard driver | UART console |
| Network driver | None | **Intel E1000 with DMA rings (net lab)** |
| Locking and multi-core | No (as far as known) | Yes (lock lab) |
| Copy-on-write, mmap | No | Yes |
| Style | About 29.5 h of guided video | Lectures + book + auto-graded labs; harder, less hand-holding |
| Cost | About US$30 (Udemy discounts often) | Free |
| Teaches the Linux API | No | No |

† From the PeachOS code, not confirmed on the course listing.

**Verdict**
- MIT covers almost all of the Udemy course's concepts and goes further: multi-core, copy-on-write, mmap, and a real DMA driver.
- MIT does *not* give you the empty-folder experience, x86, or writing your own heap, ELF loader and FAT16. **Track B gives these back, on RISC-V.**
- Neither course teaches *Linux*. **Track C covers that.**

---

## 2. Where the MIT course falls short

### 2.1 Compared with the Udemy course (Track B fills these)

| Udemy topic | Status in xv6 | How you get it here |
|---|---|---|
| Bootloader; real → protected mode | QEMU loads xv6 for you | **B0.** On RISC-V the equivalent is the M-mode → S-mode switch (`mret`) |
| Building from an empty folder (toolchain, linker script, Makefile) | Already given | **B0** |
| IDT/GDT/PIC (x86 tables) | RISC-V uses `stvec` + PLIC | **B2** for the concepts. For x86 itself, use the OSDev wiki or the Udemy course (optional) |
| Kernel heap | Page allocator only | **B3** |
| Disk driver and "disk stream" | `virtio_disk.c` is given | **B7** |
| FAT16 | xv6 uses its own filesystem | **B8** |
| ELF loader | `exec.c` is given | **B9** |
| Keyboard driver | UART console is given | **B2/B10** (UART receive interrupt) |
| User programs, tiny libc, shell | Given (`user/ulib.c`, `user/sh.c`) | **B9–B10** |

### 2.2 Compared with real Linux kernel development (Track C fills these)

Priority: **Must** = needed for any Linux kernel or driver job. **Should** = expected after the basics. **Nice** = depends on your specialty.

| # | Topic | Coverage in xv6 | Priority | Covered by |
|---|---|---|---|---|
| 1 | Linux source tree, Kconfig/Kbuild, building and booting | None | Must | C0 |
| 2 | Loadable modules | None | Must | C1 |
| 3 | Driver model: bus/device/driver, `probe()`/`remove()`, `devm_*`, platform and PCI drivers | None | Must | C8, C9 |
| 4 | Device tree (how the kernel finds hardware) | None; xv6 hard-codes addresses in `memlayout.h` | Must on RISC-V/ARM | C9, B11 |
| 5 | Interfaces between user and kernel: char/misc devices, `file_operations`, `ioctl`, `mmap`, `copy_to/from_user`, procfs/sysfs/debugfs | Partial (xv6 syscalls, console) | Must | C3, C4 |
| 6 | Allocators at scale: buddy, SLUB, `vmalloc`, GFP flags, per-CPU data | Partial (one page free-list) | Must | Reading + C7 |
| 7 | Advanced memory management: page cache, folios, reclaim/swap, compaction and migration, huge pages, NUMA, **page pinning**, **`mmu_notifier`**, userfaultfd | Partial (cow/mmap give fault basics) | Must for accelerator work | C5, C6, C7 |
| 8 | **DMA API and IOMMU**: coherent vs streaming mappings, scatterlists, shared virtual addressing | net lab uses physical addresses directly | Must for drivers | C7, C8 |
| 9 | Interrupts in Linux: `request_irq`, threaded IRQs, softirqs, workqueues, top and bottom halves, MSI | Partial (PLIC, traps) | Must | C8, C10 |
| 10 | Concurrency and memory ordering: spinlocks (`_irqsave`), mutexes, atomics, barriers, **RCU**, per-CPU, preemption, lockdep | Partial (spinlocks and sleeplocks in lock lab) | Must | C10 |
| 11 | Scheduler: EEVDF fair class (since 6.6), RT and deadline classes, load balancing, cgroups | Minimal (round-robin) | Should | Reading |
| 12 | Time: jiffies, hrtimers, clockevents, tickless (`NO_HZ`) | Minimal | Should | C10 |
| 13 | VFS and block layer: superblock/inode/dentry/file objects, page cache, blk-mq | Partial (xv6 has no VFS layer) | Should | B8 + reading |
| 14 | Networking stack: `sk_buff`, NAPI, netdev | Tiny (net lab) | Nice | Reading the e1000 driver |
| 15 | Debugging: printk/dynamic debug, oops decoding, ftrace, perf, eBPF, KASAN/UBSAN/KCSAN, lockdep, kgdb, kdump | GDB only | Must | C11 |
| 16 | Testing: KUnit, kselftest | None | Should | C11 |
| 17 | Community process: mailing lists, patches by email, maintainers, review, coding style, release cycle, stable trees | None | Must (to contribute) | C12 |
| 18 | RISC-V platform: SBI/OpenSBI, ISA extension detection, starting harts, Sv39/48/57 | Partial (xv6 runs M-mode itself) | Should | B11, C0 |
| 19 | Rust in the kernel | None | Nice | Later |
| 20 | Security and containers: LSM, capabilities, namespaces, cgroups | None (xv6 has no users) | Nice | Later |
| 21 | Virtualization: KVM, virtio from the device side | None | Nice | Later |

---

## 3. Phase 0: setup (week 0)

### 3.1 Folder layout (suggestion)
```
~/kernel-learning/
  xv6-labs-<year>/     # Track A
  mykernel/            # Track B (your own git repo)
  linux/               # Track C: Linux source
  busybox/             # Track C: user space for the initramfs
  rootfs/              # Track C: initramfs staging
  modules/             # Track C: your out-of-tree modules
  notes/               # journal
```

### 3.2 Packages (Ubuntu)
You already have `riscv64-unknown-elf-gcc` and `riscv64-linux-gnu-gcc`. QEMU and gdb-multiarch are missing.
```bash
sudo apt install git build-essential gdb-multiarch qemu-system-misc \
     gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu \
     flex bison bc libssl-dev libelf-dev libncurses-dev cpio \
     device-tree-compiler dosfstools mtools
```

### 3.3 Track A: xv6
- Open the current year's 6.1810 site, then its *Tools* page and the first lab (util). The lab page gives the clone command (of the form `git clone git://g.csail.mit.edu/xv6-labs-<year>`).
- Check that it works: `make qemu`, then run `ls` in the xv6 shell. Quit with `Ctrl-a x`.
- Each lab lives on its own branch (`git checkout util`, then `syscall`, and so on). Test with `make grade`.

### 3.4 Track B: your kernel skeleton
Create `mykernel/` with only these files: `Makefile`, `kernel.ld`, `entry.S`, `start.c`, `uart.c`, `main.c`.

Run it with:
```bash
qemu-system-riscv64 -machine virt -bios none -kernel kernel.elf \
    -m 128M -smp 1 -nographic          # add -s -S to wait for GDB
```
See milestone B0 in Section 5 for what goes in each file.

### 3.5 Track C: build and boot Linux in QEMU
```bash
# 1. Kernel source: a recent stable or LTS release from kernel.org (tarball or git, --depth 1)
cd ~/kernel-learning/linux
export ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu-
make defconfig
./scripts/config -e DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT -e GDB_SCRIPTS -e FRAME_POINTER \
                 -e DEBUG_FS -e PROVE_LOCKING -e DEBUG_ATOMIC_SLEEP -e KASAN \
                 -e NET_9P -e NET_9P_VIRTIO -e 9P_FS -d RANDOMIZE_BASE
make olddefconfig
make -j"$(nproc)"                      # gives arch/riscv/boot/Image and vmlinux
# If an option didn't stick, check it in `make menuconfig`.

# 2. Busybox, built static
cd ~/kernel-learning/busybox
make defconfig
sed -i 's/# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
# If the 'tc' applet fails to build against newer headers, disable CONFIG_TC.
make -j"$(nproc)" && make install      # installs into ./_install

# 3. initramfs
cp -a _install/. ../rootfs/ && cd ../rootfs
mkdir -p proc sys dev mnt sys/kernel/debug sys/kernel/tracing
cat > init <<'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
mount -t debugfs none /sys/kernel/debug
mount -t tracefs none /sys/kernel/tracing
mount -t 9p -o trans=virtio host0 /mnt 2>/dev/null
exec /bin/sh
EOF
chmod +x init
find . | cpio -o -H newc | gzip > ../rootfs.cpio.gz

# 4. Boot (OpenSBI is QEMU's default firmware; the kernel starts in S-mode)
cd ..
qemu-system-riscv64 -machine virt -smp 4 -m 1G -nographic \
  -kernel linux/arch/riscv/boot/Image -initrd rootfs.cpio.gz \
  -append "console=ttyS0 nokaslr" \
  -virtfs local,path=modules,mount_tag=host0,security_model=none \
  -s                                   # GDB on :1234 (add -S to stop at the first instruction)

# 5. Debug
gdb-multiarch linux/vmlinux -ex 'target remote :1234'
# For the lx-* helpers (lx-dmesg, lx-ps): run `make scripts_gdb` and allow the path in ~/.gdbinit
```

**Module workflow:** build `modules/hello/` with
`make -C ~/kernel-learning/linux M=$PWD ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- modules`.
In the guest, run `insmod /mnt/hello/hello.ko`. The 9p share means you don't have to rebuild the initramfs.

**Phase 0 checklist**
- [ ] `make qemu` boots xv6
- [ ] `mykernel` builds and QEMU starts it (even if it prints nothing yet)
- [ ] Linux boots to a busybox shell; `dmesg` shows the OpenSBI banner and the kernel version
- [ ] GDB breaks at `start_kernel` in Linux and at `main` in xv6

---

## 4. The phases

### Phase 1: the boundary between user and kernel (MIT: util, syscall)
- **A:** util, syscall.
- **B:** B0 (boot + hello), B1 (printf + panic).
- **C:** C1 (hello module), C2 (system calls).
- **Read in Linux:** `arch/riscv/kernel/head.S`, `init/main.c` (`start_kernel`), `arch/riscv/kernel/traps.c` (`do_trap_ecall_u`), `include/linux/syscalls.h` (`SYSCALL_DEFINE`).
- **Check yourself:**
  - What happens, register by register, between `ecall` in user space and the system call running in the kernel? Answer it for xv6, then for Linux.
  - Why does `fork()` return twice?

### Phase 2: page tables and traps (MIT: pgtbl, traps)
- **A:** pgtbl, traps.
- **B:** B2 (traps, timer, PLIC), B3 (page allocator + heap), B4 (Sv39 paging).
- **C:** C3 (debugfs), C5 (page-table walker).
- **Read in Linux:** `arch/riscv/include/asm/pgtable.h`, `arch/riscv/mm/init.c` (`setup_vm`), `arch/riscv/kernel/entry.S`, `arch/riscv/mm/fault.c`, `Documentation/arch/riscv/vm-layout.rst`.
- **Check yourself:**
  - How is an Sv39 virtual address split (9/9/9/12)?
  - What does `sfence.vma` do, and when must you run it?
  - Why is the trampoline page mapped at the same address in every address space?

### Phase 3: page faults and processes (MIT: cow, plus thread if offered that year)
- **A:** cow (and thread).
- **B:** B5 (first user process + system calls), B6 (multitasking).
- **C:** C6 (fault handler), the kernel-thread part of C10.
- **Read in Linux:**
  - `mm/memory.c` (`handle_mm_fault` → `do_wp_page`)
  - `kernel/fork.c` (`copy_process`)
  - `kernel/sched/core.c` (`__schedule`, `context_switch`)
  - `__switch_to` in `arch/riscv/kernel/entry.S`
- **Check yourself:**
  - Which registers does a context switch save, and why only those?
  - How does Linux know a write fault is a copy-on-write fault?

### Phase 4: devices (MIT: net)
- **A:** net.
- **B:** B7 (virtio-blk disk driver).
- **C:** C4 (misc char device), C8 (PCI driver for QEMU's `edu` device), C9 (device tree + platform driver).
- **Read in Linux:**
  - `drivers/net/ethernet/intel/e1000/e1000_main.c`: compare it with your net lab
  - `drivers/irqchip/irq-sifive-plic.c`
  - `drivers/block/virtio_blk.c`
  - `Documentation/driver-api/driver-model/`
  - `Documentation/core-api/dma-api-howto.rst`
- **Check yourself:**
  - Why does the E1000 ring need a "tail" register?
  - What would break if the driver used virtual addresses in the descriptors?
  - What is the difference between coherent and streaming DMA?

### Phase 5: concurrency (MIT: lock)
- **A:** lock.
- **B:** B11a (multi-core), optional at this point.
- **C:** C10 (kernel threads, workqueues, locks, RCU, lockdep).
- **Read in Linux:**
  - `Documentation/locking/spinlocks.rst`
  - `Documentation/RCU/whatisRCU.rst`
  - `Documentation/memory-barriers.txt` (read it slowly, in parts)
  - `kernel/locking/`
- **Check yourself:**
  - When must you use `spin_lock_irqsave` instead of `spin_lock`?
  - Why can't you sleep while holding a spinlock?
  - What does RCU make cheap, and what does it make expensive?

### Phase 6: files and memory mapping (MIT: fs, mmap). This is the Udemy finale.
- **A:** fs, mmap.
- **B:** B8 (FAT16 + VFS layer), B9 (ELF loader + exec), B10 (UART keyboard + shell).
- **C:** C7 (pinning, DMA, and the `mlock` experiment), plus VFS reading.
- **Read in Linux:**
  - `fs/namei.c`, `fs/read_write.c`
  - `fs/fat/`: compare with your FAT16
  - `fs/binfmt_elf.c`: compare with your ELF loader
  - `mm/mmap.c`, `mm/filemap.c`, `mm/gup.c`
  - `Documentation/filesystems/vfs.rst`
  - `Documentation/core-api/pin_user_pages.rst`
- **Check yourself:**
  - What is the difference between `mlock` and `pin_user_pages(FOLL_LONGTERM)`?
  - Why do devices that use DMA need the second one?

### Phase 7: tools and community
- **C:** C11 (debugging and testing), C12 (first patch), C13 (optional capstone, Section 8).
- **B:** B11 stretch goals (OpenSBI boot, device tree parsing, copy-on-write fork).

---

## 5. Track B: milestone reference (your own RISC-V kernel)

**QEMU `virt` memory map (used by xv6 and by you):**

| Device | Address | IRQ |
|---|---|---|
| CLINT (M-mode timer, IPIs) | `0x0200_0000` (`mtimecmp` at `+0x4000 + 8*hart`, `mtime` at `+0xbff8`) | – |
| PLIC | `0x0c00_0000` | – |
| UART0 (16550) | `0x1000_0000` | 10 |
| virtio-mmio slot 0 | `0x1000_1000` (8 slots, `0x1000` apart) | 1–8 |
| RAM | `0x8000_0000` | – |

With `-bios none`, every hart starts at `0x8000_0000` in M-mode with `a0 = hartid` and `a1 = device tree address`.

| ID | Build | Udemy equivalent | Prepared by | Done when |
|---|---|---|---|---|
| **B0** | Linker script at `0x80000000`; `entry.S` sets a stack per hart; `start.c` switches M → S mode (`mstatus.MPP=S`, `mepc=main`, delegate traps with `medeleg`/`mideleg`, open PMP, `satp=0`, `mret`); polled UART `putc` | Bootloader; real → protected mode | util | "hello from S-mode" prints and GDB can break in `main` |
| **B1** | `kprintf` (`%d %x %p %s`), `panic()`, simple string helpers | VGA text output | util | `panic()` prints a message and stops all harts |
| **B2** | `stvec` trap vector; save and restore a trap frame; decode `scause`; timer tick; PLIC + UART receive interrupt | IDT, PIC, keyboard IRQ | traps | A tick counter increases, and typed keys echo through interrupts |
| **B3** | 4 KiB page free-list from the end of the kernel to the end of RAM; then `kmalloc`/`kfree` for small objects (first a block table like the Udemy heap, then size classes as a mini SLUB) | Kernel heap | pgtbl, lock | A stress test of 10k random allocations and frees passes; a double free is detected |
| **B4** | Sv39: `walk()`, `map_pages()`; map kernel text read+execute, data read+write, and the UART/PLIC; turn on `satp` + `sfence.vma`; a `vmprint()` like the pgtbl lab | Paging | pgtbl | Kernel runs with paging on; touching an unmapped address traps with the right `stval` |
| **B5** | First user process: user binary embedded in the kernel (`objcopy`), its own page table, trampoline/trap frame, `sret` to U-mode, `ecall` system calls (`write`, `exit`) | User mode, `int 0x80` system calls | syscall, traps | The user program prints through a system call and exits cleanly |
| **B6** | Several processes; `swtch` saves and restores callee-saved registers; timer-driven round-robin; `sleep`/`wakeup`; `exit`/`wait` | Processes and tasks, multitasking | cow, thread | Two user programs' output interleaves; `wait` collects the exit status |
| **B7** | virtio-blk driver over MMIO: descriptor rings, notify, completion interrupt | ATA disk driver, disk stream | net (same ring idea) | Sector 0 of a known image matches `xxd disk.img` |
| **B8** | FAT16, read-only, behind a small **VFS ops table** (open/read/close/stat) and a file-descriptor table | FAT16, path parser | fs | `cat /HELLO.TXT` prints the file |
| **B9** | ELF64 loader: check magic, 64-bit class and `EM_RISCV` (243); map each `PT_LOAD` with the right permissions and zero `.bss`; user stack with `argc`/`argv`; tiny user libc (system call stubs, `printf`) | ELF loader, user programs, stdlib | mmap, syscall | `exec("/HELLO")` loads and runs a program from the FAT16 disk |
| **B10** | Console line discipline (backspace, enter) over the UART receive buffer; a shell that runs programs | Keyboard driver, shell | fs | Typing `hello` at your shell runs the program |
| **B11** | Stretch: (a) multi-core: start all harts, `amoswap` spinlocks, a scheduler per hart; (b) copy-on-write fork; (c) **OpenSBI boot**: link at `0x80200000`, start in S-mode, use SBI calls for console and timer (how Linux boots); (d) **parse the device tree** in `a1` to find the RAM size and UART address instead of hard-coding them | Beyond the Udemy course | lock, cow | Each stretch goal works on its own |

**Hints**
- **Disk image (B7/B8):** `mkfs.fat -F 16 -C disk.img 32768` makes a 32 MiB image. Add files with `mcopy -i disk.img hello.elf ::/HELLO`.
  Attach it with `-drive file=disk.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0`.
  Add `-global virtio-mmio.force-legacy=false` to get the modern virtio interface, as the xv6 Makefile does.
- **Timer (B2):** if your QEMU supports the Sstc extension, set `menvcfg.STCE` in M-mode and use `stimecmp` in S-mode, as recent xv6 does. Otherwise forward the M-mode timer interrupt, as older xv6 does.
- **User programs (B9):** build with `riscv64-unknown-elf-gcc -ffreestanding -nostdlib -static` and your own linker script.
- **Device tree (B11d):** dump QEMU's tree with `qemu-system-riscv64 -machine virt,dumpdtb=virt.dtb` and read it with `dtc -I dtb -O dts virt.dtb`.

---

## 6. Track C: Linux exercise reference

All exercises run in the QEMU setup from Section 3.5. Put each one in `modules/<name>/`.

| ID | Exercise | Key APIs and ideas | Done when | Mirrors |
|---|---|---|---|---|
| **C0** | Build and boot Linux; GDB on `start_kernel`; read the boot log | Kconfig, `make defconfig`/`menuconfig`, OpenSBI, `vmlinux` vs `Image` | Section 3.5 checklist passes | – |
| **C1** | Hello module with a parameter | `module_init/exit`, `MODULE_LICENSE`, `module_param`, `pr_info`, Kbuild `obj-m`; read `Documentation/kbuild/modules.rst` | `insmod`/`rmmod` print to `dmesg`; the parameter changes the output | util |
| **C2** | Add a system call to your Linux tree, and trace an existing one with ftrace | `SYSCALL_DEFINEn`; find how *your* kernel version numbers system calls (older: `include/uapi/asm-generic/unistd.h`; newer: `scripts/syscall.tbl`); `function_graph` tracer | A static test program calls your system call; the ftrace graph shows the path from `do_trap_ecall_u` | syscall |
| **C3** | Expose counters through debugfs, procfs and sysfs | `debugfs_create_dir`, `debugfs_create_u64`, `proc_create`, `kobject` attributes | `cat /sys/kernel/debug/<you>/count` works | syscall |
| **C4** | Misc char device `/dev/learn` | `misc_register`, `file_operations` (`read`/`write`/`unlocked_ioctl`/`mmap`), `copy_to/from_user`, `_IOW`/`_IOR`, `vm_insert_page` or `remap_pfn_range` | A user program reads, writes, runs an ioctl, and sees a kernel page through `mmap` | net, mmap |
| **C5** | Page-table walker: for a given pid and virtual address, print each level and the PFN; compare with `/proc/<pid>/pagemap` | `find_get_pid`, `get_task_mm`, `mmap_read_lock`, `pgd/p4d/pud/pmd/pte` helpers. Build it **in-tree** (`drivers/misc`, built-in) if a helper isn't exported, which teaches `EXPORT_SYMBOL_GPL` | Your walk agrees with pagemap (bit 63 = present, bits 0–54 = PFN, root only) | pgtbl |
| **C6** | Lazy `mmap`: a driver whose pages appear on first touch | `vm_operations_struct.fault`, `vm_fault_t`, set `vmf->page`; count faults in debugfs | Touching N pages gives exactly N faults | cow, mmap |
| **C7** | **Pinning and DMA mapping**, plus the `mlock` experiment | `pin_user_pages_fast(FOLL_WRITE \| FOLL_LONGTERM)`, `unpin_user_pages`, `sg_alloc_table_from_pages`, `dma_map_sgtable`. Experiment: `mlock` a buffer, read its PFNs from pagemap, run `echo 1 > /proc/sys/vm/compact_memory`, read the PFNs again; repeat with pinned pages. With `vm.compact_unevictable_allowed=1` (the default), locked pages *may* move; pinned pages don't. | You can explain why accelerator drivers pin pages instead of relying on `mlock` | mmap |
| **C8** | **PCI driver for QEMU's `edu` device**, a tiny "accelerator". Add `-device edu`; first check it exists with `qemu-system-riscv64 -device help \| grep edu`; the spec is QEMU's `docs/specs/edu.rst` | `module_pci_driver`, `PCI_DEVICE(0x1234, 0x11e8)`, `pcim_enable_device`, `pci_iomap` (or the `pcim_` variants), `pci_alloc_irq_vectors` + `request_irq`, `ioread32/iowrite32`, `dma_set_mask_and_coherent`, `dma_alloc_coherent` | Driver reads the ID register, passes the liveness check, computes a factorial with a completion interrupt, and copies a buffer by DMA | net |
| **C9** | Device tree + platform driver | Dump the DTB (Section 5 hints); study the `ns16550a` UART and PLIC nodes and how `drivers/tty/serial/8250/` binds to them. Add a node `learn-dev@10010000 { compatible = "learn,dummy"; reg = <0x0 0x10010000 0x0 0x2000>; }`, rebuild the DTB, boot with `-dtb`. The driver uses `module_platform_driver`, `of_match_table` and `platform_get_resource`, and **only prints the resource; don't touch the address** | `probe()` runs and prints the right base and size | – |
| **C10** | Concurrency playground | `kthread_run`/`kthread_should_stop`, workqueues, `timer_setup`/`mod_timer`, hrtimers, `spin_lock_irqsave`, `mutex`, `atomic_t`, `completion`, wait queues, RCU list (`list_add_rcu`, `rcu_read_lock`, `synchronize_rcu`/`kfree_rcu`). Cause an AB-BA lock order on purpose and read the **lockdep** report | Lockdep reports your deliberate bug; the RCU reader/writer test runs without a race report | lock |
| **C11** | Debugging and testing | Have KASAN catch a deliberate use-after-free; decode an oops with `scripts/decode_stacktrace.sh`; `dynamic_debug`; write a KUnit test (`./tools/testing/kunit/kunit.py run`) | You can go from an oops to the source line in under 5 minutes | – |
| **C12** | Community | Read `Documentation/process/submitting-patches.rst` and `coding-style.rst`; run `scripts/checkpatch.pl --strict` on your modules; `scripts/get_maintainer.pl`; `git format-patch` + `git send-email` (send to yourself first); browse lore.kernel.org; take LFD103; first real patch: staging, documentation or a small cleanup | A patch accepted upstream, or at least reviewed | – |
| **C13** | Optional capstone: FAU guest driver (Section 8) | Everything above | Design note + working driver in QEMU | – |

---

## 7. Reading map: xv6 → Linux

Browse Linux code with cross-references at **elixir.bootlin.com**.

| Concept | xv6 | Linux |
|---|---|---|
| Boot entry | `kernel/entry.S`, `start.c`, `main.c` | `arch/riscv/kernel/head.S`, `init/main.c` (`start_kernel`) |
| Console / UART | `kernel/uart.c`, `console.c` | `drivers/tty/serial/8250/`, `drivers/tty/n_tty.c` |
| Interrupt controller | `kernel/plic.c` | `drivers/irqchip/irq-sifive-plic.c` |
| Trap entry | `kernel/trampoline.S`, `kernelvec.S`, `trap.c` | `arch/riscv/kernel/entry.S`, `traps.c` |
| System calls | `kernel/syscall.c`, `sysproc.c` | `arch/riscv/kernel/syscall_table.c`, `kernel/sys.c`, `include/linux/syscalls.h` |
| Page tables | `kernel/vm.c` | `arch/riscv/include/asm/pgtable.h`, `arch/riscv/mm/init.c`, `mm/memory.c` |
| Page faults | `kernel/trap.c` (cow/mmap labs) | `arch/riscv/mm/fault.c`, `mm/memory.c` (`handle_mm_fault`, `do_wp_page`) |
| Physical memory | `kernel/kalloc.c` | `mm/page_alloc.c` (buddy), `mm/slub.c`, `mm/vmalloc.c` |
| Processes / fork | `kernel/proc.c` | `kernel/fork.c`, `kernel/exit.c` |
| Context switch | `kernel/swtch.S`, `scheduler()` in `proc.c` | `__switch_to` in `arch/riscv/kernel/entry.S`, `kernel/sched/core.c` |
| Locks | `kernel/spinlock.c`, `sleeplock.c` | `include/linux/spinlock.h`, `kernel/locking/`, `kernel/rcu/` |
| exec / ELF | `kernel/exec.c` | `fs/exec.c`, `fs/binfmt_elf.c` |
| Filesystem | `kernel/fs.c`, `bio.c`, `log.c` | VFS (`fs/namei.c`, `fs/open.c`, `fs/read_write.c`), `fs/ext2/`, `fs/fat/`, `fs/jbd2/` (journal ≈ xv6 log) |
| Disk driver | `kernel/virtio_disk.c` | `drivers/block/virtio_blk.c`, `drivers/virtio/` |
| Network driver | `kernel/e1000.c` (net lab) | `drivers/net/ethernet/intel/e1000/` |
| Pipes | `kernel/pipe.c` | `fs/pipe.c` |
| mmap | `kernel/sysfile.c` (mmap lab) | `mm/mmap.c`, `mm/filemap.c` |
| Pinning (no xv6 equivalent) | – | `mm/gup.c`, `mm/mmu_notifier.c`, `mm/mlock.c`, `mm/compaction.c`, `mm/migrate.c` |

---

## 8. How this connects to our hw-archsim / FAU work

Facts checked in the hw-archsim code (2026-12-11):

- **The FAU uses the process's page tables directly.**
  - At `FAU_START` the CPU drains its store buffer, copies the launching process's `satp` into the FAU and clears the FAU's own TLB (`hw-archsim/cpu/cpu_backend.cpp`, around line 3444). After that the FAU walks the page tables itself and **never uses the CPU TLB during the job**.
  - `sfence.vma` clears only the CPU's TLB and page-walk cache (`cpu_backend.cpp`, around line 3240).
  - The FAU accepts only `satp` modes **bare (0)** and **Sv39 (8)** (`hw-archsim/fau/fau_engine.cpp`, around line 474). Sv39 is exactly what the pgtbl lab and B4 teach.
- **So pages must not move during a job.** axpro-designs' `hwarchsim/fau_runtime.cpp` calls `mlockall(MCL_CURRENT | MCL_FUTURE)` for this.
  - Exercise C7 shows the catch: `mlock` stops swapping, but compaction may still move locked pages.
  - Real accelerators solve it with **pinning** (`pin_user_pages(FOLL_LONGTERM)`) or with **shared virtual addressing** (IOMMU + `mmu_notifier`).
- **The FAU has a register block with no Linux driver.**
  - The block is at **`0x10010000`, size `0x2000`** (`hw-archsim/fau/fau_registers.hpp`). It includes `SATP` (0x28), `TLB_FLUSH` (0x30) and a **registered context** at 0x100–0x120: VA base, PA base, length, generation, and control (enable/read/write).
  - The registered context maps addresses linearly: `pa = PA_base + (va − VA_base)` (`hw-archsim/fau/fau_device.cpp`, `translate_registered`). Base and length must be aligned to the FAU's **2 KiB line**. So the buffer must be **physically contiguous**.
  - Only hw-archsim's own tests (`hw-archsim/test/fau_tests.cpp`) program these registers. Guest software uses the custom instructions plus `mlockall`.

**Capstone C13 (optional): a Linux driver for the FAU**
- A misc device `/dev/fau` with an `ioctl` that allocates a contiguous buffer (`dma_alloc_coherent`, or CMA for large sizes) and `mmap`s it to user space. The driver then programs the registered context (VA base, PA base, length, generation, enable) and writes `TLB_FLUSH` when the buffer is freed.
- Alternative design to compare: pin the user's pages with `pin_user_pages(FOLL_LONGTERM)` and use an `mmu_notifier` to write `TLB_FLUSH` when Linux changes the mapping. Note that scattered pinned pages don't fit the single linear registered context.
- Write a one-page design note comparing the two. This is exactly the kind of question kernel and accelerator engineers deal with.
- **Constraints:**
  - hw-archsim itself stays unchanged; the driver is only guest software.
  - `hw-archsim-guest/` holds only a prebuilt `Image`, so you'd build your own guest kernel to get the matching source and config for modules.
  - Develop in QEMU first (the C9 platform-driver stub at the same address), then do short runs on hw-archsim.

---

## 9. Resources (free first)

**Core**
- MIT 6.1810 site (pdos.csail.mit.edu → 6.1810): schedule, lab handouts, lecture notes, the **xv6 book**. Recorded 6.S081 lectures (2020) are on YouTube.
- *Operating Systems: Three Easy Pieces* (OSTEP), free online. Good theory alongside xv6.
- RISC-V **Privileged** and **Unprivileged** specifications (riscv.org), essential for Track B. The SBI specification and OpenSBI docs for B11c.

**Linux**
- Kernel documentation: docs.kernel.org (`Documentation/` in the source tree).
- **Bootlin** training slides (Linux kernel and driver development) and **elixir.bootlin.com**.
- **LWN.net** kernel articles (read the "Kernel index").
- kernelnewbies.org, and **LFD103** "A Beginner's Guide to Linux Kernel Development" (Linux Foundation, free).
- Books:
  - Kaiwan Billimoria, *Linux Kernel Programming* (2nd ed.)
  - *Linux Device Drivers*, 3rd ed. (free, but its APIs date from 2005: read it for concepts only)
  - *Understanding the Linux Virtual Memory Manager* (Gorman, free, old but clear)

**Optional paid (Udemy)**
- *Linux Device Driver Programming Using BeagleBone Black (LDD1)*, FastBit: hands-on drivers on real hardware.
- *Developing a Multithreaded Kernel From Scratch!*: only if you want guided x86 videos; Track B covers its ideas on RISC-V.

---

## 10. Progress tracker

**Phase 0**
- [ ] Tools installed
- [ ] xv6 boots
- [ ] mykernel skeleton
- [ ] Linux + busybox boot
- [ ] GDB on all three

**Phase 1**
- [ ] util
- [ ] syscall
- [ ] B0
- [ ] B1
- [ ] C1
- [ ] C2

**Phase 2**
- [ ] pgtbl
- [ ] traps
- [ ] B2
- [ ] B3
- [ ] B4
- [ ] C3
- [ ] C5

**Phase 3**
- [ ] cow
- [ ] thread (if offered)
- [ ] B5
- [ ] B6
- [ ] C6
- [ ] C10 (kernel threads)

**Phase 4**
- [ ] net
- [ ] B7
- [ ] C4
- [ ] C8
- [ ] C9

**Phase 5**
- [ ] lock
- [ ] B11a
- [ ] C10 (full)

**Phase 6**
- [ ] fs
- [ ] mmap
- [ ] B8
- [ ] B9
- [ ] B10
- [ ] C7

**Phase 7**
- [ ] C11
- [ ] C12
- [ ] B11b–d
- [ ] C13 (optional)
