# Reproduction

## Build Command

```bash
make -j$(nproc) \
ARCH=arm64 \
CROSS_COMPILE=aarch64-linux-gnu-


## Error

libbb/hash_md5_sha.c:1316:35:
error:
'sha1_process_block64_shaNI'
undeclared
