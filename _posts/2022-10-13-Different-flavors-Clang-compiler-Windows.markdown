---
layout: post
comments: false
title: "Understanding the different flavors of Clang C and C++ compilers in Windows"
description: "This article explains the different flavors of Clang C and C++ compiler you might encounter in Windows, and gives some suggestions about which ones might be right for you, together with detailed instructions on how to use them with CMake and Conan 2."
meta_title: "Clang, clang-cl and ClangCL on Windows with CMake and Conan 2 - Conan Blog"
keywords: "conan, C++, clang, clang-cl, ClangCL, LLVM, Windows, CMake, Ninja, Visual Studio, MSYS2, Cygwin"
last_modified_at: 2026-12-30
---

**Updated on December 30, 2026:** this article was originally written for Conan 1.x. The profiles, commands and tool versions have been updated for Conan 2.


## Introduction

This article will explain the different flavors of Clang C and C++ compiler you might encounter in Windows, and give you some suggestions about which ones might be right for you, together with detailed instructions on how to use them with CMake and Conan.

The Microsoft C and C++ compiler (msvc or cl.exe) has been predominant for the last decades on Windows, and while the MinGW tools have been providing a working GNU ecosystem (with gcc/g++ compilers) for Windows for many years, it never gained widespread traction.

The Clang compiler, built on the shoulders of the LLVM giant has been gaining traction in the last years, first powering the C and C++ Apple development (now they have their own apple-clang fork), then gaining the attention of many developers for its excellent developer tools, parser infrastructure, sanitizers, formatters, and code quality and security frameworks. This trend has finally started catching on in Windows too, with more and more developers wanting to have a common compiler infrastructure in all OS, being even bundled and distributed in Microsoft Visual Studio IDE.

However, there are a few different variants of the Clang compiler in Windows, and it is not always evident what their differences are or when/how to use them so let’s take a deeper look at them.

## The different flavors

There are several different ways to install the Clang compiler on Windows, let’s enumerate and name them:

- **LLVM/Clang**: The Clang compiler provided by the LLVM project, with official releases in [LLVM Github](https://github.com/llvm/llvm-project/releases). It can be used through its GNU-like driver, `clang`, or through its MSVC-like driver, `clang-cl`
- **Visual Studio ClangCL**: the ClangCL toolset that comes with the [Visual Studio installers](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170)
- **Msys2 Clang**: Clang compiler provided by the [Msys2 Windows subsystem](https://www.msys2.org/), that is the [clang64 environment](https://www.msys2.org/docs/environments/)
- **Msys2 MinGW Clang**: Clang compiler provided by the [Msys2 MinGW64 environment](https://www.msys2.org/docs/environments/). Note this is different from the above **Msys2 Clang** compiler. Msys2 [is phasing out this environment](https://www.msys2.org/news/); its UCRT64 environment is the recommended one that uses `libstdc++`
- **Cygwin Clang**: Clang installed with the graphical user interface of [Cygwin](https://www.cygwin.com/)

We can group them in 2 big families:

- Visual Studio based: The **LLVM/Clang** and the **Visual Studio ClangCL**, as we will check later, are actually the same, just bundled and distributed in a different way. They use and link the Visual Studio runtime, and are intended to be compatible with the Visual Studio msvc compiler
- Windows subsystems based: They are all different compilers using different runtime libraries with potentially different compilation/linking flags. They do not intend to be compatible with msvc, nor even between the different subsystems.

In Conan, all of them are `compiler=clang`. The family is told apart by `compiler.runtime`: **defining it means Clang with the Microsoft runtime, not defining it means a subsystem Clang**, which uses `compiler.libcxx` instead.

### Different runtimes

One of the major and important differences between these compilers is what C++ standard library implementation and what runtime libraries they are going to use. Checking the runtime dependencies can be done with the following setup (doing this with Conan is detailed later):

A static library that implements one single method ``hello()`` that outputs several preprocessor definitions:

```cpp
#include <iostream>
#include "hello.h"

void hello(){
    // ARCHITECTURES
    #ifdef _M_X64
    std::cout << "  hello/0.1: _M_X64 defined\n";
    #endif

    // COMPILER VERSIONS
    #if _MSC_VER
    std::cout << "  hello/0.1: _MSC_VER" << _MSC_VER<< "\n";
    #endif

    #if _MSVC_LANG
    std::cout << "  hello/0.1: _MSVC_LANG" << _MSVC_LANG<< "\n";
    #endif

     // MORE FLAGS
}
```

An executable that uses the library:

```cpp
#include "hello.h"

int main() {
    hello();
}
```

A CMakeLists.txt to build it:

```cmake
cmake_minimum_required(VERSION 3.15)
project(hello CXX)

add_library(hello src/hello.cpp)
target_include_directories(hello PUBLIC include)

add_executable(example src/example.cpp)
target_link_libraries(example hello)
```

When the ``example.exe`` executable is built, it is possible to use the ``dumpbin`` command to list its required shared libraries:

```bash
$ dumpbin /nologo /dependents "./path/to/example.exe"
```

This ``dumpbin`` command is not in the ``PATH`` by default, so it needs to be run in a Visual Studio prompt, or activate such prompt with the ``vcvars`` batch file (or any alternative solution, see dumpbin reference for details):

```bash
$ set "VSCMD_START_DIR=%CD%" && call "C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Auxiliary/Build/vcvarsall.bat" amd64 && dumpbin /nologo /dependents "./path/to/example.exe"
```

This is the summary of the runtime dependencies of such executable for the different flavors (including the msvc compiler as a reference):

***

<style>
    table {font-size:75%;}
    td { border-bottom: 1px solid #dddddd;}
    thead { background-color:#dddddd;}
</style>
<table>
  <colgroup>
    <col width="10%" />
    <col width="25%" />
    <col width="20%" />
    <col width="45%" />
  </colgroup>
  <thead>
    <tr>
      <th>Flavor</th>
      <th>C++ stdlib</th>
      <th>Runtime</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>msvc</td>
      <td>MSVCP140(D).dll<br> VCRUNTIME140(D).dll<br> VCRUNTIME140_1(D).dll<br> ucrtbased.dll (only debug)</td>
      <td>api-ms-win-crt-*.dll</td>
      <td>The base reference Visual Studio cl.exe compiler. The api-ms-win-crt-*.dll is the modern one, default since Windows 10</td>
    </tr>
    <tr>
      <td>LLVM/ Clang</td>
      <td>MSVCP140(D).dll<br> VCRUNTIME140(D).dll<br> ucrtbased.dll (only debug)</td>
      <td>api-ms-win-crt-*.dll</td>
      <td>Identical runtime than msvc, aims to be binary compatible</td>
    </tr>
    <tr>
      <td>Visual Studio ClangCL</td>
      <td>MSVCP140(D).dll<br> VCRUNTIME140(D).dll<br> ucrtbased.dll (only debug)</td>
      <td>api-ms-win-crt-*.dll</td>
      <td>Identical runtime than msvc, aims to be binary compatible (same compiler as LLVM/Clang)</td>
    </tr>
    <tr>
      <td>Msys2 Clang</td>
      <td>libc++.dll</td>
      <td>api-ms-win-crt-*.dll</td>
      <td>Depends on the libc++ specific Msys2 Clang library, binary incompatible with msvc one</td>
    </tr>
    <tr>
      <td>Msys2 MinGW Clang</td>
      <td>libstdc++-6.dll<br> libgcc_s_seh-1.dll</td>
      <td>msvcrt.dll</td>
      <td>Depends on the same stdlib as MinGW gcc compiler, can actually use libstdc++ and libstdc++11 variants. It uses the older msvcrt.dll, which comes in older Windows. Also binary incompatible with msvc.</td>
    </tr>
    <tr>
      <td>Cygwin Clang</td>
      <td>cygstdc++-6.dll<br> cyggcc_s-seh-1.dll</td>
      <td>cygwin1.dll</td>
      <td>Specific stdlib from cygwin, binary incompatible with both msvc, and msys2 different runtimes.</td>
    </tr>
  </tbody>
</table>

Measured with Visual Studio 2022 17.14 (msvc 19.44 and Clang 19.1.5), LLVM 23.1.7, Msys2 Clang 23.1.8 and Cygwin Clang 22.1.8.

***

Note: the ``KERNEL32.dll`` is always a system runtime dependency, in all cases, it has been omitted in the table.

Let's have a look and explain these results. The first relevant item is that all **msvc**, **LLVM/Clang** and **Visual Studio ClangCL** are using the same runtimes. This is because the **LLVM/Clang** compiler uses the MSVC APIs and libraries implementations. While this is more evident or expected from **Visual Studio ClangCL**, it is a bit more surprising for the **LLVM/Clang** release. It happens that such a release implements the location of the MSVC libraries in the system. **LLVM/Clang** releases default to using the latest Visual Studio installed, but it is possible to force using other installations by defining the appropriate Visual Studio environment.

The MSVC libraries have different Release and Debug versions. The Debug versions append a D, like in ``MSVCP140D.dll``, and the Debug builds can introduce runtime dependencies to other libraries like ``ucrtbased.dll``, that aren’t necessarily used in the Release builds.

Also, the three **msvc**, **LLVM/Clang** and **Visual Studio ClangCL** compilers use the ``api-ms-win-crt-*.dll`` libraries at runtime. These libraries can be found installed in the Windows systems folders.

The **Msys2 MinGW Clang** links with the GNU ``libstdc++`` (it can link with ``libstdc++`` or ``libstdc++11``), resulting in a runtime dependency to ``libstdc++-6.dll`` and ``msvcrt.dll``, instead of the ``libc++.dll`` that **Msys2 Clang** uses. It might be worth noting that the ``msvcrt.dll`` is considered to be an older Windows API compared with ``api-ms-win-crt-*.dll``, but also more backwards compatible with older Windows OS versions (7, 8), while the latter only comes by default since Windows 10.

The executables built with the **Cygwin Clang** compiler use the ``cygstdc++-6.dll`` and ``cygwin1.dll`` runtimes when being instructed to use the ``libstdc++`` (or ``libstdc++11``). But they can also be told to use ``libc++``, and that results in using a different runtime, depending on ``cygc++-1.dll, cyggcc_s-seh-1.dll, cygwin1.dll`` instead.

It is possible for all flavors to statically link the C++ standard libraries statically inside executables, in that case the C++ runtime libraries are no longer an explicit dependency, and only the system runtime will be reported by ``dumpbin``. This can also happen if we build a pure C application. However, this doesn’t mean that we can mix different libraries that depend on different runtimes in our applications, as they will be binary incompatible.


### Compiler differences

The runtime libraries used are not the only difference between the different Clang compilers, but there are also ABI differences between the flavors, like the size of some types as ``long double``. It is also very important to note that each flavor will use different preprocessor directives, which can have a very heavy impact on the created binaries, specially for multi-platform, multi-compiler optimized code that will rely on such preprocessor definitions.

Here is a table summarizing some different preprocessor definitions (details on how to reproduce this table are explained below), building for C++17:

***

<table>
  <colgroup>
    <col width="10%" />
    <col width="13%" />
    <col width="20%" />
    <col width="20%" />
    <col width="17%" />
    <col width="20%" />
  </colgroup>
  <thead>
    <tr>
      <th>Flavor</th>
      <th>Arch</th>
      <th>Version</th>
      <th>Standard</th>
      <th>Subsystem</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>msvc</td>
      <td>_M_X64</td>
      <td>_MSC_VER=1944</td>
      <td>_MSVC_LANG=201703<br> __cplusplus=199711</td>
      <td></td>
      <td>The standard __cplusplus is not correct by default, need extra /Zc flag</td>
    </tr>
    <tr>
      <td>LLVM/ Clang</td>
      <td>_M_X64<br> __x86_64__</td>
      <td>_MSC_VER=1944<br> __clang_major__=23</td>
      <td>_MSVC_LANG=201703<br> __cplusplus=201703</td>
      <td></td>
      <td>The _MSC_VER is the one of the MSVC toolset being used, and can be changed using another one</td>
    </tr>
    <tr>
      <td>Visual Studio ClangCL</td>
      <td>_M_X64<br> __x86_64__</td>
      <td>_MSC_VER=1944<br> __clang_major__=19</td>
      <td>_MSVC_LANG=201703<br> __cplusplus=201703</td>
      <td></td>
      <td>Same flags as LLVM/Clang</td>
    </tr>
    <tr>
      <td>Msys2 Clang</td>
      <td>_M_X64<br> __x86_64__</td>
      <td>__GNUC__=4<br> __GNUC_MINOR__=2<br> __clang_major__=23</td>
      <td>__cplusplus=201703</td>
      <td>__MINGW32__=1<br> __MINGW64__=1</td>
      <td>The MSVC related flags are replaced with GNU and standard ones</td>
    </tr>
    <tr>
      <td>Msys2 MinGW Clang</td>
      <td>_M_X64<br> __x86_64__</td>
      <td>__GNUC__=4<br> __GNUC_MINOR__=2<br> __clang_major__=23</td>
      <td>__cplusplus=201703<br> _GLIBCXX_USE_CXX11_ABI=1</td>
      <td>__MINGW32__=1<br> __MINGW64__=1</td>
      <td>Definition of _GLIBCXX_USE_CXX11_ABI evidence the libstdc++/libstdc++11 stdlib</td>
    </tr>
    <tr>
      <td>Cygwin Clang</td>
      <td>__x86_64__</td>
      <td>__GNUC__=4<br> __GNUC_MINOR__=2<br> __clang_major__=22</td>
      <td>__cplusplus=201703<br> _GLIBCXX_USE_CXX11_ABI=0</td>
      <td>__CYGWIN__=1</td>
      <td></td>
    </tr>
  </tbody>
</table>

***

On the architecture side, all Clang versions, except the Cygwin one, will declare both the MSVC specific ``_M_X64`` and the GNU and Clang ``__x86_64__`` one.

The compiler version varies between the 2 major families. The VS based ones will define ``_MSC_VER=1944`` (that belongs to the v144 toolset, the latest one in Visual Studio 2022), together with the ``__clang_major__`` one for the Clang compiler. Note how the **Visual Studio ClangCL** and the **LLVM/Clang** versions are different, in this case, we are using **LLVM/Clang** 23 so we can manually check our build used the correct compiler (the **Visual Studio ClangCL** bundled one is version 19).

It is completely possible to use a different VS version when using **LLVM/Clang**. By default it will use the latest runtime, but by activating the environment (via ``vcvars`` or running in another VS version prompt) it is possible to use that version instead, as evidenced by a preprocessor definition like ``_MSC_VER=192X``. It is also possible to alter the default MSVC compatibility behavior with the compiler option ``-fms-compatibility-version``, which makes clang behave like other MSVC version, or ``-fmsc-version`` to just override the ``_MSC_VER`` value.

On the other hand, the Msys2 based Clang compilers will define ``__GNUC__`` flags instead, while still using the ``__clang_major__`` definitions. These definitions can be controlled with the ``-fgnuc-version`` compiler option, but note that it doesn’t really activate or deactivate the GNU extensions in Clang, just change the values of the preprocessor definitions.

Something similar happens with the C++ standard. The VS based Clang compilers will define both the VS specific ``_MSVC_LANG``, and the C++ standard ``__cplusplus``. Note however, how the Msys2 MinGW Clang might also define the ``_GLIBCXX_USE_CXX11_ABI`` to instruct to use the ``libstdc++`` or the ``libstdc++11`` C++ standard library.

Note how the vanilla **msvc** will report ``__cplusplus199711``, even if the ``_MSVC_LANG=201703`` is correct to represent C++17. You would need to explicitly define ``/Zc:__cplusplus`` to have ``__cplusplus`` correctly defined.


## Configuring and testing different setups with CMake and Conan

This section illustrates how to test the different Clang flavors using CMake and Conan, as it provides a good abstraction layer over them, and allows to summarize the different configurations that are needed.

It requires having CMake>=3.23 and Conan 2 installed in the system (the examples use Conan 2.36). Every individual subsection will describe the specific of the Clang installation.

Let's start with a simple C++ "hello" world project, that can be created with the predefined template:

```bash
$ conan new cmake_lib -d name=hello -d version=0.1
```

Note that this is a CMake based project, that contains something very similar to the code posted above, and such a project is agnostic of Conan, its CMakeLists.txt does not contain anything Conan related. The ``conanfile.py`` recipe will allow us to build the project easily with different configurations (in this case different Clang variants).

Let's start with the "vanilla" **msvc** build, and there learn about the necessary configuration changes. The profile that we will use is:

**msvc**

```ini
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=msvc
compiler.version=194
compiler.cppstd=17
compiler.runtime=dynamic
```

Where ``compiler.version=194`` is the compiler version (19.4, toolset v144) of the latest Visual Studio 2022.

This profile can be passed in the command line:

```sh
$ conan create . -pr=msvc
...

hello/0.1: Hello World Release!
  hello/0.1: _M_X64 defined
  hello/0.1: MSVC runtime: MultiThreadedDLL
  hello/0.1: _MSC_VER1944
  hello/0.1: _MSVC_LANG201703
  hello/0.1: __cplusplus199711
```

### LLVM/Clang

To install this, go to the [LLVM Github downloads](https://github.com/llvm/llvm-project/releases), fetch the Windows installer (LLVM 23.1.7 is the one used in this blog post), and install it. It is not necessary to put it in the system PATH, and probably it is not recommended if you are using different compilers.

To build and test this project we will use the following profile (explained below):

**llvm_clang**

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

[buildenv]
PATH=+(path)C:/Program Files/LLVM/bin

[conf]
tools.cmake.cmaketoolchain:generator=Ninja

[tool_requires]
ninja/[*]
```

And apply it with

```sh
$ conan create . -pr=llvm_clang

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

Lets explain some interesting details of the profile.

- ``compiler.version`` is the version of Clang, not of Visual Studio. Check it with ``clang --version``
- ``compiler.cppstd=17``. It can also be ``gnu17``, because the clang compiler supports GNU extensions
- ``compiler.runtime=dynamic``. In Windows, it is possible to link with the runtime statically or dynamically. Conan translates this to CMake with ``CMAKE_MSVC_RUNTIME_LIBRARY``, which can take values as ``MultiThreadedDLL``, ``MultiThreadedDebug`` which will be converted to the corresponding VS flags ``/MT /MTd /MD /MDd``
- ``compiler.runtime_type``. To complement the static/dynamic runtime, this setting defines if the runtime will be Debug or Release. If it is not in the profile, Conan fills it in from the ``build_type``
- ``compiler.runtime_version=v144``. The MSVC toolset that provides the standard library and runtime: ``v143`` for the 14.3x toolsets, ``v144`` for the 14.4x ones of Visual Studio 2022, and ``v145`` for Visual Studio 2026. Conan uses it to activate the matching Visual Studio environment. Note that ``conan profile detect`` can only guess it: for Clang on Windows it assumes ``v143`` and warns about it
- ``[tool_requires]`` gets Ninja from ConanCenter. Remove it if you already have Ninja installed

As the ``[buildenv]`` section is showing, it is necessary to add the path to the Clang compiler to the ``PATH``. Note that this is using the ``PATH=+(path)`` syntax, which means **prepend** to the ``PATH``. **You need it even if LLVM is already in your system ``PATH``**: Conan activates the Visual Studio environment, which puts ``cl.exe`` ahead of it, and CMake picks that one. Without this line the build succeeds, but it is compiled with MSVC and the package is stored as a Clang one. Check the ``The CXX compiler identification is ...`` line of the output.

The good thing of defining such PATH env-vars in a profile, is that they are not permanently defined, and only applied for the command using such a profile.

#### The clang-cl driver

``clang-cl`` is the same compiler accepting ``cl.exe`` arguments, which is useful when a project has MSVC flags hardcoded in its build files. To use it, we only need to tell Conan which executables to run, with the ``tools.build:compiler_executables`` configuration:

**llvm_clang_cl**

```ini
include(llvm_clang)

[conf]
tools.build:compiler_executables={"c": "clang-cl", "cpp": "clang-cl"}
```

```sh
$ conan create . -pr=llvm_clang_cl
...
-- The CXX compiler identification is Clang 23.1.7 with MSVC-like command-line
...
```

The program output is the same as before, because only the command line syntax has changed. The driver is a ``[conf]``, not a setting, so it is not part of the ``package_id``: a package built with ``clang`` and one built with ``clang-cl`` are the same binary for Conan.

#### LLVM/Clang with different generators and runtimes

The profile above uses the ``Ninja`` generator. Without that ``conf``, the default CMake generator for ``compiler=clang`` on Windows is ``MinGW Makefiles``, which needs ``mingw32-make`` in the ``PATH``. If you take it from an Msys2 installation, **append** it, so it doesn't bring its compilers in front of yours:

```ini
[buildenv]
PATH=+(path)C:/Program Files/LLVM/bin
PATH+=(path)C:/msys64/mingw64/bin
```

``NMake Makefiles`` needs one more line. With that generator CMake asks for ``cl`` by name, so prepending the LLVM folder is not enough, and the build silently uses MSVC. Name the compiler explicitly:

```ini
[conf]
tools.cmake.cmaketoolchain:generator=NMake Makefiles
tools.build:compiler_executables={"c": "clang", "cpp": "clang++"}
```

If we wanted to link the runtime statically, we can do:

```sh
$ conan create . -pr=llvm_clang -s compiler.runtime=static
```

The program output would be still the same, but if we inspect the resulting ``example.exe`` executable with ``dumpbin``, we will realize that now it only depends on KERNEL32.dll, and none of the other runtime dynamic libraries.

Finally, if we wanted to use the same compiler, but using the Visual Studio 2019 runtime (the v142 toolset), we could do:

```sh
$ conan create . -pr=llvm_clang -s compiler.runtime_version=v142
```

With this, the program reports a ``_MSC_VER`` of the 192X family. Note that Conan looks for the Visual Studio version that owns that toolset, so this needs Visual Studio 2019 installed: having only the v142 build tools inside Visual Studio 2022 is not enough.


### Visual Studio ClangCL

The way to install the Clang compiler inside Visual Studio is to use their own VS Installer application, and select the "C++ Clang tools for Windows" component. Read the [Microsoft Clang install docs](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170) for more details. It will use it via the ``clang-cl.exe`` compiler driver that is compatible with the MSVC compiler command line arguments. The compiler is still the same internally (the same as **LLVM/Clang**), just it will accept Visual Studio arguments compatible with **msvc** ``cl.exe`` compiler.

The profile that we are going to use in this case carries over a lot of the same settings as we saw previously:

**vs_clang**

```ini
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

But there are a couple of differences:

- It doesn’t need to define the ``PATH`` to the compiler, as it will be using a "Visual Studio" CMake generator
- The way to say we want the **Visual Studio ClangCL** is ``tools.cmake.cmaketoolchain:generator=Visual Studio 17``: then ``CMakeToolchain`` sets the ``ClangCL`` platform toolset, and Visual Studio knows how to locate everything. For Visual Studio 2026, use ``Visual Studio 18``, ``compiler.runtime_version=v145`` and the version of the Clang it bundles, which is not the same one: ``compiler.version=22`` at the time of writing

With:

```sh
$ conan create . -pr=vs_clang
...
-- Conan toolchain: CMAKE_GENERATOR_TOOLSET=ClangCL
...
-- The CXX compiler identification is Clang 19.1.5 with MSVC-like command-line
```

We will obtain the same output as the above with the **LLVM/Clang** tooling, except for the Clang version. The binary is supposed to be the same when the Clang major version matches (not necessarily bit by bit, check about this in this [non-deterministic builds blog post](https://blog.conan.io/2019/09/02/Deterministic-builds-with-C-C++.html)), as ``compiler.version`` is part of the ``package_id``. The settings regarding the runtime are still necessary, and should match the CMake ``Visual Studio`` generator being used.

A "Visual Studio" generator uses the bundled Clang, not your own LLVM installation. To use another one, MSBuild needs two properties, ``LLVMInstallDir`` and ``LLVMToolsVersion``: with only the first one, CMake fails to identify the compiler. You can define them as environment variables in a profile, because MSBuild reads them as properties:

**vs_clang_llvm**

```ini
include(vs_clang)

[settings]
compiler.version=23

[buildenv]
LLVMInstallDir=C:/Program Files/LLVM
LLVMToolsVersion=23.1.7
```

```sh
$ conan create . -pr=vs_clang_llvm
...
-- The CXX compiler identification is Clang 23.1.7 with MSVC-like command-line
```

Remember to set ``compiler.version`` to the version of that Clang. Conan doesn't check it: with ``compiler.version=19`` the build succeeds too, and the package is stored as a Clang 19 one.

The same two properties can also be defined in a ``Directory.Build.props`` file. MSBuild looks for it in the folders above the build folder, and ``conan create`` builds the package inside the Conan cache, so a file next to your sources is used for the ``test_package`` but not for the package:

```xml
<Project>
  <PropertyGroup>
    <LLVMInstallDir>C:\MyLLVMRootDir</LLVMInstallDir>
    <LLVMToolsVersion>23.1.7</LLVMToolsVersion>
  </PropertyGroup>
</Project>
```


### Msys2 Clang

The first step to use this compiler is to install Msys2, it can be done following the instructions at the [Msys2 site](https://www.msys2.org/). To install and uninstall things inside the different Msys2 environments, the ``pacman`` system package manager can be used. To install the development Clang toolchain, inside the clang64 environment, it is possible to install it with ``$ pacman -S mingw-w64-clang-x86_64-toolchain``

This will be the profile to use for this case:

**msys2_clang**

```ini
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

There are some important differences with respect to the previous MSVC-based Clang compilers:

- The ``compiler.runtime`` settings are no longer defined. Such runtime settings refer to Windows and MSVC runtime, and are not relevant to the GNU toolchain
- In Clang and GNU compilers, the stdlib is managed by the ``compiler.libcxx`` which in this case is set to ``libc++``
- Besides the ``[buildenv]`` PATH pointing to the location of the Clang compiler inside Msys2, it is necessary the equivalent in runtime ``[runenv]``, so when the ``conanfile.py`` executes the executable, it can find the ``libc++.dll`` dynamic library. The above compilers runtimes were in the system and automatically picked up.

When executing the ``conan create`` we should see:

```sh
$ conan create . -pr=msys2_clang
...
hello/0.1: Hello World Release!
  hello/0.1: _M_X64 defined
  hello/0.1: __x86_64__ defined
  ...
  hello/0.1: __cplusplus201703
  hello/0.1: __GNUC__4
  hello/0.1: __GNUC_MINOR__2
  hello/0.1: __clang_major__23
  hello/0.1: __clang_minor__1
  hello/0.1: __MINGW32__1
  hello/0.1: __MINGW64__1
```

### Msys2 MinGW Clang

This compiler is installed with ``pacman -S mingw-w64-x86_64-clang`` inside the Msys2 MinGW64 terminal. Note the command is not exactly the same as the above (that uses the ``mingw-w64-clang-x86_64-toolchain`` package instead). Remember that Msys2 is phasing out the MinGW64 environment, so don't start new projects there. For a new one that needs ``libstdc++``, use UCRT64, with its own ``bin`` folder in the profile.

The profile used for this configuration is:

**msys2_mingw_clang**

```ini
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=23
compiler.cppstd=gnu17
compiler.libcxx=libstdc++11

[buildenv]
PATH=+(path)C:/msys64/mingw64/bin

[runenv]
PATH=+(path)C:/msys64/mingw64/bin

[conf]
tools.build:compiler_executables={"c": "clang", "cpp": "clang++"}
tools.cmake.cmaketoolchain:generator=Ninja

[tool_requires]
ninja/[*]
```

The main differences with the above **Msys2 Clang** are:

- ``PATH`` points to a different location, the one of MinGW64, not the one of clang
- ``compiler.libcxx=libstdc++11`` now uses the gcc ``libstdc++`` C++ standard library instead of the ``libc++`` used by **Msys2 Clang**
- ``tools.build:compiler_executables`` is necessary here: this environment also contains GCC, and CMake picks it first, failing with ``unrecognized command-line option '-stdlib=libstdc++'``

And running ``conan create`` with that profile, will result in:

```sh
$ conan create . -pr=msys2_mingw_clang
...
hello/0.1: Hello World Release!
  hello/0.1: _M_X64 defined
  hello/0.1: __x86_64__ defined
  hello/0.1: _GLIBCXX_USE_CXX11_ABI 1
  ...
  hello/0.1: __cplusplus201703
  hello/0.1: __GNUC__4
  hello/0.1: __GNUC_MINOR__2
  hello/0.1: __clang_major__23
  hello/0.1: __clang_minor__1
  hello/0.1: __MINGW32__1
  hello/0.1: __MINGW64__1
```

Where we can appreciate that everything is the same, except the preprocessor definition ``_GLIBCXX_USE_CXX11_ABI 1`` indicating the usage of ``libstdc++11``.

### Cygwin Clang

Cygwin itself can be installed from [Cygwin site](https://www.cygwin.com/install.html), and installing Clang compiler inside it, can be done with its GUI installer, selecting the [``clang``](https://cygwin.com/packages/summary/clang.html), ``gcc-g++`` and ``make`` packages (and ``libc++-devel`` to use ``libc++``) and clicking on "install" button.

The profile used in this case is also similar:

**cygwin_clang**

```ini
[settings]
os=Windows
arch=x86_64
build_type=Release
compiler=clang
compiler.version=22
compiler.cppstd=gnu17
compiler.libcxx=libstdc++

[buildenv]
PATH=+(path)C:/cygwin64/bin

[runenv]
PATH=+(path)C:/cygwin64/bin

[conf]
tools.build:compiler_executables={"c": "clang", "cpp": "clang++"}
tools.cmake.cmaketoolchain:generator=Unix Makefiles
```

But with some minor changes:

- The path location of the environments point to the cygwin "bin" folder
- It is necessary to indicate that ``Unix Makefiles`` are necessary, as the default ``MinGW Makefiles`` will not work
- The compiler version must match the one installed in cygwin
- ``compiler_executables`` is necessary too, as CMake would pick GCC
- The ``compiler.libcxx`` here is ``libstdc++``, but it can also be ``libstdc++11`` and even ``libc++``, resulting in this later case in using different runtime libraries (check the "Different runtimes" section)

The result of creating this package shows:

```sh
$ conan create . -pr=cygwin_clang
...
hello/0.1: Hello World Release!
  hello/0.1: __x86_64__ defined
  hello/0.1: _GLIBCXX_USE_CXX11_ABI 0
  hello/0.1: __cplusplus201703
  hello/0.1: __GNUC__4
  hello/0.1: __GNUC_MINOR__2
  hello/0.1: __clang_major__22
  hello/0.1: __clang_minor__1
  hello/0.1: __CYGWIN__1
```


## Building dependencies from source

ConanCenter publishes Windows binaries built with ``msvc``, not with Clang. Although the ABI is compatible for the Visual Studio based flavors, ``compiler=clang`` is a different configuration with a different ``package_id``, so dependencies need to be built from source the first time:

```sh
$ conan install --requires=zlib/1.3.1 --requires=fmt/11.2.0 -pr=llvm_clang --build=missing
```

Those binaries are also valid for ``llvm_clang_cl``, and for ``vs_clang`` when its Clang has the same major version. Remember that the recipes of your dependencies must also support Clang on Windows, and not all of them have been tested with it. To avoid building them again on every machine, upload the binaries to your own server with ``conan upload "*" -r=myremote -c``.


## Coming from Conan 1

If you have the profiles of the original version of this article, these are the main changes:

- ``tools.env.virtualenv:auto_use`` is gone. The ``[buildenv]`` and ``[runenv]`` of a profile are always applied.
- ``conan new hello/0.1 -m=cmake_lib`` is now ``conan new cmake_lib -d name=hello -d version=0.1``.


## Conclusions

The **Cygwin Clang** has been overwhelmingly replaced by the Msys2 flavors for this reason we are suggesting starting new efforts using the other flavors.

To decide between the MSVC based Clang flavors (**LLVM/Clang** and **Visual Studio ClangCL**) and the Msys2 based ones, the decision should be made depending on the other project constraints. In general the MSVC based Clang provides better compatibility with other Windows binary libraries and the system in general, while using the Msys2 subsystem flavor can work better if there are some other dependencies that heavily rely on GNU tools and wouldn’t work well with the MSVC compiler.

Between **Msys2 Clang** and **Msys2 MinGW Clang**, the decision should be made similarly. If there are other dependencies of the project that rely on ``libstdc++`` runtime that have to play together, the UCRT64 environment is probably the way to go, but otherwise, it seems that **Msys2 Clang** with ``libc++`` could be the way to go.

In MSVC-based Clang, between **LLVM/Clang** and **Visual Studio ClangCL**, the final decision is probably the IDE. If a lot of development happens on Windows and developers want to use Visual Studio IDE, then the **Visual Studio ClangCL** will be better. If on the contrary most development happens in Linux, and Windows devs are happy with VS Code editor and using Ninja (which many developers love because of it being very fast), then **LLVM/Clang** could be a better choice.

For more details, see the documentation about [using LLVM/Clang with CMakeToolchain](https://docs.conan.io/2/examples/tools/cmake/cmake_toolchain/llvm_clang.html) and [with Autotools](https://docs.conan.io/2/examples/tools/autotools/llvm_clang.html). If something doesn't work for your setup, please open an issue in [github.com/conan-io/conan](https://github.com/conan-io/conan/issues).
