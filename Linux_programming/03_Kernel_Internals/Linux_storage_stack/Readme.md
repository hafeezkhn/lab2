# Linux Storage Stack

```
 ┌──────────────────────────── USER SPACE ─────────────────────────────┐
 │  read() / write() / mmap() / fsync() / io_uring / O_DIRECT          │
 └─────────────────────────────────────────────────────────────────────┘
 ┌──────────────────────────── KERNEL ─────────────────────────────────┐
 │  VFS          file · dentry · inode · super_block                   │
 │  Page cache   address_space · folios · readahead · writeback        │
 │  Filesystem   ext4 · XFS · btrfs · F2FS · UBIFS · EROFS              │
 │  Block layer  bio → request → blk-mq (sw/hw queues, tags) → sched   │
 │  Stacking     device mapper (crypt, verity, thin) · md RAID         │
 │  Drivers      nvme · scsi/sd · libata/ahci · ufshcd · mmc · virtio  │
 │  DMA API      dma_map_* · dma_alloc_coherent · IOMMU/SMMU            │
 └─────────────────────────────────────────────────────────────────────┘
 ┌──────────────────────────── HARDWARE ───────────────────────────────┐
 │  CPU · caches · interconnect (AXI/ACE/CHI) · DDR/LPDDR controller   │
 │  PCIe root complex → link (TLP/DLLP, LTSSM) → endpoint              │
 │  Storage controller: NVMe / AHCI / UFS host / eMMC host             │
 │  SSD internals: FTL · DRAM/HMB · ECC (LDPC) · NAND channels & dies  │
 └─────────────────────────────────────────────────────────────────────┘
```

- **Part A:** hardware foundations (memory, DMA, PCIe, media, storage protocols)
- **Part B:** Linux kernel storage stack, top down
- **Part C:** embedded storage, system design, debugging

Each module ends with a **checkpoint**: something to build or show working before moving on.

---

# Part A: Hardware foundations

## Module A1: Memory system and DDR
Every buffer in the storage path lives in DRAM: page cache, DMA buffers, NVMe queues.
- DRAM array: banks, bank groups, rows, columns; activate, precharge, refresh
- Commands and core timings: ACT, RD, WR, PRE, REF; tRCD, tCL, tRP, tRAS, tRFC
- DDR4 vs DDR5: burst length 8 vs 16, DDR5's two independent 32-bit subchannels per DIMM, on-DIMM PMIC
- LPDDR4/4X/5/5X/6 for embedded and mobile SoCs
- Memory controller: address mapping (row/bank/column interleave), command scheduling, page policy
- Boot-time training (write leveling, read/write DQ training), ZQ calibration, ODT; where U-Boot SPL or firmware runs it
- Bandwidth maths: data rate × bus width ÷ 8 (DDR4-3200 × 64 bit = 25.6 GB/s per channel)
- ECC DRAM and error reporting through EDAC (`drivers/edac/`)
- NUMA: local vs remote memory for I/O buffers
- **Checkpoint:** compute your board's peak memory bandwidth and compare it with a measured copy benchmark.

## Module A2: Caches, coherency and DMA
- Cache hierarchy, cache lines, write-back vs write-through
- Hardware-coherent DMA (Arm ACE/CHI, x86 snooping) vs non-coherent DMA masters
- Cache maintenance for DMA: clean before the device reads, invalidate before the CPU reads
- Arm memory types (Normal vs Device), barriers (`dmb`, `dsb`), `wmb()`/`rmb()`/`dma_wmb()`
- Linux DMA API: streaming (`dma_map_single`, `dma_map_sg`) vs coherent (`dma_alloc_coherent`), DMA masks, swiotlb bounce buffers
- IOMMU / Arm SMMU: IOVA, device isolation, passthrough vs translated mode
- Scatter-gather: `struct scatterlist`, `sg_table`
- **Checkpoint:** a module that maps a `kmalloc` buffer with `dma_map_single()` and prints the virtual, physical and DMA addresses.

## Module A3: PCIe as the storage transport
- Topology: root complex, switches, endpoints; bus/device/function
- Configuration space: Type 0/1 headers, capabilities, extended capabilities, ECAM
- Enumeration, BAR sizing, resource assignment
- Transaction layer: TLP types (MRd, MWr, CplD, Msg), posted vs non-posted, tags, Max Payload Size, Max Read Request Size
- Data link layer: DLLPs, ACK/NAK, replay buffer, credit-based flow control
- Physical layer: lanes, LTSSM, encoding (8b/10b Gen1–2, 128b/130b Gen3–5, PAM4 + FLIT + FEC Gen6–7)
- Per-lane rates Gen1–7: 2.5, 5, 8, 16, 32, 64, 128 GT/s
- Interrupts: INTx vs MSI vs MSI-X; GICv3 ITS and LPIs on Arm
- Errors and power: AER, ASPM (L0s, L1, L1 substates), D-states
- Linux PCI core: `pci_driver`, `pci_enable_device`, `pci_iomap`, `pci_set_master`, `pci_alloc_irq_vectors`
- Throughput maths: effective bandwidth after encoding and TLP header overhead (Gen4 ×4 ≈ 7.9 GB/s per direction before TLP overhead)
- **Checkpoint:** `lspci -vvv` on QEMU's emulated NVMe (`-device nvme`): identify BAR0, MSI-X, link speed/width, MPS, MRRS.

## Module A4: Storage media and SSD internals
- NAND flash: SLC/MLC/TLC/QLC; pages, blocks, planes, dies; program/erase asymmetry
- Raw NAND interfaces (ONFI, Toggle) and commands (read, program, erase, status)
- Reliability: bit errors, ECC (BCH, LDPC), read disturb, retention, P/E endurance
- Flash Translation Layer: L2P mapping, garbage collection, wear leveling, over-provisioning, write amplification
- SSD controller: host interface, embedded cores, DRAM cache or HMB, NAND channel parallelism
- Power-loss protection, volatile write cache, flush semantics
- HDD basics for contrast: seek and rotational latency
- Zoned storage: SMR HDDs, ZNS SSDs
- **Checkpoint:** a one-page SSD controller block diagram and a worked write-amplification example.

## Module A5: Storage interfaces and protocols
**NVMe**
- BAR0 registers: CAP, VS, CC, CSTS, AQA, ASQ, ACQ, doorbell stride
- Admin and I/O submission/completion queue pairs, doorbells, phase tag, interrupt coalescing
- 64-byte SQE, 16-byte CQE; key opcodes (Identify, Create I/O SQ/CQ, Read, Write, Flush, Dataset Management)
- Data pointers: PRP lists vs SGLs
- Namespaces, LBA formats, multipath and ANA, Host Memory Buffer
- NVMe-oF overview (RDMA, TCP); the NVMe 2.x specification family layout

**SATA / AHCI**
- ATA command set, NCQ (32 tags), AHCI port registers, command list, FIS

**SCSI**
- CDBs, LUNs, READ/WRITE(10/16), SYNCHRONIZE CACHE; SAS overview

**UFS**
- Layers: UCS (SCSI) → UTP (UPIU) → UniPro → M-PHY; gears and lanes; UFSHCI; LUNs, boot LUNs, RPMB

**eMMC / SD**
- CMD/DAT bus, bus widths, HS200/HS400; eMMC partitions (boot, RPMB, GP, user); SD modes, SDIO

**virtio-blk**
- Virtqueues: descriptor table, available and used rings

- **Checkpoint:** a sequence diagram of one NVMe Read: SQE write → doorbell → device DMA → CQE → MSI-X.

---

# Part B: Linux kernel storage stack

## Module B1: End-to-end I/O path
- `read()` and `write()` from syscall to device and back
- Buffered vs direct (`O_DIRECT`) vs memory-mapped I/O
- Synchronous vs asynchronous completion; where tasks sleep (D state)
- Kernel source map: `fs/`, `mm/`, `block/`, `drivers/nvme/`, `drivers/scsi/`, `drivers/ata/`, `drivers/ufs/`, `drivers/mmc/`, `drivers/md/`, `drivers/mtd/`
- **Checkpoint:** an ftrace `function_graph` capture of one `read()`, annotated layer by layer.

## Module B2: Virtual File System (VFS)
- Core objects: `super_block`, `inode`, `dentry`, `file`, `address_space`
- Operation tables: `super_operations`, `inode_operations`, `file_operations`, `address_space_operations`
- Path lookup, dentry and inode caches, RCU-walk vs ref-walk
- Mounting: `file_system_type`, mount namespaces, new mount API (`fsopen`, `fsmount`)
- Pseudo filesystems: procfs, sysfs, debugfs, tmpfs, devtmpfs
- **Checkpoint:** a minimal RAM-backed filesystem module that mounts and lists one file.

## Module B3: Page cache and writeback
- `address_space`, xarray, folios
- Read path: `filemap_read()`, readahead window
- Write path: dirtying, `write_begin`/`write_end`, iomap
- Writeback: flusher threads, `dirty_ratio`, `dirty_background_ratio`, `dirty_expire_centisecs`
- `sync`, `fsync`, `fdatasync`, `sync_file_range`
- File mmap, file-backed page faults, `msync`
- Reclaim and its interaction with dirty and writeback pages
- **Checkpoint:** watch Dirty and Writeback in `/proc/meminfo` fill and drain during a large write.

## Module B4: Filesystems
- On-disk structures: superblock, inodes, bitmaps, extents, directories
- ext4: block groups, extents, delayed allocation, jbd2 modes (journal, ordered, writeback)
- XFS: allocation groups, B+trees, delayed logging
- btrfs: CoW B-trees, checksums, snapshots, subvolumes
- Flash filesystems: F2FS (on FTL media), UBIFS and JFFS2 (on raw NAND via UBI/MTD)
- Read-only and layered: SquashFS, EROFS, OverlayFS
- FUSE
- Crash consistency: journaling vs CoW, ordering, the role of flush/FUA
- **Checkpoint:** use `debugfs` and `dumpe2fs` on an ext4 image to locate a file's inode and data blocks by hand.

## Module B5: Block layer
- `gendisk`, `block_device`, partitions (MBR, GPT)
- `struct bio`, `bio_vec`; splitting, merging, chaining
- `struct request`, plugging and unplugging
- blk-mq: per-CPU software queues, hardware dispatch queues, `blk_mq_tag_set`, `blk_mq_ops` (`queue_rq`, `complete`, `timeout`)
- Mapping hardware contexts to NVMe queue pairs and CPUs
- I/O schedulers: `none`, `mq-deadline`, `bfq`, `kyber`
- Flush, FUA, discard/TRIM, write zeroes, zoned block devices
- Completion: IRQ, softirq, polled completion
- Queue limits and tunables in `/sys/block/<dev>/queue/` (`max_sectors_kb`, `nr_requests`, `rotational`, `scheduler`)
- cgroup v2 I/O control: `io.max`, `io.latency`, `io.cost`
- **Checkpoint:** a minimal blk-mq RAM disk driver (reference: `drivers/block/null_blk/`) that survives a `fio` run.

## Module B6: Stacking drivers
- Device mapper: targets, tables, `dmsetup`
- Targets: dm-linear, dm-crypt, dm-verity, dm-thin, dm-snapshot, dm-integrity
- LVM2 on device mapper
- md software RAID: RAID 0/1/5/6/10, resync, write-intent bitmap
- **Checkpoint:** dm-verity over a SquashFS image; show a read failing after one block is corrupted.

## Module B7: Storage device drivers
**NVMe host driver** (`drivers/nvme/host/`)
- `pci.c` probe: BAR mapping, controller disable/enable, admin queue setup
- Identify, I/O queue creation, mapping queues to blk-mq hardware contexts
- Building PRPs/SGLs from a request's scatterlist; doorbell writes
- Completion: phase tag, CQ head doorbell, per-queue MSI-X vectors
- Timeouts, controller reset, multipath, `nvme-cli`
- NVMe target (`drivers/nvme/target/`) and NVMe/TCP

**SCSI and ATA**
- `scsi_host_template`, `sd`, `sg`, error handler
- libata and AHCI (`drivers/ata/`) under the SCSI midlayer

**UFS** (`drivers/ufs/`)
- UFSHCD core, UTP transfer request descriptors, vendor host glue

**MMC/SD/eMMC** (`drivers/mmc/`)
- Host drivers (sdhci), card core, block driver, CQHCI command queueing

**virtio-blk** (`drivers/block/virtio_blk.c`)

**MTD and raw NAND** (`drivers/mtd/`)
- NAND controller drivers, ECC engines, bad block table, UBI

- **Checkpoint:** QEMU with an emulated NVMe drive; trace one I/O through `nvme_queue_rq()` and `nvme_irq()` using ftrace and the `nvme` tracepoints.

## Module B8: Asynchronous and high-performance I/O
- Legacy AIO (`libaio`) and its limits
- io_uring: SQ/CQ rings, SQE/CQE, registered buffers and files, SQPOLL, IOPOLL
- Polled vs interrupt-driven completion: latency vs CPU cost
- CPU, IRQ and NUMA affinity for storage queues
- User-space drivers: SPDK and VFIO (concepts)
- **Checkpoint:** `fio` comparison of psync, libaio and io_uring at queue depths 1 and 32.

---

# Part C: Embedded storage, design and debugging

## Module C1: Embedded Linux storage
- Media choice: raw NAND (MTD/UBI) vs eMMC vs UFS vs SD vs NVMe
- Booting from storage: BootROM and eMMC boot partitions, U-Boot `mmc`/`nand`/`ubi`/`nvme` commands; the Pi's firmware boot from SD, USB or NVMe
- Device tree nodes for storage controllers (sdhci, NAND, PCIe + NVMe)
- Partition layouts and A/B updates (RAUC, SWUpdate, Mender)
- Read-only root with a writable overlay
- Power-loss safety, wear management, RPMB for secure storage
- Buildroot/Yocto: filesystem image types, partitioning with `genimage` or `wic`
- **Checkpoint:** a Buildroot or Yocto image for the Pi with a read-only SquashFS root and a writable ext4 data partition.

## Module C2: Storage system design
- **NVMe queue design:** queues and depth per CPU, interrupt vector assignment, coalescing trade-offs
- **DMA descriptor ring design:** producer/consumer indices, doorbells, ownership bits, barriers, cache maintenance
- **SSD controller and FTL design:** mapping-table size vs DRAM, HMB, GC policy, over-provisioning
- **Embedded storage subsystem:** media selection, filesystem choice, power-fail safety, OTA layout
- **Memory bandwidth budget:** DDR bandwidth shared by CPU, display, DMA and storage at full NVMe throughput
- **End-to-end latency budget:** syscall → block layer → PCIe → controller → NAND, and where the time goes
- **Checkpoint:** a written design (diagram and trade-offs) for an Arm SoC storage subsystem with an NVMe SSD.

## Module C3: Debugging and performance analysis
- Observability: `iostat`, `/proc/diskstats`, `/sys/block/*/stat`, `lsblk`, `blkid`, `smartctl`, `nvme smart-log`
- Tracing: `blktrace`/`blkparse`/`btt`, block and NVMe tracepoints, ftrace, `perf`
- eBPF: `biolatency`, `biosnoop`, `biotop`, `ext4slower`, `bpftrace`
- `fio`: block size, queue depth, random vs sequential, read/write mix
- Test devices: `null_blk`, `scsi_debug`, `brd`, QEMU NVMe and virtio-blk, fault injection (`fail_make_request`)
- PCIe-side: AER logs, link retraining, `setpci`
- Common failures: hung tasks in D state, I/O timeouts and controller resets, filesystem corruption and `fsck`, DMA/cache coherency bugs
- **Checkpoint:** diagnose an injected I/O latency spike with `biolatency` and `blktrace`.

---

## References
- Kernel docs: `Documentation/block/`, `Documentation/filesystems/`, `Documentation/core-api/dma-api.rst`, `Documentation/nvme/`
- Specs: NVM Express base and command set, PCI Express Base, JEDEC DDR/LPDDR, JEDEC eMMC and UFS, ONFI
- Books: *Understanding the Linux Kernel* (Bovet, Cesati), *PCI Express System Architecture* (MindShare), *Memory Systems: Cache, DRAM, Disk* (Jacob et al.), *Inside Solid State Drives* (Micheloni et al.)
- Courses: InSkill DDR, PCIe and NVMe trainings; Bootlin kernel and embedded Linux material
- Tools: QEMU (`-device nvme`, `virtio-blk`), `fio`, `nvme-cli`, `blktrace`, bcc/bpftrace
