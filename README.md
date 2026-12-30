# Marketcore

## Prerequisites

For Ubuntu or WSL with Ubuntu, install CMake, a C++ compiler, Make, and the
development libraries used by the feed and market-engine targets:

```sh
sudo apt update
sudo apt install -y cmake g++ make libcurl4-openssl-dev libssl-dev libboost-system-dev
```

The project requires CMake 3.20 or newer and uses C++17. On other operating
systems, install the equivalent CMake, compiler, Curl, OpenSSL, and Boost
development packages.

## Configure and build

Run these commands from the repository root:

```sh
cmake -S . -B build/cmake -DCMAKE_BUILD_TYPE=Debug
cmake --build build/cmake --parallel
```

For an optimized build, use `-DCMAKE_BUILD_TYPE=Release` instead. Executables
are placed in `build/cmake/bin` and libraries in `build/cmake/lib`.

## Build with VS Code

Open the repository root as the VS Code workspace and install the CMake Tools
extension. The workspace settings point CMake Tools at the root CMake project
and use `cmake` from `PATH`. Run **CMake: Configure**, then **CMake: Build**.
If CMake Tools has a stale configure cache, run **CMake: Delete Cache and
Reconfigure**.
