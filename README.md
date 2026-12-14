# MeshVault for Windows

[Download v0.1.0-beta](https://github.com/Zortheus/MeshVault-Releases/releases/tag/v0.1.0-beta) · Windows x64

Browse a folder of 3D models, filter thumbnails by filename or format, and inspect geometry and embedded animations.

## Choose one download

- **Setup** installs MeshVault for your Windows account. Use the Start menu to launch it and Windows Installed apps to uninstall it.
- **Portable** works from an extracted folder. Unzip everything and launch MeshVault.exe. Keep the folder in a stable location if you use Open with.

Both builds require Microsoft Edge WebView2. The installer can download it if missing. For portable use, get the [WebView2 Runtime from Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/) if needed.

The beta is unsigned. Verify the download against SHA256SUMS.txt before running it. Use trusted files only.

## Viewing models

Open a file or folder, or drag models into the window. To use Explorer, right-click a model and choose Open with. Browse to MeshVault.exe if necessary. Choose Always only for formats you want to associate.

Supported formats include FBX, OBJ, GLB, glTF, USD, USDA, USDC, USDZ, STL, PLY, DAE, and 3MF. Use self-contained files. External resources are blocked. Complex USD scenes may render differently. Limits apply at 2,000 models per selection, 128 MiB per model and 128 MiB of expanded package data.

Hold the right mouse button or click Fly. Move with WASD, use Q and E to descend and ascend, hold Shift to accelerate, and scroll to adjust speed. Escape exits fly mode. F frames the model.

This repository contains downloads and documentation. GitHub's automatic source archives contain only this public documentation.
