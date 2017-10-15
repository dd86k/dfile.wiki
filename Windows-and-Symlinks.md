While Posix compliant systems have a nice `realpath` function, getting the target of a soft symbolic link on Windows gets pretty coarse and is done via `DeviceIoControl`.

Symlink target support for Windows can be added via the `Symlink` version at compile time in the SDL configuration file.

# Current support
| Platform | Architecture | Type | Works? |
|---|---|---|---|
| DMD | x86 | File | Yes |
| | x86 | Directory | No |
| | x86_mscoff | File | Yes |
| | x86_mscoff | Directory | No |
| | x86_64 | File | Yes |
| | x86_64 | Directory | Yes |
| LDC2 | x86 | File | No |
| | x86 | Directory | No |
| | x86_64 | File | No |
| | x86_64 | Directory | No |

Tested with DMD v2.075.0 and LDC2 v1.3.0 on Windows 10 x64.