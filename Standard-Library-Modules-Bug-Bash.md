# Getting Started

## Install VS Preview
1. Install the latest **[VS Community 2022 Preview][vs-preview]**.
   * You *must* use the latest Preview (currently 17.3 Preview 4), which contains important compiler bugfixes. The latest production version (currently 17.2) will *not* work for this bug bash.
   * The edition doesn't matter, if you happen to already have Professional or Enterprise installed.
2. The VS Installer will display the Workloads tab. Scroll down and **select "Desktop development with C++"**.
3. In the "Installation details" pane to the right, **deselect the Windows 10 SDK (10.0.19041.0)**.
   * The STL's build will reject this version.
4. Scroll down and **select the Windows 11 SDK (10.0.22000.0)**.
   * The STL's build requires this version, but your OS doesn't need to be Windows 11; Windows 10 should work fine.
   * We haven't tested the newer version of the Windows 11 SDK (10.0.22621.0) when building the STL, although in theory it should work.
5. **Begin the installation.**
   * The installer should eventually say "Visual Studio has been successfully installed. We recommend rebooting soon to clean up any remaining files."
6. **Reboot.**

## Clone and Build the STL
These are quick-start instructions for the bug bash, not meant for normal STL development.

1. Install **[git][]**, if you haven't already.
   * If you're unfamiliar with the options, you can accept the defaults, although I have two recommendations:
     + Select a text editor you're comfortable with.
     + Select "Checkout as-is, commit as-is" for line endings. (This doesn't matter for the STL repo, which enforces as-is behavior.)
2. Open an "x64 Native Tools Command Prompt for VS 2022 Preview".
3. Change to a working directory where you'd like to clone the STL. In this example, I'll use `C:\GitHub`.
4.
   ```cmd
   git clone https://github.com/StephanTLavavej/STL --branch bug-bash
   ```
5.
   ```cmd
   cd STL
   ```
6.
   ```cmd
   git submodule update --init --progress boost-math
   ```
7.
   ```cmd
   cmake -G Ninja -S . -B out\x64 -DBUILD_TESTING=OFF
   ```
8.
   ```cmd
   ninja -C out\x64
   ```
9.
   ```cmd
   out\x64\set_environment.bat
   ```

After a successful build, `set_environment.bat` adds the freshly-built STL to the `INCLUDE` and `LIB` environment variables so it can be used.

## Build and Test the Modules

1.
   ```cmd
   cl /EHsc /nologo /W4 /std:c++latest /MTd /Od /c stl\modules\std.ixx stl\modules\std.compat.ixx
   ```
2.
   ```cmd
   cl /EHsc /nologo /W4 /std:c++latest /MTd /Od meow.cpp std.obj
   ```
3.
   ```cmd
   meow.exe
   ```

:rotating_light: FIXME: Show meow.exe's output.

[vs-preview]: https://visualstudio.microsoft.com/vs/preview/#download-preview
[git]: https://git-scm.com/download/win
