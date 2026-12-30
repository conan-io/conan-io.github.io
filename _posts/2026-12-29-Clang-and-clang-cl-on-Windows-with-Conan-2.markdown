---
layout: post
comments: false
title: "Clang on Windows with Conan 2: clang, clang-cl and Visual Studio's ClangCL"
description: "How to build C and C++ packages with Clang on Windows using Conan 2: the LLVM clang and clang-cl drivers, the ClangCL toolset of Visual Studio, and MSYS2 Clang, with ready to use profiles."
meta_title: "Using Clang and clang-cl on Windows with Conan 2 and CMake - Conan Blog"
keywords: "conan, C++, clang, clang-cl, ClangCL, LLVM, Windows, CMake, Ninja, Visual Studio, MSYS2"
categories: [cpp, conan, clang, windows, cmake]
---

"I want to build with Clang on Windows" can mean several different things. It can be the official LLVM release, used through its GNU-like `clang` driver or through its MSVC-like `clang-cl` driver. It can be the Clang that the Visual Studio Installer ships, selected with the `ClangCL` toolset. Or it can be one of the Clang builds of MSYS2, which don't use the Microsoft runtime at all.

Some years ago we explained these [different flavors of Clang on Windows]({{ site.baseurl }}/2022/10/13/Different-flavors-Clang-compiler-Windows.html) using Conan 1.x. This post is the Conan 2 version: which profile you need for each of them, and what Conan does with it.

The examples use Conan 2.36, CMake and Visual Studio 2022 17.14, with LLVM 23.1 for the LLVM drivers and the Clang 19 bundled in Visual Studio for `ClangCL`.


## The flavors, and what they have in common

For Conan, all of them are `compiler=clang`. What changes is which runtime the binaries use, and that is what decides whether they are compatible with each other:

| Flavor | C++ standard library | Compatible with `msvc` binaries | How the profile says it |
|---|---|---|---|
| LLVM `clang` (GNU-like driver) | Microsoft STL | Yes | `compiler.runtime` |
| LLVM `clang-cl` (MSVC-like driver) | Microsoft STL | Yes | `compiler.runtime` and `compiler_executables` |
| Visual Studio `ClangCL` toolset | Microsoft STL | Yes | `compiler.runtime` and the Visual Studio generator |
| MSYS2 CLANG64 | libc++ | No | `compiler.libcxx`, without `compiler.runtime` |

The first three are the same compiler targeting the same ABI, `x86_64-pc-windows-msvc`. They differ in the command line syntax and in who installed them. So the important line in a profile is this one: **defining `compiler.runtime` means Clang with the Microsoft runtime; not defining it means a MinGW-like Clang**.


## The settings

These are the settings of a Clang profile using the Microsoft runtime:

```ini
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=23
compiler.cppstd=17
compiler.runtime=dynamic
compiler.runtime_version=v144
```

- `compiler.version` is the version of Clang, not of Visual Studio. Check it with `clang --version`.
- `compiler.runtime` is `dynamic` (`/MD`) or `static` (`/MT`).
- `compiler.runtime_type` is `Release` or `Debug`. If you don't define it, Conan fills it in from the `build_type`.
- `compiler.runtime_version` is the MSVC toolset that provides the standard library and the runtime: `v143` for the 14.3x toolsets, `v144` for the 14.4x toolsets of Visual Studio 2022, and `v145` for Visual Studio 2026. Conan uses it to activate the matching Visual Studio environment, so you don't need to start your build from a Developer Command Prompt.

Note that `conan profile detect` can only guess here. With Clang on Windows it assumes `compiler.runtime_version=v143` and warns about it, so review the detected profile, or better, write your own and keep it under version control.


## LLVM with the `clang` driver

Install an [official LLVM release](https://github.com/llvm/llvm-project/releases), and use this profile:

```ini
# llvm-clang
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=23
compiler.cppstd=17
compiler.runtime=dynamic
compiler.runtime_version=v144

[buildenv]
PATH=+(path)C:/Program Files/LLVM/bin

[conf]
tools.cmake.cmaketoolchain:generator=Ninja

[tool_requires]
ninja/[*]
```

There are two lines that deserve an explanation:

- `PATH=+(path)` **prepends** the LLVM folder to the `PATH`, and **you need it even if LLVM is already in your system `PATH`**. Conan activates the Visual Studio environment, which puts `cl.exe` ahead of it, and CMake picks that one. Without this line the build succeeds, but it is compiled with MSVC and the package is stored as a Clang one. Check the `The CXX compiler identification is ...` line of the output, and adjust the path and `compiler.version` to your installation.
- `tools.cmake.cmaketoolchain:generator=Ninja` is necessary. Without it, the default CMake generator for `compiler=clang` on Windows is `MinGW Makefiles`, which is meant for the MinGW flavors. The `[tool_requires]` gets Ninja from ConanCenter; remove it if you already have Ninja installed.

Let's try it with a template project:

```bash
$ conan new cmake_lib -d name=hello -d version=0.1
$ conan create . -pr=llvm-clang
...
-- The CXX compiler identification is Clang 23.1.7 with GNU-like command-line
...
hello/0.1: Hello World Release!
  hello/0.1: _M_X64 defined
  hello/0.1: __x86_64__ defined
  hello/0.1: MSVC runtime: MultiThreadedDLL
  hello/0.1: _MSC_VER1944
  hello/0.1: _MSVC_LANG201703
  hello/0.1: __cplusplus201703
  hello/0.1: __clang_major__23
  hello/0.1: __clang_minor__1
```

Both the Clang macros and the MSVC ones are defined: this is Clang, using the headers and libraries of MSVC 14.44.


## LLVM with the `clang-cl` driver

`clang-cl` is the same compiler accepting `cl.exe` arguments, which is useful when a project has MSVC flags hardcoded in its build files. To use it, we only need to tell Conan which executables to run, with the `tools.build:compiler_executables` configuration:

```ini
# llvm-clang-cl
include(llvm-clang)

[conf]
tools.build:compiler_executables={"c": "clang-cl", "cpp": "clang-cl"}
```

```bash
$ conan create . -pr=llvm-clang-cl
...
-- The CXX compiler identification is Clang 23.1.7 with MSVC-like command-line
...
```

The program prints the same as before, because only the command line syntax has changed.

The driver is a `[conf]`, not a setting, because it doesn't change what kind of binary is produced. `CMakeToolchain` passes it to CMake as `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER`, and other toolchains, such as `AutotoolsToolchain`, also use it to write their flags in the right syntax. But it is not part of the `package_id`: **a package built with `clang` and one built with `clang-cl` are the same binary** for Conan, and whichever is in the cache will be used.


## Visual Studio's `ClangCL` toolset

If you prefer not to install LLVM, or you want to open the project in the Visual Studio IDE, add the "C++ Clang Compiler for Windows" and "MSBuild support for LLVM (clang-cl) toolset" components in the Visual Studio Installer, and use a Visual Studio generator:

```ini
# vs-clangcl
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=19
compiler.cppstd=17
compiler.runtime=dynamic
compiler.runtime_version=v144

[conf]
tools.cmake.cmaketoolchain:generator=Visual Studio 17
```

There is no `PATH` and no `compiler_executables` here. With a Visual Studio generator, `CMakeToolchain` sets the `ClangCL` platform toolset, and Visual Studio locates the compiler by itself:

```bash
$ conan create . -pr=vs-clangcl
...
-- Conan toolchain: CMAKE_GENERATOR_TOOLSET=ClangCL
...
-- The CXX compiler identification is Clang 19.1.5 with MSVC-like command-line
```

`compiler.version` must be the version of Clang that your Visual Studio ships, which changes as Visual Studio is updated. For Visual Studio 2026, use `Visual Studio 18` and `compiler.runtime_version=v145`.


## Dependencies: build them from source

ConanCenter publishes Windows binaries built with `msvc`, not with Clang. Although the ABI is compatible, `compiler=clang` is a different configuration with a different `package_id`, so dependencies need to be built from source the first time:

```bash
$ conan install --requires=zlib/1.3.1 --requires=fmt/11.2.0 -pr=llvm-clang --build=missing
```

Those binaries are also valid for `llvm-clang-cl`: running that command again with it reuses them instead of building anything. `vs-clangcl` can reuse them too, but only when the Clang of Visual Studio has the same major version as your LLVM, because `compiler.version` is part of the `package_id`.

Remember that the recipes of your dependencies must also support Clang on Windows, and not all of them have been tested with it. To avoid building them again on every machine, upload the binaries to your own server:

```bash
$ conan upload "*" -r=myremote -c
```


## MSYS2 Clang

[MSYS2](https://www.msys2.org/) provides Clang builds that target MinGW instead of the Microsoft ABI. Its CLANG64 environment uses LLVM's libc++, so the profile defines `compiler.libcxx` and leaves out all the `compiler.runtime` settings. It also needs the `bin` folder at run time, to find `libc++.dll`:

```ini
# msys2-clang64
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=23
compiler.cppstd=gnu17
compiler.libcxx=libc++

[buildenv]
PATH=+(path)C:/msys64/clang64/bin

[runenv]
PATH=+(path)C:/msys64/clang64/bin

[conf]
tools.cmake.cmaketoolchain:generator=Ninja

[tool_requires]
ninja/[*]
```

The Clang package of the UCRT64 environment uses GCC's libstdc++ instead, so use `compiler.libcxx=libstdc++11` and its own `bin` folder. Note that MSYS2 [is phasing out the MINGW64 environment](https://www.msys2.org/news/), so don't start new projects there.


## Coming from Conan 1

If you have the profiles of the old post, these are the main changes:

- `tools.env.virtualenv:auto_use` is gone. The `[buildenv]` and `[runenv]` of a profile are always applied.
- `compiler.runtime` is mandatory to identify the MSVC-based Clang, and `compiler.runtime_version` is needed to activate Visual Studio.
- `conan new hello/0.1 -m=cmake_lib` is now `conan new cmake_lib -d name=hello -d version=0.1`.


## Conclusion

The three Clang flavors that use the Microsoft runtime share the same settings, and only differ in a few lines of configuration: Ninja and the `PATH` for `clang`, `compiler_executables` on top of that for `clang-cl`, and just the Visual Studio generator for `ClangCL`. For a new project that needs to work with other Windows libraries, start with one of them. MSYS2 is the option when the project depends on the GNU-like ecosystem.

For more details, see the documentation about [using LLVM/Clang with CMakeToolchain](https://docs.conan.io/2/examples/tools/cmake/cmake_toolchain/llvm_clang.html) and [with Autotools](https://docs.conan.io/2/examples/tools/autotools/llvm_clang.html). If something doesn't work for your setup, please open an issue in [github.com/conan-io/conan](https://github.com/conan-io/conan/issues).
