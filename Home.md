Welcome to the pdf-editor wiki!

# Introduction

This PDF Editor is a native Mac port of the popular open-source PDF viewer and editor, PDF4QT. Built specifically for Apple Silicon, this version brings all the powerful functionalities of PDF4QT to macOS, providing a fast, modern, and reliable PDF-editing experience.

The focus is on creating a seamless and performant application that feels right at home on your Mac, while retaining the core features and robustness of the original project.

# Download

Download the latest release from [here](https://github.com/neailabs/pdf-editor/releases). It will be a .DMG file that you can double-click and open.

# Compiling

1. # Clone the repository<br>
   `git clone https://github.com/neailabs/pdf-editor`<br>
   `cd pdf-editor`

2. # Install dependencies
    
    * Xcode Command Line Tools, tar, git, zip, unzip, curl, and pkg-config. It is recommended to install these dependencies via Homebrew, such as via a terminal command:<br>
    `brew install zip unzip curl pkgconfig.`

    * [VCPKG](https://vcpkg.io/en/getting-started.html)<br>
    `git clone https://github.com/Microsoft/vcpkg.git`<br>
    `./vcpkg/bootstrap-vcpkg.sh -disableMetrics`<br>
    `VCPKG_ROOT=$(pwd)/vcpkg`


3. # Configure for Apple Silicon<br>
  `cmake -B build -S . \`<br>
  `-DPDF4QT_INSTALL_QT_DEPENDENCIES=0 \`<br>
  `-DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake \`<br>
  `-DCMAKE_INSTALL_PREFIX='/usr/local' \`<br>
  `-DCMAKE_BUILD_TYPE=Release \`<br>
  `-DCMAKE_OSX_ARCHITECTURES=arm64 \`<br>
  `-DVCPKG_TARGET_TRIPLET=arm64-osx`

4. # Build and install<br>
   `cmake --build build`
