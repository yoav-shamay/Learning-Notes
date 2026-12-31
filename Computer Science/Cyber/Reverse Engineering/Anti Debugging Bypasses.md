- A good option is to patch the binary to bypass the anti-debugging check, or skipping it during debugging.
- Note that debugging (sometimes) puts breakpoint instruction instead of the byte in the location of the breakpoint, which can trigger a difference if the file reads its own code. Hardware breakpoints solve this, though unavailable in WSL
- Putting breakpoints at libc itself won't impact the binary memory: 
- Replacing `/proc/self/status` with another file read, same for `/proc/self/exe` or `/proc/self/mem`
- Running a different script at root that reads memory using `/proc/self/mem` and maps using `/proc/self/maps` - pretty powerful as can control `.text` section code and also full stack including return addresses (in case of integrity checks)
- `LD_PRELOAD` can change libc functions without impacting anything else of the process

## Detecting anti debugging
- On linux - `/proc/self/status` read, search for `tracerpid` or similar.
- On linux - `/proc/self/mem` read as integrity / breakpoint check (`0xCC` replacing instructions - software breakpoints)
- Alternatively reading from the addresses that match the `.text` section of the binary
- On linux - `/proc/self/exe` as integrity check (Bypassable using dynamic cpatching)