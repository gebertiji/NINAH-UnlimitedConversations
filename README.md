# NINAH-UnlimitedConversations
# NINAH-UnlimitedConversations

## Unlimited Conversations v0.1.2 (Experimental)

For No, I'm not a Human 1.4.11 (Windows x64 / IL2CPP).

## Purpose

An experimental mod designed to allow additional daytime conversations with residents without having to wait until the next day.

## Requirements

- No, I'm not a Human 1.4.11 (other versions not tested).
- [MelonLoader v0.7.5 Open-Beta](https://github.com/LavaGang/MelonLoader).
- [Microsoft .NET 10 SDK (x64)](https://dotnet.microsoft.com/download/dotnet/10.0), required to compile the source code.
- The project targets net6.0 for MelonLoader.
- Launch the game once with MelonLoader installed to generate IL2CPP assemblies.

## Installation

1. Back up your saves and close the game.
2. Extract the archive outside the game directory.
3. Run `BUILD.bat`.
4. Enter the full game directory without quotes.
5. After successful compilation, copy only `Compiled/UnlimitedConversations.dll` into the game's `Mods` folder.
6. Replace the older DLL if installed.
7. Launch the game and load a separate test save.

## Usage

- **F7:** Inspects the daily dialogue list and the latest living guest's talk count and dialogue index. If no guest is listed, it may report Wheelchair.
- **F8:** Attempts to advance the most recently talked-to eligible living guest's dialogue progression by one step using the game's `ApplyOneTalkFor` method.

Use F8 once after finishing a conversation, outside the dialogue screen, during daytime. Then interact with the guest again.

Do not spam the key.

Daily dialogue markers are removed only if the guest's talk count increases by exactly one.

## Compatibility and Testing

The previous v0.1.0 prototype was tested alongside:

- Load/Save Slots v0.1.0
- [GuestMultiplier v0.1.1](https://github.com/gebertiji/NINAH-GuestMultiplier)
- MelonLoader v0.7.5 Open-Beta

F7/F8 daily-marker access was verified in-game, but resetting markers alone did not unlock additional dialogue.

Version 0.1.2 introduces per-guest dialogue progression. Its ability to unlock new dialogue and its full compatibility have not yet been verified.

## Known Limitations

**This is an experimental release, not a stable version.**

- May skip dialogue or affect narrative progression.
- Energy and story restrictions are not explicitly removed.
- Additional dialogue functionality is not fully verified.
- Always use a backup or separate test save.
- Restore your backup if unexpected dialogue progression occurs.

## Uninstallation

1. Close the game.
2. Remove `Mods/UnlimitedConversations.dll`.
3. Restore your backup if necessary.

Removing the DLL does not undo previously saved dialogue progression.

## Credits

- Mod design, development direction and in-game testing: Gebertiji.
- ChatGPT: Code generation, debugging and documentation.
- Special thanks to the MelonLoader development team.

No game assets or third-party mod binaries are included.
