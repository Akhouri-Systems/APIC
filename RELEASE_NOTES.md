<div align="center">

<img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/release-banner.svg" alt="APIC release banner: for Windows 10 and 11, and Linux, 64-bit" width="100%">

<br><br>

<a href="https://github.com/Akhouri-Systems/APIC/releases/latest/download/APIC_v2.zip"><img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/download.svg" alt="Download APIC for Windows" width="600"></a>

<br>

<a href="https://github.com/Akhouri-Systems/APIC/releases/latest/download/APIC_v2_for_Linux.tar.gz"><img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/download-linux.svg" alt="Download APIC for Linux" width="600"></a>

</div>

<br>

<img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/release-inside.svg" alt="What is inside APIC" width="100%">

<br>

<img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/release-steps.svg" alt="Get started: download APIC_v2.zip, extract it, run apic.exe" width="100%">

### On Linux

Download `APIC_v2_for_Linux.tar.gz` from the assets below, then:

```bash
tar xf APIC_v2_for_Linux.tar.gz
cd APIC-linux-x86_64
./install.sh        # per-user, no root needed  (system-wide: sudo ./install.sh --system)
apic
```

- 64-bit Linux desktop (X11 or Wayland). APIC also appears in your applications menu after installing (if the `apic` command is not found, log out and back in, or start it from the menu).
- If the window does not open, install the Qt helper library: `sudo apt install libxcb-cursor0` (Debian/Ubuntu/Kali), `sudo dnf install xcb-util-cursor` (Fedora) or `sudo pacman -S xcb-util-cursor` (Arch).
- The build was made on a current rolling distribution (Kali Linux), so very old distributions may not be able to run it.
- Remove it with `./uninstall.sh`. Your settings and logs are kept in `~/.config/Akhouri Systems` and `~/.local/share/Akhouri Systems`.
- macOS is planned.

<br>

<div align="center">

<a href="https://github.com/Akhouri-Systems/APIC"><img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/badge-most-downloaded.svg" alt="Most downloaded product of Akhouri Systems" width="520"></a>

</div>

<br>

<img src="https://raw.githubusercontent.com/Akhouri-Systems/APIC/main/readme/footer.svg" alt="An Akhouri Systems product" width="100%">
