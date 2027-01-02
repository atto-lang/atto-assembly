# Limits of a tenant's programs

The host compiles what a tenant supplies, so a tenant must not be able to keep the compiler busy for minutes. These limits hold for programs of v4 to v9. The validator checks them before a backend sees a program.

A **body** is the entry or the start step, with all of its calls and repeats in place. A function that nothing calls has to keep the limits too.

| What | Most |
| --- | --- |
| Size of a program | 65,536 bytes |
| Steps of one body | 4,096 up to v8, 16,384 in v9 |
| Steps of one body that read or replace the tail of the state (56, 57) | 16 |
| Steps of one body that use an actor slot (40 to 42, 44 to 46, 4C, 4D) | 1,024 |
| Steps of one body that take memory (48) | 1,024 |
| Programs of a tenant | 64 |
| Steps of all bodies of a tenant together | 262,144 |

A tenant that exceeds one of them is refused as a whole, before anything is compiled.

## Why some steps have their own limit

The time that an optimizing compiler needs can grow with the square of the number of such steps in one function. A module of 10 KB with 4,200 pairs of 56 and 57 took clang 226 seconds before there was a limit. No program compiled from Atto so far comes near one: the highest counts are 2, about 20 and 211.

A new instruction needs the same test. Fill a body with it, once with an empty stack and once with 200 values below it, and compile that with every backend.

With these limits the slowest set of programs that we could build, 19 programs of 13,540 steps, took clang 37 seconds and Cranelift 27 seconds on a hosted x86-64 runner. The conformance tests measure this.

## What the limits do not cover

They bound the work for one set of programs. How often a tenant may upload new ones is for the host to decide, and so is how many compilers run at once.
