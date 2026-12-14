# MeshVault for Windows

[Download v0.1.2-beta](https://github.com/Zortheus/MeshVault-Releases/releases/tag/v0.1.2-beta) · Windows x64

Browse a folder of 3D models, filter thumbnails by filename or format, and inspect geometry and embedded animations.

## Choose one download

- **Setup** installs MeshVault for your Windows account. Use the Start menu to launch it and Windows Installed apps to uninstall it.
- **Portable** works from an extracted folder. Unzip everything and launch MeshVault.exe. Keep the folder in a stable location if you use Open with.

Both builds require Microsoft Edge WebView2. The installer can download it if missing. For portable use, get the [WebView2 Runtime from Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/) if needed.

Updates use a dedicated signing key. Windows Authenticode signing is not included. Verify the download against SHA256SUMS.txt before running it. Use trusted files only.

## Updates

Install or extract this version manually once if you have v0.1.0-beta. MeshVault checks GitHub at startup for signed releases, including betas. The native updater sends no model names, paths, or contents. You can still view local models offline.

Right-click the MV tray icon to check now or toggle startup checks. Select Update now to download, verify, and restart, or Later to keep working. Installed copies use the installer. Portable copies update in their current folder, which must be writable. Close other instances first.

## Viewing models

FBX files with a skeleton but no mesh display an in-place skeleton preview. Use the animation controls to play or scrub the clip.

Open a file or folder, or drag models into the window. To use Explorer, right-click a model and choose Open with. Browse to MeshVault.exe if necessary. Choose Always only for formats you want to associate.

Supported formats include FBX, OBJ, GLB, glTF, USD, USDA, USDC, USDZ, STL, PLY, DAE, and 3MF. Use self-contained files. External resources are blocked. Complex USD scenes may render differently. Limits apply at 2,000 models per selection, 128 MiB per model and 128 MiB of expanded package data.

Hold the right mouse button or click Fly. Move with WASD, use Q and E to descend and ascend, hold Shift to accelerate, and scroll to adjust speed. Escape exits fly mode. F frames the model.

This repository contains downloads and documentation. GitHub's automatic source archives contain only documentation and public update metadata.
