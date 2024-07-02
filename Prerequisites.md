> [!NOTE]
> Polatory requires a C++ compiler that supports C++20 and OpenMP 5.0. Clang 17 or later is recommended on all platforms. **Clang 15 and 16 are known to crash** while building Polatory.

## Windows 10/11

- [Visual Studio 2022](https://visualstudio.microsoft.com/) (17.9 or later)

  Under **Workloads**, select the following item:

  - **Desktop & Mobile**

    - **Desktop development with C++**

  Under **Individual components**, select the following items:

  - **Code tools**

    - **Git for Windows**

  - **Compilers, build tools, and runtimes**

    - **C++ Clang Compiler for Windows (17.0.3)**
    - **MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.39-17.9)**

## macOS Ventura

- XCode 15

- [Homebrew](https://brew.sh/)

- Clang and build tools

  ```bash
  brew install cmake llvm ninja
  ```

## Ubuntu 24.04 LTS

- Build tools

  ```bash
  sudo apt install build-essential clang cmake curl git libc++-dev libomp-dev ninja-build pkg-config unzip zip
  ```
