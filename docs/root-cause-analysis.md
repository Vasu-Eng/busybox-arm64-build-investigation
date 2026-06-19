## Obervation 

Compilation fails on ARM64.

## Investigation

grep -R sha1_process_block64_shaNI 


## Explaination 

SHA-NI is an Intel x86 instruction set extension.

ARM64 processors do not implement SHA-NI.

The code incorrectly references
sha1_process_block64_shaNI
when ENABLE_SHA1_HWACCEL is enabled,
even on non-x86 architectures.



