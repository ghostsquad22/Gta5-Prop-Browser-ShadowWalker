# GTA Prop Browser — Blender add-on by ShadowWalker

**Every GTA V object as a picture in Blender's Asset Browser. Drag a picture into the 3D view and the real object, with its materials and textures, is loaded from your own game.**

No 3D library to install, no picture pack to download, nothing to build: you install one small zip and you are ready.

## Video: how to install and use it

https://github.com/user-attachments/assets/4146b4fe-d4bc-4f9d-9a90-5fc0fd63eae3

*The video was recorded with version 0.6.1. The steps are exactly the same with the current version.*

## What it does

- **About 82,000 GTA V objects** (props, interior pieces, map pieces) shown as thumbnails in the Asset Browser, sorted by category.
- **Search by name**: type 3 letters or more in the Asset Browser search field.
- **Drag and drop**: the picture becomes the real object, with its mesh, materials and textures, read from your own copy of GTA V through your own copy of CodeWalker.
- **English or French** interface, chosen in the add-on preferences.

## Nothing is stored on your PC

- **No 3D files in a folder.** Each object is read from your game at the moment you drop it.
- **No pictures on your disk.** Thumbnails are streamed from GitHub, only for the category you open or the name you search. They go through a temporary folder that is emptied when Blender closes.
- Keeping the dropped objects or the pictures on disk is possible, but only if you ask for it in the preferences.

## Light and optimized

- The whole add-on is **one zip of about 215 KB**.
- No asset pack: a library holding every object would weigh several GB. Here there is none.
- Only the pictures you actually look at are downloaded.
- Objects are built by a compiled (native) core: once the link with CodeWalker is started (a few seconds, once per Blender session), a dropped object usually appears in a fraction of a second.

## Requirements

| | |
|---|---|
| System | Windows 64-bit |
| Blender | 4.4.0 or newer. **Tested with Blender 4.4.0, 4.5.17, 5.0.1, 5.1.0, 5.2.3 and 5.3.0** (the same zip works for all of them) |
| Game | GTA V Legacy (the edition FiveM uses), your own legally owned copy |
| CodeWalker | CodeWalker 30 (tested with dev46, dev47 and dev48) |
| Internet | Needed for the pictures |

## Download

Get **`gta_prop_browser-0.6.3.zip`** from the [Releases page](https://github.com/ghostsquad22/Gta5-Prop-Browser-ShadowWalker/releases/latest). Do not unzip it.

## Install

1. In Blender: **Edit > Preferences > Get Extensions**, click the arrow at the top right, then **Install from Disk…** and choose the zip.
2. Open the preferences of the add-on (**Preferences > Add-ons > GTA Prop Browser**):
   - choose your language;
   - **GTA V** folder: usually found automatically;
   - **CodeWalker** folder: the folder that contains `CodeWalker.Core.dll`.
3. Open an **Asset Browser**, choose the **GTA V** library, open a category or type a name.
4. Drag an object into the 3D view. Enjoy!

The first time it is enabled, the add-on ticks Blender's **Allow Online Access** option itself (Preferences > System > Network), because the pictures come from the internet. You can untick it there; the add-on then leaves it as you set it.

## Good to know

- Windows only.
- Tested with Blender 4.4.0, 4.5.17, 5.0.1, 5.1.0, 5.2.3 and 5.3.0, and with an early test build of Blender 5.4. Tested with CodeWalker dev46, dev47 and dev48. Other versions are expected to work but have not been tried.
- This package contains **no file of the game and no file of CodeWalker**. You need your own copies of both.

## License

Copyright © 2026 ShadowWalker. All rights reserved. This is **not** free or open-source software.

- Free for your own personal use.
- This page is the only official download. Do not re-upload or share the add-on anywhere else.
- No modification, no decompilation, no reverse engineering.
- No sale and no commercial use.

The full text is in the [LICENSE](LICENSE) file.

This project is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or the CodeWalker project. Grand Theft Auto V and its content belong to their respective owners.
