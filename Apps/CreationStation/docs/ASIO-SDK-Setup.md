# ASIO SDK Setup

Creation Station supports ASIO on Windows, but the Steinberg ASIO SDK is not vendored in this repository.

## Why

- The suite repo must not depend on a phantom in-repo `third_party/asio-sdk` path.
- Builders need a reproducible setup that works in any checkout.
- ASIO must be treated as an explicit developer-installed dependency.

## What You Need

Install or clone the ASIO SDK separately on your machine so that you have a directory containing:

- `iasiodrv.h`

In many SDK layouts that directory is the SDK's `common` folder.

## Configure Creation Station With ASIO

You must enable ASIO explicitly and point CMake at the directory that contains `iasiodrv.h`.

Example:

```powershell
cmake -S . -B build `
  -DJUCE_DIR=D:\JUCE2\JUCE `
  -DCREATION_STATION_ENABLE_ASIO=ON `
  -DCREATION_STATION_ASIO_SDK_DIR=D:\sdk\asio\common
```

Then build:

```powershell
cmake --build build --config Debug
```

## Environment Variable Option

Instead of passing the path on every configure, you can set one of these environment variables before running CMake:

- `CREATION_STATION_ASIO_SDK_DIR`
- `ASIO_SDK_DIR`

Example:

```powershell
$env:CREATION_STATION_ASIO_SDK_DIR="D:\sdk\asio\common"
cmake -S . -B build -DJUCE_DIR=D:\JUCE2\JUCE -DCREATION_STATION_ENABLE_ASIO=ON
```

## Non-ASIO Builds

If you do not have the ASIO SDK installed, configure with ASIO disabled:

```powershell
cmake -S . -B build -DJUCE_DIR=D:\JUCE2\JUCE -DCREATION_STATION_ENABLE_ASIO=OFF
```

This still produces a valid Creation Station build using the non-ASIO device backends available through JUCE.
