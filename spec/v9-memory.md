# Experimental v9 tenant modules: memory of a turn, strings and arrays

Status: DRAFT. The [validator](https://github.com/atto-lang/atto-assembly-validator.rs) checks it, and both backends compile it to the same behaviour in the real tenant VM. v9 is [v8](v8-words.md) plus values of a size that only the running program knows: text, bytes and arrays, in messages, replies and state. Like v8 it runs only inside a tenant VM, in the one Atto OS process that all tenants share, and AttoAssembly is not yet an approved format for untrusted code.

## Why

Up to v8 every value is a fixed number of words. An Atto program needs `string` and arrays, so it needs memory that it can ask for, and a limit that ends the turn and not the process.

Atto values have one owner. So a compiler can place the values of a turn one after the other in one block of memory and give back the newest first. That needs no allocator, and keeps the part that has to be trusted small: one block for each turn, checked and masked as before.

## Wire format

Everything not mentioned here is as in v8. The version byte is 09. The header goes on with

1. the log2 of S, the size of the memory of a turn: 0c to 14, 4 KiB to 1 MiB,
2. the turn mode byte,
3. K in two bytes, the bytes of the kept words: a multiple of 8, at most 4,096,
4. the log2 of L, the most bytes of the tail of the state: 06 to 10, or 00 for no tail,
5. a byte with the tails: bit 0 for messages and bit 1 for replies,
6. the words of a message,
7. the start byte: 00, 01 and the words, or 02, the words, and the log2 of the most bytes of the tail, 06 to 10,
8. the function count, 1 to 64.

The limits of 4 and 7 may not be above S, because such a tail has to fit in the memory of a turn. K and L above 0 need turn mode 01, serial, as does a start step. The start step and the entry may each have 16,384 steps with all calls expanded. [Limits](limits.md) lists this and the other limits on what a tenant may have compiled.

## Memory of a turn

The memory belongs to the turn. Turns that overlap do not share it, and nothing in it is kept. A mark M says how much of it is in use.

- Every access must end at or below M, or it traps with status 3. It is also masked to S, so a mispredicted check stays inside.
- Memory is zero when a program takes it. A turn never sees what another turn left.

| Opcode | Effect |
| --- | --- |
| 48 | Pop a size. Push M, then raise M by the size, rounded up to a multiple of 8. Trap with status 9 if the size is negative or M would be above S |
| 49 | Push M |
| 4a | Pop a number and set M to it. Trap with status 3 if it is negative, above M or not a multiple of 8 |
| 76 | Pop an offset. Push the byte there, 0 to 255 |
| 77 | Pop a value, then an offset. Store the low byte of the value |
| 78 | Pop a length, a source and a destination. Copy so many bytes. The two may overlap |
| 79 | Pop a length and two offsets. Push how the bytes at the first compare with those at the second: -1, 0 or 1 |

All of these numbers are i64, and so are the offsets of 30, 31, 74 and 75. A negative one traps with status 3. 50 to 53 are refused, because no turn shares memory with another.

78 and 79 check both ranges before they touch a byte. They cost one step and, for the deadline, as much time as they take.

## Tails

A message, the arguments of a start step, a reply and the state each have words, and may also have a tail: any number of bytes after the words.

- When a turn starts, the tail of its message is at offset 0 of its memory, and M is its length, rounded up to a multiple of 8. In the start step it is the tail of the arguments.
- Bit 17 of the shape word says that there is a tail. It may be empty. A message with the bit for a module that declares no tail, or one without it for a module that does, ends with status 4. So does a tail longer than S. After a restart the start step may have run by then.

| Opcode | Effect |
| --- | --- |
| 4b | Push the length of the tail. Only where the message, or the arguments, have one |
| 4c words | Send, as 41, with a tail: a length on top, an offset below it, then the words and the slot |
| 4d k l words | Start an actor, as 45, with a tail in the same way. l is the log2 from the header of kind k. Push 0 if the tail is longer |
| 4e | Pop a length and an offset. They are the tail of the reply, which is read when the turn ends. Trap with status 5 if there is no room for it. Only in the entry, and only if replies have a tail |

A word of a message can say where in the tail a string or an array is. The format does not know that, and neither does the host. Words come from another actor of the same tenant and may be wrong, and then the access is checked like any other.

The receiver sees the bytes from offset 0. So a compiler writes what it sends into one block and counts offsets from its start.

## State

| Opcode | Effect |
| --- | --- |
| 54 n | Push word n of the state. n has two bytes and is below K / 8 |
| 55 n | Pop a value and store it there |
| 56 | Take memory, as 48, and copy the tail of the state there. Push its offset, then its length |
| 57 | Pop a length and an offset. This is the tail of the state once the turn commits. Trap with status 9 if the length is above L |

Before the first commit the words are zero and the tail is empty. 56 after 57 in one turn gives the new tail.

The stored bytes hold the version, two copies of the words, and two places for the tail. The words have one more that the guest cannot name: the length of the tail and its place. 57 writes to the place that the last commit does not use, and changes that word. The commit then makes both valid in one step, and a turn that fails leaves the old tail as it was. So a large state costs something only in a turn that changes it.

## Limits

| What | Limit | When it is exceeded |
| --- | --- | --- |
| Memory of a turn | S, at most 1 MiB | Status 9, and the actor restarts |
| Tail of the state | L, at most 64 KiB | Status 9, and the actor restarts |
| Tail of the arguments of a start | At most 64 KiB, as the kind says | The start is refused |
| Tail of a message | The tenant's `max_payload_bytes`, less the words | The send is refused |
| Tail of a reply | The tenant's `max_reply_bytes`, less the words | Status 5, and the actor restarts |
| All memory of a tenant | The tenant's own limit | The actor does not start |

An actor is charged for the memory of its turns when it starts: for one turn if it is serial, and otherwise for as many as may run at once. So a tenant cannot take more by running more turns, and no turn fails because another tenant has much in use.

## What does not change

- The guest never sees an address, and a reference to an actor is never a number.
- Nothing in a tail is a reference. An array of actors is not possible in v9.
- No access leaves the memory of its turn, also when a check is mispredicted. 78 and 79 mask the offset of every single access, also in the last round of a loop.

## Not in v9

References in arrays and in state, recursion, turns that wait, and memory that two turns share.
