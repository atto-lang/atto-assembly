# Experimental v8 tenant modules

v8 is [v7](v7-actors.md) with messages of several words, references to actors in them, and a step that starts an actor. Like v7 it runs only inside a tenant VM, in the one Atto OS process that all tenants share. It is provisional, and AttoAssembly is not yet an approved format for untrusted code.

The [validator](https://github.com/atto-lang/atto-assembly-validator.rs), the [Cranelift backend](https://github.com/atto-lang/atto-assembly-aot.cranelift) and the [LLVM backend](https://github.com/atto-lang/atto-assembly-aot.llvm) implement it, and the [conformance tests](https://github.com/atto-lang/atto-assembly-conformance) run it in the real tenant VM.

## Why

An Atto message is a class or an enum with several fields, and a field can be a reference to another actor. An actor also has `init` arguments and an `on_start` hook, which runs again after a restart. Up to v7 a message is one number, and an actor starts without arguments.

## Wire format

Everything not mentioned here is as in v7. Opcodes are hexadecimal. The header is ASCII ATAB, version byte 08, the memory size byte, the turn mode byte, two bytes K for the kept state, and then:

1. The words of a message: their count, 0 to 16, and a type for each.
2. The start byte: 00 for no start step, or 01 and then the words of its arguments, in the same form.
3. The function count.

| Word type | Meaning |
| --- | --- |
| 02 | An i64 |
| 03 | A reference to an actor |

A start step needs turn mode 01, serial. Turns that overlap would have to agree which of them starts the actor.

### Functions

- A function may have up to 64 parameters and locals together, instead of 16.
- In place of its result tag it has a count of results, 0 to 16, and a tag for each. A call pushes them in order, the last one on top.
- The results of the entry are the reply. They are all i64.
- With a start step, the function before the entry is that step. It has no parameters and no results. No function can call it.

### Instructions

| Opcode | Effect |
| --- | --- |
| 43 n | Push word n of the message, an i64 |
| 46 n | Pop a slot. Put the actor that word n refers to in that slot. Needs the actor effect |
| 41 words | Pop the words, the last one on top, then a slot. Send them to the actor in that slot. Push 1 if they were accepted, else 0 |
| 45 k words | Pop the words, then a slot. Start an actor of kind k with these arguments and keep it in that slot. Push 1, or 0 if it was refused, and then the slot is as it was |
| 47 | Push 1 until the start step has succeeded once, and 0 after that. Only in the start step and what it calls |

`words` is a count and the types, as in the header. For a reference the program gives the number of the slot that holds it, as an i32. An empty slot sends a reference to no actor, and the receiver gets an empty slot.

In the start step 43 and 46 read the arguments. A function that both the start step and the entry call may read only words that both have, with the same types.

40 starts an actor without a start step, and 45 one with a start step. A compiler knows all kinds of a module. It must refuse a program that uses the wrong one, or arguments of another shape than the step takes.

The start step and the entry each have their own limit of 4,096 steps.

## A reference cannot be made from a number

The guest never sees the value of a reference. There is no instruction that pushes one, and none that puts a number in a slot.

A message starts with eight bytes that say its shape, and compiled code writes them, not the guest:

| Bits | Meaning |
| --- | --- |
| 0 to 15 | The number of words |
| 16 | 1 for the arguments of a start step |
| 32 to 47 | Bit 32 + n is set if word n is a reference |

The words follow, eight little-endian bytes each. A turn first compares the length and the shape with what its module declares. Any difference ends the turn with status 4, and the actor goes on. So a number that another module of the same tenant sends is never taken for a reference.

Whoever calls an actor from outside the VM writes these bytes too. That is the embedder, which is trusted. A reference it passes on means something only in its own tenant: the host looks up every reference in the VM of the turn that uses it.

A reply is the words alone, and has no references.

## The start step

An actor with a start step gets its arguments as its first message. Anything else that comes before them ends its turn with status 4.

1. The first turn keeps the arguments, as part of the state, and commits. Nothing of the program has run yet.
2. Then it runs the start step, which commits like a turn of its own. The reply is empty.
3. After a restart the step runs again, with the arguments that were kept. It does so in the turn of the next message and before that message is looked at. It commits on its own, so a message that fails later does not undo it.

So a start step that fails is tried again, until the actor has failed too often and ends. Its memory has the state of the last commit. 47 tells a program whether to give its state the first values.

Arguments and messages can have the same words. Bit 16 keeps them apart.

## Limits

| What | Limit |
| --- | --- |
| Words in a message, in the arguments or in a reply | 16 |
| Parameters and locals of a function | 64 |
| Steps of the start step, and of the entry, with all calls expanded | 4,096 each |
| Stack frame of a turn | 64 KiB |
| Size of a module | 64 KiB |
| Functions | 16 |
| Values that are live at one time, with all calls expanded | 256 |
| Blocks inside each other | 32 |

Most of these are as in v7. They are checked before a backend sees the code, so a compiler fault that needs a very large function cannot be reached. There is no jump table. A backend refuses a turn whose stack frame is too large, because only it knows the size.

## Not in v8

Strings, arrays and other values of a size that the module does not know, recursion, turns that wait, and replies to an actor that sent a message. A compiler from Atto must refuse a program that needs them, and say which part it refuses.
