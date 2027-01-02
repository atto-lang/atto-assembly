# Experimental v10 tenant modules: real calls

Status: DRAFT, and nothing implements it yet. The language owner decided on 2027-01-02 that AttoAssembly gets real function calls. The design below was written by Claude. v10 is [v9](v9-memory.md) plus one instruction. Like v9 it runs only inside a tenant VM, in the one Atto OS process that all tenants share, and AttoAssembly is not yet an approved format for untrusted code.

## Why

Up to v9 a compiler puts a copy of the called function in place of every call. That has two costs:

- **Size.** A function that is called from ten places counts ten times, and those of the functions it calls multiply. Programs of ordinary size reach the limit of 16,384 steps.
- **Recursion.** A function cannot call itself, so walking a tree or a nested value needs a stack that the program keeps by hand.

## Wire format

Everything not mentioned here is as in v9. Opcodes are hexadecimal. The version byte is 0a.

After the function count come the headers of all functions, and then their bodies in the same order. So a call can name a function that comes later. Each header and each body is as in v9.

| Opcode | Effect |
| --- | --- |
| 29 f | Call function f, which may be any but the entry and the start step. Take its arguments from the top of the stack, last argument on top, and push its results |
| 22 f | As before: a copy of an earlier function in place of the call |

A compiler for Atto can use 22 for small functions and 29 for the others.

## What a call means

- Both forms give the same results and the same traps, apart from the limits below.
- The callee has its own locals, and the extra ones start at zero. It cannot read or remove what its caller keeps.
- Memory of the turn, the mark M, the words of the state and the actor slots are those of the turn. All of its functions share them, as in v9.
- A trap in a function ends the whole turn with its status. Nothing that the turn did counts, and the actor restarts.

## Limits

| What | Most | When it is exceeded |
| --- | --- | --- |
| Steps of one function, with its copies and repeats | 16,384 | The program is refused |
| Steps of all functions of all programs of a tenant | 262,144 | The tenant is refused |
| The [other limits](limits.md) on one body | As before, for each function | The program is refused |
| Values on the stack of one function | 256 | The program is refused |
| Calls with 29 inside each other | 4,096 | Status 10, and the actor restarts |
| Native stack of one function | 64 KiB | The compiler refuses the program |
| Native stack of a turn | The tenant's `actor_stack_bytes`, or what the thread has | `StackOverflow`, and the actor restarts |

The depth is counted, so a recursion that never ends stops at the same place with every backend and on every machine. Frames that are unusually large can reach the limit of the native stack first. That is safe, but where it happens depends on the backend.

Functions that nothing calls are checked and count too.

## Validation

A validator reads all headers first, and then checks each body once. It never follows a 29, so its work grows only with the size of the program.

Some instructions are allowed only under the start step, or only if messages have a certain form: 43, 46, 47, 4b and 4e. In v9 a function with one of them could be called only where it is allowed. In v10 the same has to hold for every function that can be reached through any chain of calls. The validator collects what each function needs, adds the needs of those that it calls until nothing changes, and then checks the entry and the start step. Recursion needs no special case.

## What a backend must do

1. Compile 29 to a direct call. There is still no function pointer and no indirect call between functions of a guest.
2. Give a function what it needs of the turn as an argument that the guest cannot see. No guest value is ever an address.
3. Return a status from every function and check it after every call. A trap needs no unwinding and no signal.
4. Count the depth, and check it before the call.
5. Keep the limit of 64 KiB for every frame. The guard below the stack of a thread is 1 MiB, so no frame can step over it.
6. Keep every function out of line, unless the compiler can bound what it gains. Otherwise a compiler may copy functions into each other again, and the limits on compile time do not hold.
7. Mask each access in the function that makes it. A function may not rely on a check or a mask of its caller.

## What this changes for safety

- Return addresses of guest functions lie on the native stack. A guest cannot address that stack, so it cannot change one.
- A turn has many more returns than before. A processor guesses where a return goes, and another tenant may influence some of these guesses. That is the open point of [ATP-06](safety-evidence.md#atp-06-no-branch-that-another-tenant-can-steer). v10 makes it larger, and the page has to say so once v10 exists.
- A turn can use much more native stack. The runtime already bounds it, and has to keep a turn that overflows from affecting any other actor.

## Evidence needed before it is merged

- The same programs compiled once with 22 and once with 29 give the same results, on both backends and in the evaluator.
- Random programs with forward calls, calls of each other and recursion agree on both backends.
- Recursion without an end stops with status 10. The actor restarts, and other actors and tenants do not notice.
- Large frames in a deep recursion end with `StackOverflow`, and nothing outside the stack changes.
- A trap at any depth leaves no trace in the state.
- A turn is stopped at its deadline also deep inside calls.
- The machine code of every function has its masks.
- The slowest tenant that fits into the limits still compiles within the time that [limits](limits.md) gives.
