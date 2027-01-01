# Experimental v5 tenant modules

v5 is [v4](v4-tenant.md) with turns of one actor that may overlap, an instruction that reads the turn's input, and atomic memory access. Like v4 it runs only inside a tenant VM, in the one Atto OS process that all tenants share. It is provisional, and AttoAssembly is not yet an approved format for untrusted code.

The [validator](https://github.com/atto-lang/atto-assembly-validator.rs), the [Cranelift backend](https://github.com/atto-lang/atto-assembly-aot.cranelift) and the [LLVM backend](https://github.com/atto-lang/atto-assembly-aot.llvm) implement it.

## Wire format

Everything not mentioned here is as in v4. Opcodes are hexadecimal.

The version byte is 05. The memory size byte follows it, then a turn mode byte, then the function count.

| Turn mode | Meaning |
| --- | --- |
| 00 | Ordinary. Turns of one actor may overlap, up to the tenant's `max_parallel_turns` |
| 01 | Serial. One turn at a time |

The tenant chooses the mode. It is not a safety measure, and the host does not impose it.

| Opcode | Effect |
| --- | --- |
| 43 | Push the four bytes this turn received |
| 50 | Pop an offset. Push the word there |
| 51 | Pop a value, then an offset. Store the value |
| 52 k | Pop a value, then an offset. Combine the value with the word there and push the old word. k is 00 add, 01 and, 02 or, 03 xor, 04 swap |
| 53 | Pop a new value, an expected value, then an offset. If the word there equals the expected value, replace it. Push the old word either way |

None of these needs the actor effect. Each costs one step.

## Atomic access

50 to 53 are sequentially consistent and work on four little-endian bytes. An offset above the memory size minus 4 traps with status 3, as for plain access. An offset that is not a multiple of 4 then traps with status 6. The offset is also masked to an aligned address inside the memory, so a mispredicted check stays there.

A serial module may use them too.

## Overlapping turns

Turns of one actor share its memory and its 16 actor slots. Each turn has its own input, locals and reply. v5 does not write the input to offset 0.

- Plain loads and stores (30 and 31) that race with another turn give some mix of the stored bytes. They cannot reach outside the memory, whatever another turn does to an offset between its check and its use.
- Slot reads and writes are atomic. If two turns start an actor in the same slot, both actors run and the slot keeps one of them.
- A trap ends one turn. The turns beside it continue, and the trapped turn's stores remain. A lock it held stays held.
- A deadline or a kill ends every turn of the actor. A restart then clears its memory and slots.

A turn can wait for another by reading memory in a loop. It holds a carrier while it does, and its deadline still applies. There is no instruction yet that waits without running.

Two overlapping turns can build a precise clock. The [tenant profile](https://github.com/atto-lang/atto-spec/blob/main/proposals/attoassembly-tenant-profile-v1.md) assumes that an attacker has one.
