# RV32 Core: Goals and Requirements for Linux with a Rust Driver

**Core:** `OpenRAM_Project/OpenRAM_Memory_Design/rtl` (RV32IM, 5-stage, in-order)
**Target software:** 32-bit Linux 7.3 with a Rust driver for `matmul_accel`
**Last checked:** 2026-12-16
**Related:** [linux_kernel_learning_guide.md](linux_kernel_learning_guide.md) is the study plan. This document covers the hardware.

---

## 1. Goals

| # | Goal | Reached when |
|---|---|---|
| G1 | Boot Linux on the core | 32-bit Linux with virtual memory reaches a shell on every boot |
| G2 | Use the accelerator from Linux through a Rust driver | A Linux program multiplies matrices on `matmul_accel` and the results match software |
| G3 | Move to out-of-order without software noticing | Every milestone in section 6 still passes, and each committed instruction matches the in-order core |

**Left out on purpose:** 64-bit, compressed instructions, floating point, multiple cores, and ready-made Linux distributions.

---

## 2. Where the core stands today

Simulated on 2026-12-16, with a simple memory in place of the caches:

| Check | Result |
|---|---|
| Official RV32I tests (`rv32ui`) | 42 of 43 pass. `ma_data` fails because it needs misaligned access |
| Official multiply/divide tests (`rv32um`) | 8 of 8 pass |
| Both suites with random `freeze` | Same results |
| Official atomics tests (`rv32ua`) | 0 of 10 pass |
| Bare-metal Rust driver for `matmul_accel`, register mode | 99 of 99 results correct |
| Simulation speed in Verilator | About 11 million cycles per second, so booting Linux in simulation is realistic |

**Not simulated:** the full SoC, because `l1i`, `l1d` and `l2` aren't in the `rtl` folder. Statements about the caches come from reading `soc/riscv_soc.v`. The `fence_i` test is in the 42 passes only because there was no cache, so it must be rerun with the real ones.

---

## 3. What Rust adds

Very little. A Rust driver needs the same hardware as a C driver, but two points matter on this core:

- **DMA must be coherent in hardware (MEM-2).** Linux on RISC-V assumes it is by default, and 32-bit Linux can't mark pages as uncached to work around it. With today's design, a DMA driver could appear to work and still return wrong data.
- **No compressed instructions.** The core can't run them, but the standard kernel build leaves some in its Rust code. This is fixed in software (section 5).

---

## 4. Requirements

**Needed by** is the milestone in section 6 that first depends on the item. Everything is required unless marked *recommended*.

### 4.1 Instructions

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| ISA-1 | `jalr` clears bit 0 of the target address | Keeps it | 1 |
| ISA-2 | CSR instructions read and write, with their side effects | Reads only; writes are ignored | 1 |
| ISA-3 | `ecall`, `ebreak`, `mret` and `wfi`. `wfi` may do nothing | All skipped | 1 |
| ISA-4 | Atomics: `lr.w`, `sc.w` and the nine `amo*.w`. Every `sc.w` must clear the reservation, because Linux relies on that when it returns from a trap | Skipped | 2 |
| ISA-5 | `fence.i` makes earlier stores visible to instruction fetch: write back L1D, invalidate L1I, refetch | Does nothing, and L1I has no invalidate input | 2 |
| ISA-6 | `fence` makes earlier stores visible to the accelerator before a device write starts a job | Does nothing. That's fine until stores are buffered or reordered | 9 |
| ISA-7 | `sret` and `sfence.vma` | Skipped | 5 |

### 4.2 Traps and interrupts

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| TRAP-1 | Exceptions are precise: older instructions finish, and the faulting one and everything younger have no effect | No traps. Stores leave from the execute stage, so a fault in an older instruction must be able to block them | 1 |
| TRAP-2 | Illegal-instruction trap for unknown opcodes, missing CSRs, writes to read-only CSRs, and CSRs above the current privilege. Linux, OpenSBI and the official tests all probe for optional CSRs this way | Silently skipped | 1 |
| TRAP-3 | Misaligned loads and stores trap, or work in hardware. Trapping is enough, because OpenSBI or Linux then emulates them | Silently return or write wrong data | 1 |
| TRAP-4 | The trap CSRs record the cause, the PC, and the faulting address | None | 1 |
| TRAP-5 | A trap cancels a running divide | The divider carries on, and the next divide gets the old answer | 1 |
| TRAP-6 | Timer, software and external interrupts, taken between instructions and never halfway through a device access | No interrupt inputs | 2 (M mode), 5 (S mode) |
| TRAP-7 | Access fault for addresses with nothing behind them | Addresses wrap around inside 256 KB | 3 |

Exception codes to support: misaligned fetch (0), fetch access fault (1), illegal instruction (2), breakpoint (3), misaligned load and store (4, 6), load and store access faults (5, 7), `ecall` from U, S and M (8, 9, 11), and fetch, load and store page faults (12, 13, 15).

### 4.3 Privilege modes and CSRs

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| PRIV-1 | M and U modes | M mode only | 4 |
| PRIV-2 | S mode, with `medeleg` and `mideleg` | None | 5 |
| PRIV-3 | The CSRs in Appendix A | Only cycle and instruction counters and `mhartid` | 1 to 5 |
| PRIV-4 | M mode can set the S-mode timer and software interrupt bits in `mip`. OpenSBI uses this to pass timer interrupts to Linux | None | 5 |
| PRIV-5 | `misa` reports the real features: `0x40141101` for RV32IMA with S and U modes. OpenSBI stops if S is missing | Reads 0 | 6 |
| PRIV-6 | `time` and `timeh` return the CLINT's `mtime`. Trapping is also fine, because OpenSBI then emulates them | Read 0 without trapping, so OpenSBI would believe they work | 6 |

### 4.4 Virtual memory (Sv32)

None of this exists today, so the third column gives notes for this design.

| ID | Requirement | Notes | Needed by |
|---|---|---|---|
| VM-1 | `satp` selects the page table | Address-space IDs may be left out (read as 0) | 5 |
| VM-2 | Two-level page-table walk with 4 KB and 4 MB pages | Linux maps itself with 4 MB pages | 5 |
| VM-3 | Read, write, execute and user checks, including the `SUM` and `MXR` bits | Violations raise page faults | 5 |
| VM-4 | Page fault when the accessed bit is 0, or the dirty bit is 0 on a store | Linux then sets the bits, so the hardware never has to write page tables | 5 |
| VM-5 | `sfence.vma` empties both TLBs | It may ignore its operands | 5 |
| VM-6 | The page-table walker sees entries that are still in L1D | L1D is write-back, so a walker reading from L2 would see old entries | 5 |
| VM-7 | Cache and device decisions use the translated address | `riscv_soc.v` checks the top 4 bits of the untranslated address | 5 |
| VM-8 | *Recommended:* separate instruction and data TLBs of 8 to 16 entries that never hold invalid entries | | 5 |
| VM-9 | *Recommended:* keep each L1 cache way at 4 KB or less | Cache and TLB lookups can then run side by side. Today's 512 B fits | 5 |

### 4.5 Memory and caches

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| MEM-1 | RAM at `0x8000_0000`, where the official tests and QEMU's `virt` board put it. 64 MB is a comfortable size | 256 KB at `0x0`. The caches use only address bits 17:2 | 3 |
| MEM-2 | Accelerator DMA is coherent with L1D in hardware | Software flushes before a job and invalidates after it, and the invalidate throws away every dirty line in L1D | 9 |
| MEM-3 | Device accesses are never cached, happen exactly once, and stay in order | Done for `0x4xxx_xxxx`. Extend it to the new devices | 3 |
| MEM-4 | *Recommended:* at least 4 KB for each L1, and a larger L2 | 512 B each, and 2 KB. Linux would be slow, not broken | 6 |

For scale, the Kendryte K210, which mainline Linux supports, has 8 MB and runs without virtual memory.

### 4.6 Timer, interrupt controller, console and boot

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| SOC-1 | Timer compatible with SiFive's CLINT: `msip` at offset `0x0`, `mtimecmp` at `0x4000`, `mtime` at `0xBFF8` | Only a 32-bit cycle counter | 2 |
| SOC-2 | Interrupt controller compatible with SiFive's PLIC, with outputs for M and S mode, and inputs for the UART and the accelerator | None | 3 |
| SOC-3 | 16550-compatible UART with registers 4 bytes apart and 32-bit accesses. This suits the current rule that devices take only `lw` and `sw` | None | 3 |
| SOC-4 | Configurable reset address, and boot code that puts the hart ID in `a0` and the device tree address in `a1` | Starts at `0x0` | 4 |
| SOC-5 | Device tree describing the hardware (Appendix C) | None | 4 |
| SOC-6 | *Recommended:* a trace port that reports each committed instruction (PC, register write, store, trap), for comparison with a reference simulator such as Spike | None | 1 |

### 4.7 `matmul_accel`

**The first version of the driver needs no accelerator changes.** It copies the matrices through registers and polls `STATUS`. The required items below are for interrupts and DMA.

| ID | Requirement | Today | Needed by |
|---|---|---|---|
| ACC-1 | `done` drives an interrupt input | Not connected | 9 |
| ACC-2 | An interrupt enable bit, and a way for software to clear the interrupt | `done` stays high until the next job starts, so the interrupt would never stop | 9 |
| ACC-3 | The DMA base registers hold full 32-bit addresses (`LINE_ADDR_W = 28`) | They keep 18 bits: writing `0x80001000` reads back `0x00001000` | 9 |
| ACC-4 | *Recommended:* refuse matrix sizes 0 and 17 to 31, and report an error | Runs them without any error, so the driver must check sizes itself | 8 |
| ACC-5 | *Recommended:* a bit that stops a running job | Jobs can't be stopped. The longest DMA job took 1,663 cycles with an ideal memory, so waiting is acceptable | 9 |
| ACC-6 | *Recommended:* a read-only ID and version register | None | 8 |

### 4.8 Rules for the out-of-order version

All needed by milestone 10. They're cheaper to design in from the start than to add later.

| ID | Rule |
|---|---|
| OOO-1 | Traps, CSR instructions, `mret`, `sret`, `fence.i` and `sfence.vma` take effect only at commit, and flush everything younger |
| OOO-2 | Stores and device accesses leave the core only after commit. A device read must never be speculative, because reading can change the device |
| OOO-3 | Atomics are never executed speculatively |
| OOO-4 | `fence` waits for all older memory and device accesses |
| OOO-5 | Every execution unit can be cancelled, including the divider |
| OOO-6 | Each cache port has its own valid/ready handshake, replacing the single global `freeze` |

---

## 5. Software setup

| Layer | Choice |
|---|---|
| Firmware | OpenSBI, generic platform, built for 32-bit (`PLATFORM_RISCV_XLEN=32`, ISA `rv32ima_zicsr_zifencei`). It finds the timer, PLIC and UART from the device tree |
| First kernel | `rv32_nommu_virt_defconfig`. Runs without firmware or virtual memory |
| Full kernel | Linux 7.3, `rv32_defconfig`, built with `LLVM=1`, plus the patch in Appendix D |
| Programs | BusyBox built with Buildroot for RV32IMA without floating point |
| Driver | Rust platform driver with a `/dev` node. Keep the register logic in its own file with no kernel calls, so it can also be tested bare-metal |

Kernel settings that matter on this core:

```
CONFIG_RUST=y
CONFIG_RISCV_ISA_C=n     # no compressed instructions
CONFIG_EFI=n             # otherwise it turns RISCV_ISA_C back on
CONFIG_FPU=n
CONFIG_SMP=n
```

What each part of the driver relies on:

| Driver part | Kernel interface (7.3) | Hardware it needs |
|---|---|---|
| Find the device | `platform::Driver` | SOC-5 |
| Access registers | `io_request_by_index` | MEM-3 |
| Serve programs | `miscdevice::MiscDevice` | None |
| Wait for completion | `request_irq_by_index` | SOC-2, ACC-1, ACC-2 |
| Share buffers | `dma::Coherent` | MEM-2, ACC-3 |

**Status of the patch:** Linux doesn't officially support Rust on RV32. The patch has been tested only as far as compiling and linking Rust's core library. A full kernel build and boot is milestone 7.

**Limit for driver code:** on RV32, kernel code can't use `/` or `%` on 64-bit integers. The same rule applies to C drivers.

---

## 6. Milestones

| # | Milestone | Passes when | Status |
|---|---|---|---|
| 1 | Traps | `rv32mi` passes, except `breakpoint` and `pmpaddr`, which test optional features | Not started |
| 2 | Atomics and timer interrupts | `rv32ua` passes, `fence_i` passes through the real caches, and `rv32ui`, `rv32um` and `rv32ua` still pass while a timer interrupt fires every few hundred cycles | Not started |
| 3 | SoC | A bare-metal Rust program prints over the UART, receives typed characters by interrupt, and passes a test of all the RAM | Not started |
| 4 | First Linux | Linux without virtual memory reaches a shell | Not started |
| 5 | Virtual memory | `rv32si` passes, and `rv32ui`, `rv32um` and `rv32ua` pass in their virtual-memory (`v`) versions | Not started |
| 6 | Full Linux (**G1**) | OpenSBI and Linux reach a shell ten times in a row | Not started |
| 7 | Rust in the kernel | A patched RV32 kernel with `CONFIG_RUST=y` boots in QEMU and loads a Rust sample module | Patch written, kernel not built |
| 8 | Rust driver with polling (**G2**) | A Linux program gets correct results for random matrices of every size from 1 to 16 | Register logic works bare-metal |
| 9 | Rust driver with interrupts and DMA | The same test passes with DMA while other programs are running | Not started |
| 10 | Out-of-order (**G3**) | Milestones 1 to 9 pass again, and every committed instruction matches the in-order core | Not started |

**Where to start:** milestone 1 on the core and milestone 7 in QEMU. They don't depend on each other.

The test names refer to [riscv-tests](https://github.com/riscv-software-src/riscv-tests). Its own timer-interrupt version (`pt`) is out of date and isn't built, so milestone 2 needs a small custom test environment.

---

## 7. Decisions to make

1. **How to keep memory coherent (ISA-5, VM-6, MEM-2).**
   Recommended: make L1D write-through, and have accelerator writes invalidate matching L1D lines. L2 is then always up to date. That settles VM-6 and MEM-2, and leaves only the L1I invalidate for ISA-5. The cost is more L2 traffic, so stores need a small buffer to stay fast. Check first that your cache generator supports it.
   Alternative: keep L1D write-back, flush it on `fence.i` and `sfence.vma`, and make DMA check L1D.
2. **When to go out-of-order.**
   Recommended: after milestone 8. The in-order core then serves as the reference to compare against.
3. **Where to run Linux.**
   Recommended: Verilator first, then an FPGA. The chip build's flip-flop caches and 256-bit memory bus weren't designed for this.

---

## 8. Risks

| Risk | Effect | What to do |
|---|---|---|
| Rust on RV32 isn't supported upstream | You maintain the patch, and a full build may show more problems | Do milestone 7 early. Fallback: link the Rust register code into a small C module, which needs no Rust support in the kernel |
| The cache sources aren't in `rtl` | The cache requirements can't be confirmed yet | Check `l1i`, `l1d` and `l2` against ISA-5, VM-6, VM-7, MEM-1 and MEM-2 |
| Traps and out-of-order built at the same time | Bugs are hard to trace to one change | Follow the milestone order |

---

## Appendix A: CSRs

| Needed by | CSRs |
|---|---|
| 1 | `mstatus`, `misa`, `mie`, `mip`, `mtvec`, `mscratch`, `mepc`, `mcause`, `mtval`, `mhartid`, `mcycle`, `mcycleh`, `minstret`, `minstreth`. `mvendorid`, `marchid` and `mimpid` may read 0 |
| 4 | `mcounteren`, `cycle`, `time`, `instret`, and their high halves `cycleh`, `timeh`, `instreth` |
| 5 | `medeleg`, `mideleg`, `sstatus`, `sie`, `sip`, `stvec`, `scounteren`, `sscratch`, `sepc`, `scause`, `stval`, `satp` |
| Optional | `mstatush`, `menvcfg`, `mcountinhibit`, `pmpcfg*`, `pmpaddr*`, `mhpm*`, `stimecmp`, `tselect`. Any that are left out must trap (TRAP-2) |

- `mstatus` fields: `MIE`, `MPIE` and `MPP` from milestone 1; `SIE`, `SPIE`, `SPP`, `MPRV`, `SUM` and `MXR` from milestone 5.
- `mtvec` and `stvec` only need direct mode.

## Appendix B: Address map

The standard devices sit where QEMU's `virt` board puts them, so the same software runs on both.

| Address | Use |
|---|---|
| `0x0000_1000` | Boot ROM and reset address |
| `0x0200_0000` | CLINT |
| `0x0C00_0000` | PLIC |
| `0x1000_0000` | UART |
| `0x4000_0000` | `matmul_accel` (unchanged) |
| `0x4001_0000` | SYSCTRL (unchanged, for bare-metal programs) |
| `0x8000_0000` | Start of RAM; OpenSBI loads here |
| `0x8040_0000` | Linux kernel, which must be 4 MB aligned on RV32 |
| `0x8220_0000` | Device tree (OpenSBI's default position) |

## Appendix C: Device tree

This compiles with `dtc`. The two clock rates are placeholders, so set them to your real values.

```dts
/dts-v1/;
/ {
	#address-cells = <1>;
	#size-cells = <1>;
	compatible = "rv32soc,board";
	model = "RV32IMA SoC with matmul_accel";

	chosen {
		bootargs = "console=ttyS0 earlycon";
		stdout-path = "/soc/serial@10000000:115200n8";
	};

	cpus {
		#address-cells = <1>;
		#size-cells = <0>;
		timebase-frequency = <10000000>;	/* mtime ticks per second */

		cpu@0 {
			device_type = "cpu";
			reg = <0>;
			compatible = "riscv";
			riscv,isa-base = "rv32i";
			riscv,isa-extensions = "i", "m", "a", "zicntr", "zicsr", "zifencei";
			riscv,isa = "rv32ima_zicntr_zicsr_zifencei";
			mmu-type = "riscv,sv32";	/* "riscv,none" for milestone 4 */

			cpu_intc: interrupt-controller {
				compatible = "riscv,cpu-intc";
				#address-cells = <0>;
				#interrupt-cells = <1>;
				interrupt-controller;
			};
		};
	};

	memory@80000000 {
		device_type = "memory";
		reg = <0x80000000 0x04000000>;		/* 64 MB */
	};

	soc {
		compatible = "simple-bus";
		#address-cells = <1>;
		#size-cells = <1>;
		ranges;

		timer@2000000 {
			compatible = "sifive,clint0";
			reg = <0x02000000 0x10000>;
			interrupts-extended = <&cpu_intc 3>, <&cpu_intc 7>;
		};

		plic: interrupt-controller@c000000 {
			compatible = "sifive,plic-1.0.0";
			reg = <0x0c000000 0x04000000>;
			#address-cells = <0>;
			#interrupt-cells = <1>;
			interrupt-controller;
			interrupts-extended = <&cpu_intc 11>, <&cpu_intc 9>;
			riscv,ndev = <2>;
		};

		serial@10000000 {
			compatible = "ns16550a";
			reg = <0x10000000 0x100>;
			reg-shift = <2>;
			reg-io-width = <4>;
			clock-frequency = <10000000>;
			interrupt-parent = <&plic>;
			interrupts = <1>;
		};

		accelerator@40000000 {
			compatible = "rv32soc,matmul-accel";
			reg = <0x40000000 0x2000>;
			interrupt-parent = <&plic>;
			interrupts = <2>;
		};
	};
};
```

## Appendix D: Kernel patch for Rust on RV32

Against Linux 7.3. Save it to a file and apply it from the kernel folder with `patch -p1`.

It does three things: allows Rust on 32-bit RISC-V, removes the last compressed instructions from Rust code, and reuses the 32-bit PowerPC fix for the missing `__udivdi3` function.

```diff
--- a/arch/riscv/Kconfig
+++ b/arch/riscv/Kconfig
@@ -236,7 +236,6 @@
 
 config RUSTC_SUPPORTS_RISCV
 	def_bool y
-	depends on 64BIT
 
 config CLANG_SUPPORTS_DYNAMIC_FTRACE
 	def_bool CC_IS_CLANG
--- a/arch/riscv/Makefile
+++ b/arch/riscv/Makefile
@@ -42,6 +42,9 @@
 	KBUILD_CFLAGS += -mabi=ilp32
 	KBUILD_AFLAGS += -mabi=ilp32
 	KBUILD_LDFLAGS += -melf32lriscv
+
+	KBUILD_RUSTFLAGS += -Ctarget-cpu=generic-rv32 --target=riscv32imac-unknown-none-elf \
+			    -Cno-redzone
 endif
 
 UTS_MACHINE := riscv$(BITS)
@@ -65,7 +68,7 @@
 riscv-march-$(CONFIG_RISCV_ISA_V)	:= $(riscv-march-y)v
 
 ifneq ($(CONFIG_RISCV_ISA_C),y)
-	KBUILD_RUSTFLAGS += -Ctarget-feature=-c
+	KBUILD_RUSTFLAGS += -Ctarget-feature=-c,-zca
 endif
 
 ifdef CONFIG_TOOLCHAIN_NEEDS_OLD_ISA_SPEC
--- a/rust/Makefile
+++ b/rust/Makefile
@@ -697,7 +697,7 @@
 		__ashrti3 \
 		__ashlti3 __lshrti3
 endif
-ifdef CONFIG_PPC32
+ifneq ($(or $(CONFIG_PPC32),$(and $(CONFIG_RISCV),$(CONFIG_32BIT))),)
 	redirect-intrinsics += \
 		__udivdi3 __umoddi3
 endif
--- a/rust/compiler_builtins.rs
+++ b/rust/compiler_builtins.rs
@@ -97,7 +97,7 @@
     __aeabi_uldivmod,
 });
 
-#[cfg(target_arch = "powerpc")]
+#[cfg(any(target_arch = "powerpc", target_arch = "riscv32"))]
 define_panicking_intrinsics!("`u64` division/modulo should not be used", {
     __udivdi3,
     __umoddi3,
```
