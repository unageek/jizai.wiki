## On Ubuntu

```bash
cd ~/polatory/build/vcpkg
git pull
./bootstrap-vcpkg.bat
./vcpkg update
./vcpkg upgrade
./vcpkg upgrade --no-dry-run
```

## On Windows

```bat
cd /d %userprofile%\polatory\build\vcpkg
git pull
bootstrap-vcpkg.bat
vcpkg update
vcpkg upgrade
vcpkg upgrade --no-dry-run
```
