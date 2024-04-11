> [!NOTE]
> Polatory requires a C++ compiler that supports C++20 and OpenMP 5.0. Clang 17 is recommended on all platforms. **Clang 15 and 16 are known to crash** while building Polatory.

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

> [!IMPORTANT]
> Build fails if you use Clang 17 with **XCode 15** or later. As a workaround, you need to install **XCode 14.3.1**. You can keep both versions of XCode side-by-side just by renaming one of them.

- XCode 14.3.1

  Download XCode 14.3.1 from the [Apple Developer website](https://developer.apple.com/download/all/) (login required) and rename it to `XCode 14.3.1`, then move it under the `Applications` folder. Although the app itself does not launch on macOS Sonoma, its command line developer tools just work fine.

  Activate command line developer tools in XCode 14.3.1:

  ```bash
  sudo xcode-select --switch "/Applications/Xcode 14.3.1.app/Contents/Developer"
  ```

- [Homebrew](https://brew.sh/)

- Clang 17 and build tools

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
