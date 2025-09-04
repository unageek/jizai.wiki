> [!NOTE]
> Polatory requires a C++ compiler that supports C++20 and OpenMP 5.0. Clang 17 or later is recommended on all platforms. **Clang 15 and 16 are known to crash** while building Polatory.

## Windows 10/11

- [Visual Studio 2022](https://visualstudio.microsoft.com/) (Tested with 17.14.13)

  Under **Workloads**, select the following item:

  - **Desktop & Mobile**

    - **Desktop development with C++**

  Under **Individual components**, select the following items:

  - **Code tools**

    - **Git for Windows**

  - **Compilers, build tools, and runtimes**

    - **C++ Clang Compiler for Windows (19.1.5)**

## macOS Sequoia

- XCode 16

- [Homebrew](https://brew.sh/)

- Clang and build tools

  ```bash
  brew install cmake libomp llvm ninja
  ```

## Ubuntu 24.04 LTS

- Build tools

  ```bash
  sudo apt install build-essential clang cmake curl git libc++-dev libomp-dev ninja-build pkg-config unzip zip
  ```
