# GSP RPC binding generation for Nova
This is a simple out-of-tree kernel module designed for the sole purpose of generatiing bindings for GSP RPCs based on the open-source GSP headers available from https://github.com/NVIDIA/open-gpu-kernel-modules/. The results will be place in a file called `<OPEN_GPU_KERNEL_MODULES_VERSION>_bindings.rs` 

# Building
First clone the open-gpu-kernel-modules repository and checkout the version you desire building binding for. The version defaults to r000, which is what the nova-core driver currently uses; set `OPEN_GPU_KERNEL_VERSION` to build another.
To build run the following:
`NVIDIA_OPEN_GPU_KERNEL_PATH=<open gpu kernel modules directory> KDIR=<kernel output directory> make`
The result for use with nova-core will be in `<OPEN_GPU_KERNEL_MODULES_VERSION>_bindings.rs`. Eg: `r000_bindings.rs`

# Generating new bindings
The symbols for which bindings are generated is controlled by the nvidia-open-gpu-symbols.txt file. This is a simple list of symbols to generate bindings for.
Note that the correct header files from open-gpu-kernel-modules will likely need to be included by updating `<OPEN_GPU_KERNEL_MODULES_VERSION>_bindings.h`

A `skip:NAME` entry removes the constant NAME from the generated file. This trims constants that bindgen emits as part of a whole enum, which an allowlist cannot filter.
