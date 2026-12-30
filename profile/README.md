# LibreSCE

Free and open source tools, libraries and apps for homebrew on jailbroken PS4 and
PS5 consoles.

## For developers
| Repository | What it is |
|---|---|
| [sdk](https://github.com/libre-sce-dev/sdk) | The SDK: compiler wrappers, a C library based on FreeBSD's, and tools to make packages |
| [pacbrew](https://github.com/libre-sce-dev/pacbrew) | Libraries for the SDK, such as SDL3, Mesa (OpenGL and Vulkan), FFmpeg and curl |
| [gl-triangle](https://github.com/libre-sce-dev/gl-triangle) | An example that draws with OpenGL ES |
| [vk-triangle](https://github.com/libre-sce-dev/vk-triangle) | An example that draws with Vulkan |

## Apps
| Repository | What it is |
|---|---|
| [jtplay](https://github.com/libre-sce-dev/jtplay) | A media player for files, UPnP/DLNA servers and SMB shares |
| [tvhp](https://github.com/libre-sce-dev/tvhp) | A client for the TV server Tvheadend |
| [sshsrv](https://github.com/libre-sce-dev/sshsrv) | An SSH server with a shell and common Unix tools |

## Games and emulators
| Repository | What it is |
|---|---|
| [dhewm3](https://github.com/libre-sce-dev/dhewm3) | A port of the Doom 3 engine dhewm3 |
| [yquake2](https://github.com/libre-sce-dev/yquake2) | A port of the Quake II engine Yamagi Quake II |
| [eduke32](https://github.com/libre-sce-dev/eduke32) | A port of the Duke Nukem 3D engine EDuke32 |
| [supertux](https://github.com/libre-sce-dev/supertux) | A port of the platform game SuperTux |
| [flycast](https://github.com/libre-sce-dev/flycast) | A port of Flycast, an emulator of the Sega Dreamcast |
| [ppsspp](https://github.com/libre-sce-dev/ppsspp) | A port of PPSSPP, an emulator of the PSP |

## Getting started
The [releases of pacbrew](https://github.com/libre-sce-dev/pacbrew/releases) have
the SDK together with all libraries, in one file for each console. With Clang, LLD
and LLVM 21 installed, this builds the first sample for the PS5:
```sh
wget https://github.com/libre-sce-dev/pacbrew/releases/latest/download/ps5-dev.tar.gz
sudo tar xf ps5-dev.tar.gz -C /

export LIBRE_SCE_SDK=/opt/libre-sce-sdk
cp -r $LIBRE_SCE_SDK/samples/hello_world .
cd hello_world
make hello_world-ps5.self
```

To run it, start a payload loader on the console that listens on port 9021, e.g.
[elfldr](https://github.com/ps5-payload-dev/elfldr), and send the program to it:
```sh
make test-ps5 PS5_HOST=<ps5-ip>
```

For the PS4, replace `ps5` with `ps4`, and `PS5` with `PS4`. Its
[elfldr](https://github.com/ps4-payload-dev/elfldr) is a separate project.

## Reporting bugs and making contributions
Please read the
[guidelines](https://github.com/libre-sce-dev/.github/blob/main/CONTRIBUTING.md)
first.

LibreSCE is not affiliated with Sony. PS4 and PS5 are trademarks of Sony
Interactive Entertainment.
