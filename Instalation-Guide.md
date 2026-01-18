# Dependencies Installation Guide

This project requires the **SFML 3.0** and **Boost** libraries. Installation steps depend on your operating system.

---

## General Requirements

* A C++ compiler supporting **C++20**

  * **Windows**: MSVC (Visual Studio 2022 recommended)
  * **Linux**: GCC ≥ 11 or Clang ≥ 14
* **CMake** ≥ 3.20

---

## Installing Development Tools on Windows

### 1. Install Microsoft Visual Studio (MSVC)

1. Download **Visual Studio 2022** from [the official Microsoft website](https://visualstudio.microsoft.com/en/).
2. Launch the installer and select the workload:

   * **Desktop development with C++**
3. Make sure the following components are enabled:

   * MSVC v143 (or newer)
   * Windows 10/11 SDK
   * CMake tools for Windows

After installation, MSVC will be available through **Visual Studio** and the *Developer PowerShell*.

---

### 2. Install CMake

#### Option 1: Official installer (recommended)

1. Download CMake from the [official website](https://cmake.org/download/) (x86_64.msi).
2. During installation, enable:

   * **Add CMake to the system PATH (for all users)**

Verify the installation:

```powershell
cmake --version
```

#### Option 2: Via Visual Studio

If Visual Studio was installed with CMake tools, no additional installation is required.

---

## Windows Installation (using vcpkg)

On Windows, **vcpkg is mandatory** to ensure consistent versions and smooth integration with CMake.

### 1. Install vcpkg

```powershell
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
```

Optional but recommended: integrate vcpkg with Visual Studio

```powershell
.\vcpkg integrate install
```

---

### 2. Install SFML 3.0 and Boost

```powershell
.\vcpkg install sfml boost
```

> [!WARNING]
> Warning : This opperation may take a long time (20 minute or more regardless of your computer)

---

### 3. Using vcpkg with CMake

When configuring the project, specify the vcpkg toolchain file:

```powershell
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE="path/to/vcpkg/scripts/buildsystems/vcpkg.cmake" && cmake --build build --config Release
```

> [!WARNING]
> Warning : You must replace ["path/to/vcpkg/scripts/buildsystems/vcpkg.cmake"] with the good Path
> Just replace ["path/to"] with the folder you where when you did the [vcpkg's installation](#1-install-vcpkg)

If vcpkg is integrated with Visual Studio, this step is usually handled automatically.

---

## Linux Installation

### Installation Script

## Requirements

- CMake 3.28+

## Build

```bash
./build.sh
```

This script uses [CPM.cmake](https://github.com/cpm-cmake/CPM.cmake) to automatically download and manage dependencies (Boost, SFML). CPM is a lightweight package manager for CMake that fetches dependencies at configure time.

## Run

**Server:**
```bash
./build/rtype-server
```

**Client:**
```bash
./build/rtype-client
```

### Manual Installation

On Linux, you may use your distribution’s package manager or build the libraries manually, **as long as the required versions are installed**.

### 1. SFML 3.0

> [!WARNING]
> ⚠️ **Warning**: most Linux distributions still ship SFML 2.x by default.

#### Recommended option: build from source

> [!WARNING]
> ⚠️ **Warning** : if another version of SFML is already installed, please uninstall it to avoid any conflict

Installing packages necessary for building SFML 3.x :

```bash
sudo apt install -y \
    build-essential \
    cmake \
    git \
    libx11-dev \
    libxrandr-dev \
    libxcursor-dev \
    libxinerama-dev \
    libgl1-mesa-dev \
    libudev-dev \
    libopenal-dev \
    libvorbis-dev \
    libflac-dev \
    libfreetype-dev \
    libxi-dev
```

SFML 3.x installation :

```bash
git clone https://github.com/SFML/SFML.git
cd SFML
git checkout 3.0.x
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=/usr/local
make -j$(nproc)
sudo make install
sudo ldconfig
```

Verify the installed version:

```bash
pkg-config --modversion sfml-system
```

---

### 2. Boost

Boost can be installed using your distribution’s package manager.

#### Debian / Ubuntu

```bash
sudo apt install libboost-all-dev
```

#### Arch Linux

```bash
sudo pacman -S boost
```

Any recent Boost version is acceptable as long as it is compatible with your compiler.

---

### 3. CMake Configuration Check

CMake should automatically detect the installed libraries:

```bash
cmake -B build -S .
```

If issues occur, ensure that installation paths are accessible (e.g. `/usr/local/lib`, `/usr/local/include`).

---

## Summary

| OS      | SFML           | Boost  | Method |
| ------- | -------------- | ------ | ------ |
| Windows | 3.0 (required) | Recent | vcpkg  |
| Linux   | 3.0 (required) | Recent | Free   |

---

If you encounter configuration or linking errors, make sure that:

* The correct versions are installed
* CMake is using the proper libraries
* Your compiler is compatible with all dependencies