# Build

`src/AdrenalinePlus.cpp` is the complete source of `AdrenalinePlus.asi`. It is one file and only needs the header files of the VISE SDK (`sdk/include` from the VISE 1.0.1 source).

Built with zig 0.17.1:

```
zig c++ -target x86_64-windows-gnu -std=c++20 -O2 -s -shared -I<VISE>/sdk/include src/AdrenalinePlus.cpp -o AdrenalinePlus.dll
```

Then rename `AdrenalinePlus.dll` to `AdrenalinePlus.asi`.

SHA-256 of the released `AdrenalinePlus.asi` (0.1.0):

```
780357165ed78779eca20c201685ab72f85636a1fcbf3eb35b42e58e99b7aa76
```

## What it does

- Reads `AdrenalinePlus.ini` next to the plugin (`MaxShots`).
- Checks that the game is version 1.0.2.1. Otherwise the carry limit is left alone.
- Changes one number in the game's memory: how many shots of adrenaline you can carry. The original value is put back when the plugin is unloaded.
- Writes a few lines to the VISE log.

## What it does not do

- No internet access.
- No files are created or changed by the plugin itself, apart from the log lines through VISE.
- No other programs are started. It only reads and writes the memory of the game it runs in.
