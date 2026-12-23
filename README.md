# Scoop bucket

## DeepTrainer

[DeepTrainer](https://github.com/bulyaki/DeepTrainer) is a desktop application for inspecting neural networks and testing how individual components affect predictions.

The Community Research Preview targets Windows x64. Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**, including the MSVC x64 tools and a Windows SDK. Skip the first command if you already added the bucket.

```powershell
scoop bucket add bulyaki https://github.com/bulyaki/scoop-bucket
scoop install bulyaki/deeptrainer
deeptrainer --version
deeptrainer
```

Scoop installs Rust and uv. The manifest uses uv to provision a managed Python 3.12 interpreter and an isolated environment, then builds the native extension locally. Allow time for PyTorch and Qt to download.

Use `scoop update deeptrainer` to upgrade or `scoop uninstall deeptrainer` to remove the application. Keep projects outside the installation directory.

## hermes-icon

[hermes-icon](https://github.com/bulyaki/hermes-icon) customises the Hermes desktop app icon.

```powershell
scoop bucket add bulyaki https://github.com/bulyaki/scoop-bucket
scoop install hermes-icon
```

### Verify and configure

```powershell
hermes-icon --version
hermes-icon pick
hermes-icon watch install
```
