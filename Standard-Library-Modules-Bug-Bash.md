# Getting Started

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







[vs-preview]: https://visualstudio.microsoft.com/vs/preview/#download-preview