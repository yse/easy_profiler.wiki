## Context switch capturing
### Linux system with secure boot option is on
It seems that script for capturing a context switch events does not work on a linux based system with the secure boot option in BIOS turn on.
### Ubuntu 16.04 with old systemtap
It seems that `systemtap` version less than **3.1** does not work on `Ubuntu 16.04 (Linux 4.10.0-42-generic)`. There is **2.9** version by default on the system. You should build by yourself a new version of `systemtap` for example as shown [here](https://stackoverflow.com/a/46701152).