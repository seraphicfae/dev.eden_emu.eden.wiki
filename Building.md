# How to build Eden flatpak

## Gathering the source:
- A sane version of Git
```
git clone https://github.com/flathub/dev.eden_emu.eden
```

## Getting some dependencies:
- Flatpak from your distro's repo, ideally >=1.18 (will build on older versions)
- Simply install the latest (currently 6.11) KDE Runtime, KDE SDK, llvm, and flatpak builder. 
```
flatpak install flathub org.kde.Platform org.kde.Sdk org.freedesktop.Sdk.Extension.llvm22 org.flatpak.Builder
```
- Build! 
```
 flatpak run org.flatpak.Builder --install build-directory --user --force-clean dev.eden_emu.eden.yml
```