# Setup ccache

Cache ccache itself and compilation results on Windows and Linux x64. Works with MSVC, GCC and Clang, with statistics from [ccache-action](https://github.com/hendrikmuhs/ccache-action).

## Usage

Set up your compiler, then add:

```yaml
- uses: Devsh-Graphics-Programming/setup-ccache@v1
```

Prefix compiler calls with `ccache`, or enable your build system's compiler launcher. For CMake with Ninja:

```yaml
- run: cmake -S . -B build -G "Ninja Multi-Config" -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
- run: cmake --build build --config Release --parallel
```

> [!WARNING]
> For MSVC debug information, use `/Z7` (`-DCMAKE_MSVC_DEBUG_INFORMATION_FORMAT=Embedded` in CMake). Ccache 4.14.4 cannot cache compiler PDBs produced with `/Zi` or `/ZI`. This is an [upstream limitation](https://github.com/ccache/ccache/issues/1040), with [per-object PDB support proposed](https://github.com/ccache/ccache/pull/1875). Linker PDBs are unaffected.

Visual Studio generators use the provided wrapper instead of a launcher:

```yaml
- run: cmake --build build --config Release --parallel -- "/p:CLToolPath=$env:CCACHE_CL_TOOL_PATH"
```

## Options

| Input | Default | Purpose |
| --- | --- | --- |
| `key` | empty | Optional cache group, such as configuration |
| `max-size` | `1G` | Compilation cache limit |
| `pch` | `false` | Enable relaxed checks for precompiled headers |

`pch: true` permits cached time macro values and relaxes checks on recently written headers. GCC/Clang also enable `pch_defines`. Clang needs `-Xclang -fno-pch-timestamp` in your compiler flags.

[Apache 2.0](LICENSE)
