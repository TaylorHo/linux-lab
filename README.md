# Linux Lab

> The purpose behind this devcontainer is to download any tool that need to be compiled/analyzed and do this inside a container that can be discarded when needed.

## Quick Start

Use this template or clone this template with:

```sh
git clone https://github.com/TaylorHo/linux-lab.git
```

## About

This is a Debian Linux dev container that comes with a whole set of compilatio tools ready to use.
It already have the `build-essential` package installed, making it easier to compile C/C++ and other types of codes.

**The architechture is fixed as x86 (amd64)**. This also works on macOS devices (due to Rosetta) and will be able to compile tools like Quantum Expresso, that normally would have problems compiling on a macOS device.

## Editing this Linux Lab

If you need more tools to be installed, take a look at the [Dev Containers features list](https://containers.dev/features).

If there's not the tool you're searching for, you can add it manually inside `.devcontainer/post-create.sh` and it will be installed following the commands you put there.
