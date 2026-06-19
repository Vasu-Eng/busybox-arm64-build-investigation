# BusyBox ARM64 Build Failure Investigation

## Overview

This repository documents the investigation, root cause analysis, patch creation, and validation of an ARM64 build failure encountered while cross-compiling BusyBox for Raspberry Pi 5.

The issue was reproduced on an ARM64 cross-compilation workflow and traced to an incorrect reference to an x86-specific SHA-NI implementation.

---

## Problem Statement

During BusyBox compilation, the build failed with:

```text
libbb/hash_md5_sha.c:1316:35:
error: 'sha1_process_block64_shaNI' undeclared
```

The error occurred while building BusyBox for ARM64 using an AArch64 cross-compilation toolchain.

---

## Environment

| Component       | Value                 |
| --------------- | --------------------- |
| Host OS         | Ubuntu 22.04.1 x86_64 |
| Target Board    | Raspberry Pi 5        |
| Architecture    | ARM64 (AArch64)       |
| BusyBox Version | 1.37.0                |
| Toolchain       | aarch64-linux-gnu-gcc |

---

## Investigation Process

The investigation consisted of:

1. Reproducing the build failure.
2. Identifying the source file responsible for the error.
3. Analyzing conditional compilation paths.
4. Verifying architecture-specific SHA-NI code.
5. Generating and applying a fix.
6. Validating successful compilation and installation.

Detailed documentation is available in the `docs/` directory.

---

## Root Cause

The ARM64 build referenced:

```c
sha1_process_block64_shaNI
```

which is an x86-specific SHA-NI implementation.

The symbol was being referenced when `ENABLE_SHA1_HWACCEL` was enabled, even on non-x86 architectures.

As a result, the compiler encountered an undefined symbol during ARM64 builds.

---

## Fix

The SHA-NI code path was restricted to x86 and x86_64 architectures:

```c
#if ENABLE_SHA1_HWACCEL && defined(__GNUC__) && \
   (defined(__i386__) || defined(__x86_64__))
```

The generated patch is available in:

```text
patches/0001-fix-arm64-shani-build.patch
```

---

## Validation

The patch was validated by:

* Rebuilding BusyBox for ARM64.
* Successfully generating the BusyBox binary.
* Successfully installing BusyBox into the target root filesystem.
* Verifying the absence of the original compilation error.

Validation details are documented in:

```text
docs/validation.md
```

---

## Repository Structure

```text
docs/
├── environment.md
├── reproduction.md
├── root-cause-analysis.md
└── validation.md

patches/
└── 0001-fix-arm64-shani-build.patch
```

---

## Skills Demonstrated

* Embedded Linux
* BusyBox
* ARM64 Cross Compilation
* Raspberry Pi 5
* Git
* Patch Creation
* Root Cause Analysis
* Debugging
* Build Systems
* Technical Documentation

---

## Outcome

Successfully reproduced, analyzed, patched, and validated an ARM64 BusyBox build failure caused by incorrect architecture-specific conditional compilation.
