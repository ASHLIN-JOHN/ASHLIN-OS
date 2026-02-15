# Building a Minimal RAM-Based Pseudo Filesystem in a Bare-Metal Raspberry Pi Kernel (ASHLIN OS)

This tutorial walks you through building a **tiny bare-metal OS kernel** for Raspberry Pi named **ASHLIN OS**, with a **minimal in-memory filesystem**.

The goal is to implement something like early teaching kernels: simple, explicit, and easy to reason about.

---

## 1) Conceptual Overview and Memory Diagram

We will build a filesystem that lives entirely in RAM using a **fixed-size array of nodes**.

Each node is one directory entry. In this minimal version, each entry stores:

- `used`: whether this slot is occupied.
- `type`: directory or file.
- `name`: short null-terminated name.

Because this is a first-step teaching filesystem, we use a **flat namespace** (single-level):

- No nested paths (`/home/user` not supported yet).
- Entries are looked up by name in one global table.
- `mkdir`, `rmdir`, and `ls` operate on that table.

### Why this design?

- No dynamic memory allocator required.
- No libc needed.
- Very predictable behavior.
- Easy to debug over UART.

### RAM Layout (conceptual)

```text
Low Memory
+-----------------------------------------------------------+
| Boot code (.text.boot)                                   |
+-----------------------------------------------------------+
| Kernel code/data (.text/.rodata/.data/.bss)              |
|  - UART driver                                            |
|  - FS code                                                |
|  - kernel_main                                            |
+-----------------------------------------------------------+
| Filesystem table in .bss (fs_nodes[MAX_FS_NODES])        |
|                                                           |
|  [0] used=1 type=DIR  name="etc"                         |
|  [1] used=1 type=DIR  name="bin"                         |
|  [2] used=0 type=--   name=""                            |
|  [3] used=1 type=FILE name="note" (reserved for future) |
|  ...                                                      |
+-----------------------------------------------------------+
| Stack                                                     |
+-----------------------------------------------------------+
High Memory
```

Think of `fs_nodes[]` as a tiny in-RAM “directory table.” Operations just scan and modify this array.

---

## 2) Complete Minimal Code Example

Below is a minimal project layout and full source code.

### Project Layout

```text
ashlin-os/
  boot.S
  linker.ld
  kernel.c
  uart.h
  uart.c
  fs.h
  fs.c
```

> The addresses below target classic Raspberry Pi MMIO mapping (e.g., Pi 2/3 with PL011 UART at `0x3F201000`). If your board differs (Pi 4 often uses `0xFE...`), adjust MMIO base.

---

### `boot.S`

```asm
/* boot.S - minimal ARM32 startup for ASHLIN OS */
.section .text.boot
.global _start
.extern kernel_main

_start:
    /* Set up a simple stack pointer.
       Must match a safe RAM address for your board/linker map. */
    ldr sp, =0x80000

    /* Jump into C kernel entry */
    bl kernel_main

hang:
    b hang
```

---

### `linker.ld`

```ld
/* linker.ld - place kernel in RAM at 0x8000 */
ENTRY(_start)

SECTIONS
{
    . = 0x8000;

    .text : {
        KEEP(*(.text.boot))
        *(.text*)
    }

    .rodata : {
        *(.rodata*)
    }

    .data : {
        *(.data*)
    }

    .bss : {
        __bss_start = .;
        *(.bss*)
        *(COMMON)
        __bss_end = .;
    }
}
```

---

### `uart.h`

```c
#ifndef UART_H
#define UART_H

void uart_init(void);
void uart_putc(char c);
void uart_puts(const char *s);

#endif
```

---

### `uart.c`

```c
#include "uart.h"

/* Raspberry Pi PL011 UART (Pi 2/3 MMIO base) */
#define MMIO_BASE       0x3F000000U
#define UART0_BASE      (MMIO_BASE + 0x201000)

#define UART0_DR        ((volatile unsigned int *)(UART0_BASE + 0x00))
#define UART0_FR        ((volatile unsigned int *)(UART0_BASE + 0x18))
#define UART0_IBRD      ((volatile unsigned int *)(UART0_BASE + 0x24))
#define UART0_FBRD      ((volatile unsigned int *)(UART0_BASE + 0x28))
#define UART0_LCRH      ((volatile unsigned int *)(UART0_BASE + 0x2C))
#define UART0_CR        ((volatile unsigned int *)(UART0_BASE + 0x30))

/* FR register bits */
#define FR_TXFF         (1U << 5)

static void mmio_write(volatile unsigned int *reg, unsigned int value) {
    *reg = value;
}

static unsigned int mmio_read(volatile unsigned int *reg) {
    return *reg;
}

void uart_init(void) {
    /* Disable UART */
    mmio_write(UART0_CR, 0x00000000);

    /* Simple baud setup (board-specific clock assumptions) */
    mmio_write(UART0_IBRD, 1);
    mmio_write(UART0_FBRD, 40);

    /* 8-bit, no parity, 1 stop bit, FIFO enabled */
    mmio_write(UART0_LCRH, (1U << 4) | (3U << 5));

    /* Enable UART, TX, RX */
    mmio_write(UART0_CR, (1U << 0) | (1U << 8) | (1U << 9));
}

void uart_putc(char c) {
    /* Wait while TX FIFO is full */
    while (mmio_read(UART0_FR) & FR_TXFF) {
        /* spin */
    }
    mmio_write(UART0_DR, (unsigned int)c);
}

void uart_puts(const char *s) {
    while (*s) {
        if (*s == '\n') {
            uart_putc('\r');
        }
        uart_putc(*s++);
    }
}
```

---

### `fs.h`

```c
#ifndef FS_H
#define FS_H

#define FS_MAX_NODES 16
#define FS_NAME_MAX  16

enum fs_node_type {
    FS_NODE_FILE = 0,
    FS_NODE_DIR  = 1
};

typedef struct {
    unsigned char used;
    unsigned char type;
    char name[FS_NAME_MAX];
} fs_node_t;

void fs_init(void);
int fs_mkdir(const char *name);
int fs_rmdir(const char *name);
void fs_ls(void);

#endif
```

---

### `fs.c`

```c
#include "fs.h"
#include "uart.h"

static fs_node_t fs_nodes[FS_MAX_NODES];

static int str_eq(const char *a, const char *b) {
    while (*a && *b) {
        if (*a != *b) {
            return 0;
        }
        a++;
        b++;
    }
    return (*a == '\0' && *b == '\0');
}

static int str_len(const char *s) {
    int n = 0;
    while (*s++) {
        n++;
    }
    return n;
}

static void str_copy(char *dst, const char *src, int max) {
    int i = 0;
    while (i < max - 1 && src[i]) {
        dst[i] = src[i];
        i++;
    }
    dst[i] = '\0';
}

void fs_init(void) {
    int i;
    for (i = 0; i < FS_MAX_NODES; i++) {
        fs_nodes[i].used = 0;
        fs_nodes[i].type = FS_NODE_FILE;
        fs_nodes[i].name[0] = '\0';
    }
    uart_puts("[fs] initialized\n");
}

int fs_mkdir(const char *name) {
    int i;

    if (!name || str_len(name) == 0 || str_len(name) >= FS_NAME_MAX) {
        return -1;
    }

    /* Reject duplicates */
    for (i = 0; i < FS_MAX_NODES; i++) {
        if (fs_nodes[i].used && str_eq(fs_nodes[i].name, name)) {
            return -2;
        }
    }

    /* Find free slot */
    for (i = 0; i < FS_MAX_NODES; i++) {
        if (!fs_nodes[i].used) {
            fs_nodes[i].used = 1;
            fs_nodes[i].type = FS_NODE_DIR;
            str_copy(fs_nodes[i].name, name, FS_NAME_MAX);
            return 0;
        }
    }

    return -3; /* Table full */
}

int fs_rmdir(const char *name) {
    int i;

    if (!name || str_len(name) == 0) {
        return -1;
    }

    for (i = 0; i < FS_MAX_NODES; i++) {
        if (fs_nodes[i].used && str_eq(fs_nodes[i].name, name)) {
            if (fs_nodes[i].type != FS_NODE_DIR) {
                return -2;
            }
            fs_nodes[i].used = 0;
            fs_nodes[i].type = FS_NODE_FILE;
            fs_nodes[i].name[0] = '\0';
            return 0;
        }
    }

    return -3; /* Not found */
}

void fs_ls(void) {
    int i;
    uart_puts("[fs] ls\n");

    for (i = 0; i < FS_MAX_NODES; i++) {
        if (fs_nodes[i].used) {
            uart_puts("  ");
            if (fs_nodes[i].type == FS_NODE_DIR) {
                uart_puts("<DIR> ");
            } else {
                uart_puts("<FILE>");
            }
            uart_puts(fs_nodes[i].name);
            uart_puts("\n");
        }
    }
}
```

---

### `kernel.c`

```c
#include "uart.h"
#include "fs.h"

static void print_result(const char *op, const char *name, int rc) {
    uart_puts(op);
    uart_puts(" '");
    uart_puts(name);
    uart_puts("' -> ");

    if (rc == 0) {
        uart_puts("OK\n");
    } else {
        uart_puts("ERR\n");
    }
}

void kernel_main(void) {
    uart_init();
    uart_puts("\nASHLIN OS booting...\n");

    fs_init();

    print_result("mkdir", "etc", fs_mkdir("etc"));
    print_result("mkdir", "bin", fs_mkdir("bin"));
    print_result("mkdir", "tmp", fs_mkdir("tmp"));

    fs_ls();

    print_result("rmdir", "bin", fs_rmdir("bin"));
    print_result("rmdir", "nope", fs_rmdir("nope"));

    fs_ls();

    uart_puts("ASHLIN OS done.\n");

    while (1) {
        /* idle */
    }
}
```

---

### (Optional) Example build commands

```bash
arm-none-eabi-gcc -c boot.S -o boot.o -mcpu=arm1176jzf-s -ffreestanding -nostdlib
arm-none-eabi-gcc -c kernel.c -o kernel.o -ffreestanding -nostdlib
arm-none-eabi-gcc -c uart.c -o uart.o -ffreestanding -nostdlib
arm-none-eabi-gcc -c fs.c -o fs.o -ffreestanding -nostdlib
arm-none-eabi-ld -T linker.ld -o kernel.elf boot.o kernel.o uart.o fs.o
arm-none-eabi-objcopy kernel.elf -O binary kernel.img
```

(Use CPU flags and boot image format appropriate for your exact Pi model/boot flow.)

---

## 3) How the FS Table Works in Memory

Your filesystem state is this global array:

```c
static fs_node_t fs_nodes[FS_MAX_NODES];
```

Each slot is one possible entry:

- `used = 0`: free slot.
- `used = 1`: active entry.
- `type = FS_NODE_DIR` or `FS_NODE_FILE`.
- `name[]`: ASCII name of the entry.

### Adding entries (`mkdir`)

1. Validate name length.
2. Scan for duplicate name.
3. Scan for first free slot (`used == 0`).
4. Fill slot and set `used = 1`.

### Removing entries (`rmdir`)

1. Find matching name.
2. Ensure node type is directory.
3. Mark slot free (`used = 0`) and clear name.

### Listing entries (`ls`)

Loop over all nodes and print only `used == 1` entries.

### Flat namespace limitation

Because there is no `parent_index`, no inode tree, and no path parser:

- You cannot create nested paths.
- `mkdir "etc"` and `mkdir "home"` coexist only as top-level names.

For a first OS filesystem, that is a feature, not a bug: you can validate correctness with very little code.

---

## 4) What You Just Built

You now have a real, educational bare-metal foundation for **ASHLIN OS**:

- A tiny ARM boot path (`_start` sets stack and jumps to C).
- A linked kernel image with explicit memory layout.
- A UART serial driver using direct MMIO (no libc, no Linux calls).
- A RAM-only pseudo filesystem with `fs_init`, `mkdir`, `rmdir`, and `ls`.

This is exactly the kind of incremental design used in operating systems courses and early kernel bring-up.

---

## 5) Logical Next Steps

Once this minimal FS works reliably, grow it in stages:

1. **Nested directories**
   - Add `parent` index in each node.
   - Parse simple paths like `/etc` and `/home`.

2. **File contents**
   - Add fixed-size data blocks in RAM.
   - Implement `create`, `write`, `read`, and `rm`.

3. **Metadata**
   - Add size, timestamps (or tick counters), and permissions.

4. **Persistence**
   - Save/load FS state to SD card sectors.
   - Add a tiny superblock + block bitmap.

5. **Kernel/user boundary**
   - Expose FS through syscall-like interfaces.
   - Keep FS internals private to kernel code.

6. **Shell parser**
   - Accept UART commands (`mkdir`, `ls`, `rmdir`) interactively.
   - Parse whitespace and arguments safely.

7. **Error reporting improvements**
   - Return richer error codes and map them to readable messages.

If you build these one at a time, you’ll evolve from a demo FS to a practical micro-filesystem for ASHLIN OS.

---

## Expected UART Demo Output

A typical boot log would look like:

```text
ASHLIN OS booting...
[fs] initialized
mkdir 'etc' -> OK
mkdir 'bin' -> OK
mkdir 'tmp' -> OK
[fs] ls
  <DIR> etc
  <DIR> bin
  <DIR> tmp
rmdir 'bin' -> OK
rmdir 'nope' -> ERR
[fs] ls
  <DIR> etc
  <DIR> tmp
ASHLIN OS done.
```

That output proves your in-memory FS is being mutated by kernel code in real time.

---

You now have a compact, understandable baseline for experimenting with real operating system internals on Raspberry Pi under **ASHLIN OS**.
