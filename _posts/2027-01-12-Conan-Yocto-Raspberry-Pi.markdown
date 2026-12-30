---
layout: post
comments: false
title: "Conan and Yocto: from the SDK to the image on a Raspberry Pi Zero 2 W"
description: "We have renewed meta-conan, the Yocto layer for Conan. We show what is new by writing a small app for an OLED display, building it with the Yocto SDK and shipping it in an image for a Raspberry Pi Zero 2 W."
meta_title: "Conan and Yocto: from the SDK to the image on a Raspberry Pi - Conan Blog"
keywords: "conan, C++, yocto, meta-conan, bitbake, embedded, SDK, cross-compile, raspberry pi, wiringpi, oled"
categories: [cpp, conan, yocto, embedded, raspberrypi]
---

We know that many of you build products with the [Yocto Project](https://www.yoctoproject.org/), and that
C and C++ dependencies are a recurring topic there. The application team works with a `conanfile` and CMake.
The team that builds the image works with layers and bitbake recipes. Somewhere in between, every library has
to be described twice.

It has been a while since we first
[wrote about Conan and Yocto](https://blog.conan.io/2019/07/26/Conan-Yocto-integration.html). During the last weeks
we have renewed [meta-conan](https://github.com/conan-io/meta-conan), the Yocto layer for Conan, with one
goal: **the same `conanfile` should work on the developer's machine and inside the image build**.

To see how that feels in practice, we took a Raspberry Pi Zero 2 W and a small OLED display, and went from an
empty folder to an image that contains our application.

<figure class="centered">
    <img src="{{ site.baseurl }}/assets/post_images/2027-01-12/circuit.webp"
         style="display: block; margin-left: auto; margin-right: auto;"
         alt="Raspberry Pi Zero 2 W with an OLED display pins connection diagram"/>
    <figcaption style="text-align: center; font-size: 0.9em;">
        Diagram of the Raspberry Pi Zero 2 W connected to the OLED display
    </figcaption>
</figure>

## What is new in meta-conan

- **Conan in the Yocto SDK.** The SDK can now include the Conan client, together with the host and build profiles
  generated from the configuration of your image.
- **Your `conanfile` in a bitbake recipe.** We have rewritten `conan.bbclass`. A CMake project with a `conanfile`
  only needs to inherit it. A single task downloads the dependencies, and the rest of the build
  works without network access.
- **Published packages in the image.** Set `CONAN_PKG = "mosquitto/2.0.18"` in a bitbake recipe, and the package is
  installed into the image with all its Conan dependencies.
- **One branch for the current releases.** The `main` branch supports Scarthgap (5.0) and Wrynose (6.0) with Conan 2, and
  our CI tests both.

In this post we will use the first two.

## The application

Our application prints a greeting on an SSD1306 display, one of those 128x64 OLED modules connected
through I2C. It only needs four wires to the board: 3.3 V, ground, SDA (GPIO 2) and SCL (GPIO 3).
The code has two dependencies, both available in Conan Center:
[wiringpi](https://conan.io/center/recipes/wiringpi) to talk to the display, and
[stb](https://conan.io/center/recipes/stb), whose tiny `stb_easy_font` saves us from drawing the letters ourselves.

**`conanfile.txt`**

```ini
[requires]
wiringpi/3.20
stb/cci.20240531

[generators]
CMakeDeps
CMakeToolchain

[layout]
cmake_layout
```

**`CMakeLists.txt`**

```cmake
cmake_minimum_required(VERSION 3.15)
project(oled-hello CXX)

find_package(wiringpi REQUIRED CONFIG)
find_package(stb REQUIRED CONFIG)

add_executable(oled-hello main.cpp)
target_link_libraries(oled-hello PRIVATE wiringpi::wiringpi stb::stb)

install(TARGETS oled-hello DESTINATION ${CMAKE_INSTALL_BINDIR})
```

There is nothing about Yocto in these two files. The code is short too:

<details markdown="1">

<summary markdown="span">Here is the complete `main.cpp` (click to show).</summary>

```cpp
#include <algorithm>
#include <array>
#include <cstdint>
#include <cstdio>
#include <initializer_list>

#include <stb_easy_font.h>
#include <wiringPiI2C.h>

constexpr int WIDTH = 128, HEIGHT = 64;
std::array<uint8_t, WIDTH * HEIGHT / 8> screen{};  // 1 bit per pixel, in rows of 8 pixels

// stb_easy_font turns the text into rectangles, and we fill them in the screen buffer
void draw_text(int x, int y, int scale, const char *text) {
    struct Vertex { float x, y, z; uint8_t color[4]; };
    static Vertex v[4000];
    int quads = stb_easy_font_print(0, 0, const_cast<char *>(text), nullptr, v, sizeof(v));
    for (int q = 0; q < quads; q++) {
        const Vertex &from = v[q * 4], &to = v[q * 4 + 2];
        for (int py = y + from.y * scale; py < y + to.y * scale; py++)
            for (int px = x + from.x * scale; px < x + to.x * scale; px++)
                if (px >= 0 && px < WIDTH && py >= 0 && py < HEIGHT)
                    screen[px + py / 8 * WIDTH] |= 1 << (py % 8);
    }
}

int main() {
    int oled = wiringPiI2CSetup(0x3C);
    if (oled < 0) {
        std::puts("OLED display not found");
        return 1;
    }

    // SSD1306 start-up: 128x64, horizontal addressing, charge pump on, display on
    for (int command : {0xAE, 0xA8, 0x3F, 0xD3, 0x00, 0x40, 0xA1, 0xC8, 0xDA, 0x12, 0x20, 0x00,
                        0x21, 0, 127, 0x22, 0, 7, 0xA4, 0xA6, 0x8D, 0x14, 0xAF})
        wiringPiI2CWriteReg8(oled, 0x00, command);

    draw_text(20, 8, 3, "Conan");
    draw_text(24, 44, 1, "built with Yocto");

    for (size_t i = 0; i < screen.size(); i += 16) {
        uint8_t data[17] = {0x40};  // 0x40: what follows are pixels
        std::copy_n(&screen[i], 16, data + 1);
        wiringPiI2CRawWrite(oled, data, sizeof(data));
    }
    std::puts("Hello from the OLED display!");
}
```

</details>
<br>

## Developing with the SDK

A Yocto SDK is an installer with the cross-compiler and the libraries of your image. Whoever builds the image
generates it once, and the application developers do not need bitbake at all.

<div style="text-align: center;">
  <img src="{{ site.baseurl }}/assets/post_images/2027-01-12/sdk_diagram.webp"
       alt="The image builder generates the SDK installer with bitbake. The application developer installs it and cross-compiles the project with Conan"/>
</div>
<br>

On the image side, we started from a Wrynose build with
[meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) and
[meta-conan](https://github.com/conan-io/meta-conan#adding-the-layer), and added this to `local.conf`:

```
MACHINE = "raspberrypi0-2w-64"

# The display is connected through I2C
ENABLE_I2C = "1"
KERNEL_MODULE_AUTOLOAD:append = " i2c-dev i2c-bcm2835"
IMAGE_INSTALL:append = " i2c-tools libstdc++"

# Conan in the SDK
IMAGE_CLASSES += "conan-sdk"
```

**That last line is all it takes to have Conan in the SDK.** Now we can generate it:

```bash
$ bitbake core-image-minimal -c populate_sdk
```

From here on we are application developers. We install the SDK, activate its environment and run the usual Conan
and CMake commands:

```bash
$ ./tmp/deploy/sdk/poky-glibc-x86_64-core-image-minimal-*.sh -y -d ~/oled-sdk
$ source ~/oled-sdk/environment-setup-*

$ cd oled-hello
$ conan install . -pr:h "$CONAN_YOCTO_HOST_PROFILE" -pr:b "$CONAN_YOCTO_BUILD_PROFILE" --build=missing
$ cmake --preset conan-release
$ cmake --build --preset conan-release
```

The environment script defines the two variables with the profiles. The host profile describes our board, and nobody
had to write it. **meta-conan translates the Yocto configuration into Conan settings**, such as the
tuning of the machine into `arch`, or the GCC of the image into `compiler.version`:

```ini
[settings]
os=Linux
arch=armv8
compiler=gcc
compiler.version=15
compiler.libcxx=libstdc++11
compiler.cppstd=gnu17
build_type=Release
```

If the image moves to another compiler or another board, the next SDK comes with the right profile. And when the generated
settings are not what you need, you can change them:

- **For everyone**, with variables in `local.conf`. For example, `CONAN_COMPILER_CPPSTD = "gnu20"` applies to
  the SDK and also to the recipes of the image.
- **Only for your project**, with a profile of your own on top of the generated one, as with any other Conan profile. It can
  change settings, or add options and configuration:

```bash
$ conan install . -pr:h "$CONAN_YOCTO_HOST_PROFILE" -pr:h ./my-app-profile -pr:b "$CONAN_YOCTO_BUILD_PROFILE" --build=missing
```

In a bitbake recipe, like the one we will write next, variables such as `CONAN_OPTIONS` do the same job. The
[variables reference](https://github.com/conan-io/meta-conan/blob/main/docs/variables.md#settings-of-the-host-profile)
of meta-conan lists everything that you can adjust.

Conan Center does not have a `wiringpi` binary for this configuration, so `--build=missing` builds it from source with
the compiler of the SDK. This happens only once, as the result stays in the Conan cache. The
application is now an ARM binary that we can copy to the board:

```bash
$ file build/Release/oled-hello
build/Release/oled-hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked...
```

**This is the loop you repeat while developing**: edit, build, copy, run. No image is built or flashed in the process.

## Shipping it in the image

Once the application works, it has to be part of the image. This is where we would usually write a bitbake recipe for the
application and one more for each dependency that Yocto does not have. With meta-conan, **the recipe
of the application is enough**:

**`oled-hello_1.0.bb`**

```
SUMMARY = "Greets from an OLED display"
LICENSE = "MIT & Unlicense & LGPL-3.0-only & GPL-2.0-only"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://conanfile.txt \
           file://conan.lock \
           file://CMakeLists.txt \
           file://main.cpp"
S = "${UNPACKDIR}"

inherit cmake conan
```

These are the same `conanfile.txt`, `CMakeLists.txt` and `main.cpp` we have been working with. The only new file is
`conan.lock`, a [lockfile](https://docs.conan.io/2/tutorial/versioning/lockfiles.html) that pins the dependencies, so that
every image build uses the same ones. We create it from the environment of the SDK:

```bash
$ conan lock create . -pr:h "$CONAN_YOCTO_HOST_PROFILE" -pr:b "$CONAN_YOCTO_BUILD_PROFILE"
```

Not writing recipes for the dependencies does not mean losing sight of them. Look at the `LICENSE` field: `GPL-2.0-only` is there
because of the Linux headers that `wiringpi` requires, which do not even appear in our `conanfile`. **meta-conan checks
the licenses of all the Conan dependencies**, including the transitive ones, and warns you when the recipe does
not list one of them.

Then we add the application to the image in `local.conf`, and build it:

```
IMAGE_INSTALL:append = " oled-hello"
```

```bash
$ bitbake core-image-minimal
```

After writing the image to an SD card and booting the board, the application is already there.
You can access it directly from the terminal on the board with UART or any other method you use to connect to the board, this blog post assumes you have a way to do that.

```bash
$ oled-hello
Hello from the OLED display!
```

What you will not find on the board is Conan. **It is only a build tool here**: it runs on the machine that builds the image, or
on the developer's machine as part of the SDK. What gets installed is a single executable, with its Conan
dependencies already linked into it.

<figure class="centered">
    <img src="{{ site.baseurl }}/assets/post_images/2027-01-12/rpi-zero-oled.webp"
         style="display: block; margin-left: auto; margin-right: auto;"
         alt="Close-up of the OLED display with the text: Conan, built with Yocto"/>
    <figcaption style="text-align: center; font-size: 0.9em;">
        The same application, now as part of the image
    </figcaption>
</figure>

## What we like about this flow

- **One description of the dependencies.** The application and the image share the `conanfile`, so there are no recipes to
  write for each library, and no versions to keep in sync between two teams.
- **Each team keeps its tools.** Developers use Conan and CMake as in any other project. Whoever builds the
  image still has a regular bitbake recipe, with its license checks and offline builds.
- **You can still use the libraries of Yocto.** If the image already has `zlib` or `openssl`, there is no need for a second
  copy. With [`CONAN_PLATFORM_REQUIRES`](https://github.com/conan-io/meta-conan/blob/main/docs/recipe.md#use-yocto-libraries-instead-of-conan-ones)
  in the recipe, your application and its Conan dependencies use the one from Yocto.

If your application is already published as a Conan package, you can skip its sources and
[install it into the image from your remote](https://github.com/conan-io/meta-conan/blob/main/docs/sdk-to-image.md)
with `CONAN_PKG`.

## Try it and tell us what you think

The [meta-conan](https://github.com/conan-io/meta-conan) repository has a guide for each of these flows, and
[examples](https://github.com/conan-io/meta-conan/tree/main/examples) that you can run without a board, because they use
QEMU. If you use a previous version of the layer, there is also a
[migration guide](https://github.com/conan-io/meta-conan/blob/main/docs/migration.md).

We have tested the integration with GCC toolchains and CMake projects. If your setup is different, or if something in your
Yocto workflow does not fit, please [open an issue](https://github.com/conan-io/meta-conan/issues).
We would love to know which boards you are using it on!
