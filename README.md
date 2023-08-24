Fuchsia Driver Template Repository
=======================================

This repository is a template that we will use when creating new driver
repositories for Fuchsia.

Getting Started
=======================================

To perform an initial bootstrap, execute the following:

1. In a terminal, fetch all git submodules:

   ```posix-terminal
   git submodule init && git submodule update --recursive
   ```

1. Bootstrap the build environment:

   ```posix-terminal
   scripts/bootstrap.sh
   ```

1. Fetch and build the SDK:

   ```posix-terminal
   tools/bazel build @fuchsia_sdk//:fuchsia_toolchain_sdk
   ```

See the [getting started](https://fuchsia.dev/fuchsia-src/get-started/sdk/get-started-with-driver)
guide for more info.
