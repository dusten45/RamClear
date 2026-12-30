# Ram Clear

[Download RamClearSetup.exe](https://github.com/dusten45/RamClear/raw/refs/heads/main/RamClearSetup.exe) for Windows 11 (x64 or ARM64)

> [!NOTE]
> Microsoft Defender SmartScreen may show a warning when you run `RamClearSetup.exe` because the installer is unsigned.

Run the installer as an administrator. It selects the native build of [Microsoft Sysinternals RAMMap](https://learn.microsoft.com/sysinternals/downloads/rammap), verifies its Microsoft signature, and adds two Start menu shortcuts.

- **RAMMap** opens the memory viewer. Open it once to review the license terms.
- **Ram Clear** runs *Empty Working Sets* and *Empty Standby List* in order through an on-demand Windows task. Press **Enter** to dismiss the result.

## Disclaimer

This independent installer is unsigned. It downloads RAMMap directly from Microsoft and does not redistribute it. RAMMap is subject to the [Sysinternals Software License Terms](https://learn.microsoft.com/sysinternals/license-terms).
