# Environment

## Host Machine

OS:
Ubuntu 22.04.1 x86_64

## Target Platform

Board:
Raspberry Pi 5

Architecture:
ARM64 (AArch64)

## BusyBox Version

1_37_0

## Toolchain

aarch64-linux-gnu-gcc

## Build Command

make -j$(nproc) \
ARCH=arm64 \
CROSS_COMPILE=aarch64-linux-gnu-
