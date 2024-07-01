> [!NOTE]
> Polatory requires a C++ compiler that supports C++20 and OpenMP 5.0. Clang 17 or later is recommended on all platforms. **Clang 15 and 16 are known to crash** while building Polatory.

## Windows

- [Visual Studio 2022](https://visualstudio.microsoft.com/) (17.9 or later)

  Under **Workloads**, select the following item:

  - **Desktop & Mobile**

    - **Desktop development with C++**

  Under **Individual components**, select the following items:

  - **Code tools**

    - **Git for Windows**

  - **Compilers, build tools, and runtimes**

    - **C++ Clang Compiler for Windows (17.0.3)**

## macOS

- XCode 15

- [Homebrew](https://brew.sh/)

- Clang and build tools

  ```bash
  brew install cmake llvm ninja
  ```

## Ubuntu

- Build tools

  ```bash
  sudo apt install build-essential cmake curl git ninja-build pkg-config unzip
  ```

- [Clang 17](https://apt.llvm.org/)

  ```bash
  wget https://apt.llvm.org/llvm.sh
  chmod +x llvm.sh
  sudo ./llvm.sh 17 all
  ```
