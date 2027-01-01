# Artifact keys

A tenant supplies a module. The host validates it, compiles it, and later loads the native library that came out. The artifact key ties that library to what it was built from.

## Contents

The compiler puts 48 bytes in every compiled tenant module, exported as `atto_artifact_key`: the 16-byte mark `ATTO-ARTIFACT-1` with its closing zero, then the 32-byte key.

The key is a SHA-256 hash of these parts, in order. Each part is preceded by its length as eight little-endian bytes.

1. The mark
2. The compiler: its source, its dependency list and its code generator's version
3. The target, the compiler settings and the CPU features
4. The guest ABI version, the padding and scratch sizes and the number of actor slots
5. The number of programs, then every program in order

A different compiler defines its own part 2, so its keys never match another's.

## Loading

1. Validate the tenant's programs and work out the key from them. Never take the key from the library.
2. Look up the library and its digest in a record that only the host can write.
3. Load it with both. In TenantVm that is `load_guest_library_with_key`. It checks the digest, that the mark occurs exactly once, and the key, before it maps any code.

If any check fails, compile the programs again.

## What it does not do

The key is not a signature. Anyone who can write a library can copy a key into it. The digest record is what stops a forged library. The key catches a genuine library used in the wrong place: another tenant's, one from an older compiler, or one for a different CPU.

The [Cranelift backend](https://github.com/atto-lang/atto-assembly-aot.cranelift) and the [LLVM backend](https://github.com/atto-lang/atto-assembly-aot.llvm) implement this. The LLVM backend uses a clang that the host supplies, so part 2 also covers its version.
