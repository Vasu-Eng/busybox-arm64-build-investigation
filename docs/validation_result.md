# Validation

## Objective

Validate that the ARM64 BusyBox build failure caused by incorrect SHA-NI references is resolved after applying the fix.

## Test Environment

| Item            | Value                 |
| --------------- | --------------------- |
| Host OS         | Ubuntu 22.04.1 x86_64 |
| Target Platform | Raspberry Pi 5        |
| Architecture    | ARM64 (AArch64)       |
| BusyBox Version | 1.37.0                |
| Toolchain       | aarch64-linux-gnu-gcc |

---

## Build Validation

### Build Command

```bash
make -j$(nproc) \
ARCH=arm64 \
CROSS_COMPILE=aarch64-linux-gnu-
```

### Result

Build completed successfully.

No compilation errors were observed after applying the ARM64 SHA-NI fix.

---

## Installation Validation

### Installation Command

```bash
make \
ARCH=arm64 \
CROSS_COMPILE=aarch64-linux-gnu- \
CONFIG_PREFIX=rootfs \
install
```

### Result

BusyBox installed successfully into the target root filesystem.

BusyBox applet symbolic links were generated correctly inside the rootfs directory.

---

## Root Cause Verification

Original failure:

```text
libbb/hash_md5_sha.c:1316:35:
error: 'sha1_process_block64_shaNI' undeclared
```

Investigation showed that x86-specific SHA-NI code paths were being referenced during ARM64 compilation.

The fix restricted SHA-NI references to x86/x86_64 architectures using conditional compilation.

---

## Patch Validation

Modified condition:

```c
#if ENABLE_SHA1_HWACCEL && defined(__GNUC__) && \
   (defined(__i386__) || defined(__x86_64__))
```

The patch was successfully applied and the project rebuilt without errors.

---

## Outcome

* Successfully reproduced the original build failure.
* Performed root cause analysis.
* Generated and applied a patch.
* Successfully built BusyBox for ARM64.
* Successfully generated the target root filesystem.
* Validated the fix on an ARM64 cross-compilation workflow.
