> [!NOTE]
> Polatory requires a C++ compiler that supports C++20 and OpenMP 5.0. Clang 17 or later is recommended on all platforms. **Clang 15 and 16 are known to crash** while building Polatory.

## Windows 11

- [Visual Studio 2026](https://visualstudio.microsoft.com/)

  Under **Workloads**, select the following item:

  - **Desktop & Mobile**

    - **Desktop development with C++**

  Under **Individual components**, select the following items:

  - **Code tools**

    - **Git for Windows**

  - **Compilers, build tools, and runtimes**

    - **C++ Clang Compiler for Windows (&lt;version&gt;)**

## macOS 27 Golden Gate

- XCode 27

- [Homebrew](https://brew.sh/)

- Clang and build tools

  ```bash
  brew install cmake llvm ninja
  ```

## Ubuntu 26.04 LTS

- Build tools

  ```bash
  sudo apt install clang cmake curl git libc++-dev libomp-dev ninja-build pkgconf unzip zip
  ```

  For the Python bindings, you also need these:

  ```bash
  sudo apt install python3-dev python3-venv
  ```
