# Build

`src/AdrenalinePlus.cpp` is the complete source of `AdrenalinePlus.asi`. It is one file and only needs the header files of the VISE SDK (`sdk/include` from the VISE 1.0.1 source).

Built with zig 0.17.1:

```
zig c++ -target x86_64-windows-gnu -std=c++20 -O2 -s -shared -I<VISE>/sdk/include src/AdrenalinePlus.cpp -o AdrenalinePlus.dll
```

Then rename `AdrenalinePlus.dll` to `AdrenalinePlus.asi`.

SHA-256 of the released `AdrenalinePlus.asi` (0.1.2):

```
9bbc01af71bc967c6d45ffa8074a45a94f678593391d3d73a49b1604c35c06b3
```

## What it does

- Reads `AdrenalinePlus.ini` next to the plugin (`MaxShots`).
- Checks that the game is version 1.0.2.1, by its build stamp and by the code that reads the item table. Otherwise the carry limit is left alone.
- Does this in a small thread right after the start, because the game cuts what you carry down to the limit it has when it reads the save.
- Changes one number in the game's memory: how many shots of adrenaline you can carry. The original value is put back when the plugin is unloaded.
- Writes a few lines to the VISE log.

## What it does not do

- No internet access.
- No files are created or changed by the plugin itself, apart from the log lines through VISE.
- No other programs are started. It only reads and writes the memory of the game it runs in.
