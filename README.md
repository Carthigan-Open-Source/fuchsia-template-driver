Fuchsia <change_me> Driver Repository
=======================================

<change_me: This repository is a template that we will use when creating new
driver repositories for Fuchsia>.

Template repository is located in:
https://fuchsia.googlesource.com/template/driver/

Getting Started
=======================================

To perform an initial bootstrap, execute the following:

1. In a terminal, clone the repository:

   ```posix-terminal
   git clone https://fuchsia.googlesource.com/drivers/<change_me>
   ```

1. Change to that directory:

   ```posix-terminal
   cd <change_me>
   ```

1. Fetch all git submodules:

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

Building And Testing Driver
=======================================

Run the full test-suite with:

```posix-terminal
tools/bazel test :tests
```

Run only the <change_me> driver tests with:

```posix-terminal
tools/bazel test <change_me>:<fuchsia_unittest_package_name>
```
