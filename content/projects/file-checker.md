---
title: "Turning file checking capabilities into a read primitive - FCSC2024"
summary: "My solution to the heap exploitation challenge \"File Checker\" from FCSC2024"
tags: ["pwn", "heap", "linux"]
draft: false
weight: 2026
---

## Challenge
Heap exploitation challenge **File Checker** from FCSC2024, [available on Hackropole](https://hackropole.fr/fr/challenges/pwn/fcsc2024-pwn-file-checker/).

## Technical stack
- Linux, glibc 2.39, x86-64
- Mitigations: NX, Canary, ASLR/PIE, Full RELRO

## Techniques & concepts
- UAF of stale pointers / double free
- fake chunk forging and chunk overlap
- large bin insertion abuse
- tcache poisoning (with safe-linking)
- filesystem used as a read oracle
- `FILE*` / `_IO_FILE` internals abuse
- ROP

## Summary
The program manages up to 5 heap buffers for file names, lets you free them, and lets you `fopen()` the path written in a given slot. A double free turns into a generic chunk-overlap primitive, which I leveraged to leak both libc and the heap: first by dumping an address on disk, dumping it again partially overwritten by `fopen`'s struct fields, and finally by bruteforcing it in two parts using fopen as an oracle.

With libc and heap leaked, the same overlap primitive escalates to tcache poisoning and arbitrary allocation/write. I used that to corrupt `_IO_2_1_stdout_`'s buffer pointers, turning the next print into an arbitrary memory leak, which I used to recover the location of the stack. A final arbitrary allocation writes a classic `system("/bin/sh")` ROP chain into the stack, triggered when leaving the main function.

## FileChecker internals
The binary exposes over a TCP socket 3 operations over 5 indexed slots, called `files`:
- **prepare(index)**: reads a length, `malloc`s `length+1` bytes (zeroed), reads a name into it, stores the pointer in `files[index]`.
- **clean(index)**: `free(files[index])`. The pointer is not cleared afterwards, and becomes stale.
- **handle(index, mode)**: `fopen(files[index], mode)` with `mode` one of `r`, `r+`, `a`, then immediately closes it. Only the success/error message is returned to the user.

> It also exposes a fourth operation, **exit()**, that terminates the program.

## How to leverage the initial bug
Calling `clean` twice on the same index frees the same chunk twice (a classic double free). My first idea was to use fastbin duplication to get an overlap primitive. Unfortunately, this requires at least 9 same-size frees in a row (fill tcache with 7, then free the last two slots in an A-B-A pattern to get a duplicate), and we only get 5 slots.

Instead, I forged a fake chunk inside a legitimate allocation, and abused a stale pointer to free the fake chunk. The only requirement is for the `size` field of the fake chunk to be consistent with the `prev_size` field of the chunk that would succeed the fake chunk. This fills one tcache slot with the fake chunk. If the legitimate allocation was large enough and is next to the top chunk, it will be consolidated with the top chunk when freed, resetting the state of the heap. The fake chunk remains in tcache, and can be allocated by calling malloc with the correct size. We therefore gain an **overlap primitive** in the heap.

{{< content-col >}}
<img src="/images/filechecker/overlap.svg" alt="overlap.svg" width="100%">
<div class="caption">The UAF primitive can be used to free a fake chunk and insert it into tcache. This will result in an overlap at the fake chunk's location when malloc is later called with the fake size.</div>
{{< /content-col >}}

## New capabilities and the need for a read primitive

Overlapping allocations unlock, via `prepare`, overwriting heap metadata. Unfortunately, ASLR and safe-linking are enabled, locking tcache poisoning behind knowledge of the address of the heap.

The only way to dump information from the program is to call `fopen` via `handle(index, mode)`. `a` mode creates a file whose path is pointed to by `files[index]`, and using a stale pointer we could for instance use a chunk's `next` (tcache) or `fd` (unsorted bin) field as the path data. `handle` can then be called with mode `r` or `r+`, as an oracle to check if a file exists. Unfortunately, without any knowledge of the current mapping, there are about 9 nibbles of entropy for each address (the 3 nibbles of the page offset are fixed). This translates to guessing/bruteforcing 9 nibbles, or **2^36** combinations in this case, which is not viable.

{{< content-col >}}
<img src="/images/filechecker/random_nibbles.svg" alt="random_nibbles.svg" width="80%">
{{< /content-col >}}


Another substantial constraint is that on the provided Docker image, the user we operate as, named *ctf*, has restricted permissions with respect to file creation. The only two folders it can create files in are `/tmp/` and `/home/ctf/`, and `fopen` in `a` mode cannot create subdirectories. This means that any address we want to dump on disk will have to be prepended such that the full path lands in one of these two directories. For instance, dumping address `0x123456789ABC` requires building the path `/tmp/BC9A78563412` (little-endianness results in less significant bytes being written first). 

The last relevant constraint is that malloc only returns 16 byte aligned addresses, which means a valid path additionally has to start at a 16 byte aligned address to be usable.

## Breakthrough to a libc leak: fopen

Each call to `prepare` will zero the allocated area. As established before, we however need to prepend, for instance, `/tmp/`, to any address we want to dump. This means any address in a valid path will have to be written AFTER the allocation for that path is made. This requires finding some operation that will write a heap or libc address without zeroing the preceding bytes. This will allow us to write the beginning of a valid path preemptively.

Fortunately, `fopen()` allocates an internal `struct locked_FILE` (glibc's `iofopen.c`) of a fixed size (`0x1d8` bytes here), laid out as `_IO_FILE_plus` (the FILE struct + a vtable pointer) followed by a lock and `_IO_wide_data`. The vtable pointer (`_IO_wfile_jumps`, a libc address) sits at the fixed offset `0x1d0`, which happens to both be 16 byte aligned and come right after 16 uninitialized bytes. Crucially, this structure is small enough to fit into tcache, and using our fake chunk technique, we can force the next `fopen` to overlap with an existing chunk. In this existing chunk, we write `/tmp////////////` at the appropriate offset, and the overlapping allocation from `fopen` will append the address of `_IO_wfile_jumps` to this valid path.

{{< content-col >}}
<img src="/images/filechecker/path_building.svg" alt="path_building.svg" width="100%">
<div class="caption">fopen's own allocation is used as a libc address writing primitive.</div>
{{< /content-col >}}


We can now dump the address of `_IO_wfile_jumps` as a file in `/tmp/` by simply calling `fopen` in `a` mode on a stale `files` entry that points at the path we just built. However, as mentioned previously, the 9 nibbles of entropy of that address cannot realistically be bruteforced as is. We need a way to split the bruteforce work into independent chunks.

My initial idea was to try to truncate the valid path from the end, byte by byte. Unfortunately, a `prepare` call, which can overwrite memory, is unsuitable. The allocations are 16 byte aligned, which means we cannot overwrite the last bytes of our address in isolation.

While investigating `struct locked_FILE`, I noticed the 4 byte `_mode` field is 16 byte aligned (just like `_IO_wfile_jumps`), but leaves the 4 upper bytes of its address untouched. The preceding 16 bytes are also uninitialized, which means it can overwrite just 4 bytes of our address without compromising the `/tmp/` prefix! Investigating further revealed that `_mode` is set to `-1`, i.e. `0xFFFFFFFF`, when fopen fails (the easiest setup is using an empty or invalid path). We can now replace part of our address with known bytes, decreasing the number of nibbles to bruteforce at once.


{{< content-col >}}
<img src="/images/filechecker/mode_overwrite.svg" alt="mode_overwrite.svg" width="100%">
<div class="caption">A second, failed fopen allocation partially overwrites the existing valid path, replacing unknown random bytes with known values.</div>
{{< /content-col >}}

> Note: allocations through fopen are used twice at different offsets. An additional fake chunk must be inserted into fopen's tcache bin between the two operations.

To summarize, two files can be created for the libc address. In this example, say we are trying to guess the libc address `0x123456789ABC`:
- We create the file `/tmp/BC9A78563412` (the address is in little-endian order, and is reversed when interpreted as a string)
- Then the file `/tmp/FFFFFFFF3412` (the lower bytes of the address are overwritten with `_mode`=`-1`)
- We bruteforce unknown bytes of the second file, using fopen as a file checking oracle. There are 4 unknown bytes, which only span **2^16** combinations.
- Since the 3 page offset nibbles `ABC` are fixed/deterministic, we can bruteforce the remaining 5 nibbles, `56789` in the original address (**2^20** combinations).
- We have now recovered the full address: `1234` + `56789` + `ABC`

{{< content-col >}}
<img src="/images/filechecker/bruteforce.svg" alt="bruteforce.svg" width="80%">
<div class="caption">fopen can be used as an oracle to check whether a file exists. The two files split the 9 random nibbles in one batch of 4 and one batch of 5. The maximum number of combinations to check goes down from 2^36 to 2^16+2^20, making bruteforce viable.</div>
{{< /content-col >}}

> Implementation details:
> **2^20** combinations could still be too many to bruteforce, but this is very feasible in this challenge:
> - Socat is used to handle client connections, which spawns a separate process for each connection. The file system is however shared, meaning we can use one or several separate TCP connections for the bruteforce step without worrying about the corrupted heap of the main process.
> - The program buffers user input, which means we can batch a bunch of commands together and minimize communication overhead

## Second leak: heap address, via large bin insertions
We recovered libc, which is a great target if we have arbitrary allocations. However, we still can't defeat safe-linking without knowing where the heap is located.

The heap leak makes use of the same oracle, with a slightly different setup. Heap metadata is a prime target for leaking heap addresses; however, we still need to prepend a path to each address, and this can corrupt other metadata and make us fail integrity checks. Fortunately, a large bin chunk's `fd` pointer is 16 byte aligned and susceptible to the same `_mode` trick from an overlapping `fopen` allocation. Large bin insertion also has weaker integrity checks than other operations such as linking/unlinking, and crucially doesn't verify the integrity of the chunk's `prev_size` and `size` fields that directly precede `fd`. Therefore, if we update `fd` using large bin insertion such that it now points to another chunk in the heap, we can use the same method as for libc to leak the heap as well.

The only real constraint I hit was an assertion on the second bit ("non-main-arena") of the `size` field, which gets set when writing the prefix `/tmp/////////////`, since `/` = 0x2F would set that bit (the content of `size` would then be `////////`). I instead switched to `/tmp/00011111111`, since `1` = 0x31 doesn't set that flag, and a known prefix is also compatible with the bruteforcing step.

{{< content-col >}}
<img src="/images/filechecker/heap_leak.svg" alt="heap_leak.svg" width="100%">
<div class="caption">Large bin insertion is abused to append a heap address to an existing path. Large bin insertion has weak checks on the prev_size, size and fd fields, which enables overwriting them with a path with few constraints.</div>
{{< /content-col >}}

Once the full path was written, I used the exact same process as for libc to bruteforce the heap address.

## Escalation - tcache poisoning to arbitrary allocation
With both libc and heap resolved, the overlap primitive is used once more, this time to overwrite a tcache entry's `next` pointer. Modern glibc protects that pointer with safe-linking (`next ^ (chunk_addr >> 12)`); with the heap base known, we can easily compute the chunk address and forge a valid protected next pointer. Allocating twice from the poisoned bin returns the corrupted next pointer, which enables **arbitrary allocations** to 16 byte aligned addresses, and since `prepare` also allows us to write at this location, we get an **arbitrary write primitive**.

## A better read primitive - corrupting `_IO_2_1_stdout_`
The filesystem oracle works, but is slow and has specific constraints on the addresses it can leak (mainly alignment and the integrity of preceding bytes). Using the arbitrary allocation primitive, we write directly into libc's `_IO_2_1_stdout_` FILE struct. Overwriting `_IO_write_base` / `_IO_write_ptr` with the target address, and `_IO_read_end` with the target address + size forces the program to flush whatever lives at that address directly to stdout. Since I know libc's base, I used that unconstrained read primitive to leak the stack address of `argv`, stored at a known offset in libc.

## Gaining control flow with a ROP chain
With the leaked stack address, I can compute the address of `main`'s saved rbp, which lives at a 16 byte aligned address, and precedes the return address of main. Tcache poisoning is used one last time to land directly on the stack frame, where I can overwrite the return address with a standard `ret2libc` chain: a stack-alignment gadget, then `pop rdi; "/bin/sh"; system()`. Leaving `main` through the program's own `exit` operation triggers the chain and spawns a shell.

## Takeaways
The challenge's only bug is a single UAF that doesn't clear freed pointers. All other primitives are built from that one vulnerability. A heap overlap escalates into dumping addresses to the filesystem. The filesystem is then used as an oracle to leak the heap and libc, which enables arbitrary writes through tcache poisoning. This write primitive is leveraged to get a better read primitive through corrupting file structs. Finally, with both a powerful read primitive and a powerful write primitive, the stack can easily be leaked and corrupted to gain control flow.

The hardest part by far was finding a way to make bruteforcing dumped addresses viable. The key insight was to use the program's own `fopen` as a write primitive, to partially overwrite a memory address through the use of the `_mode` field. Once libc and heap were known, the remainder of the chain follows a classic pattern to gain control flow through arbitrary read/writes.

## Exploit script

Disclaimer: the full exploit script is more involved/complex than the high-level overview. It involves a lot of `prepare` and `clean` calls I didn't explain in detail to set stale pointers to the correct addresses while keeping the heap state clean. The overarching principle however remains the same.

[Exploit code (python)](/files/filechecker/exploit.py)