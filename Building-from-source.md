First, you need to install [Prerequisites](https://github.com/polatory/polatory/wiki/Prerequisites).

## Clone

```bash
git clone --recurse-submodules https://github.com/polatory/polatory.git
cd polatory
```

To update an existing repository:

```bash
git pull --recurse-submodules
```

## Build

```bash
./run configure  # or ./run c
./run build      # or ./run b
```

> [!NOTE]
> If you want to distribute executables on Windows, you need to install the [MSVC runtime library](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) to the target machine and copy the OpenMP runtime library located at `<Visual Studio 2026 installation dir>\VC\Redist\MSVC\<MSVC version>\debug_nonredist\x64\Microsoft.VC145.OpenMP.LLVM\libomp140.x86_64.dll` to the same folder as the `.exe`s.
