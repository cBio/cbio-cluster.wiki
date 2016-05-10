# Docker

On hal, we require Docker to use TensorFlow. 

### Minimal set-up:

- be a member of the `docker` group
- interactive job on docker-capable node, e.g.: `qsub -I -l nodes=1:docker -q active` (remember to also request `gpus` if necessary)
- see [TensorFlow Download and Setup](https://www.tensorflow.org/versions/r0.7/get_started/os_setup.html#docker-installation),
  - GPU-version, use the [GPU-setup script](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/tools/docker/docker_run_gpu.sh), but see below for notes (replace `/usr/lib/x86_64-linux-gnu/libcuda.*` with `/usr/lib64/libcuda.*`)
  - non-GPU-version: `docker run -it b.gcr.io/tensorflow/tensorflow`
- test running a model using, e.g. `python /tensorflow/tensorflow/models/image/mnist/convolutional.py`

To have access to data outside the docker container, mount a directory to e.g. `/mnt`. See [here](https://github.com/cBio/cbio-cluster/wiki/Useful-Docker-Commands-and-Simple-Workflows) for more information.
In practice you modify the docker run command like so:
- GPU-version: (inside GPU-setup script) `docker run -it $CUDA_SO $DEVICES -v /path/to/directory/on/hal:/mnt "$@"`
- non-GPU-version: `docker run -it -v /path/to/directory/on/hal:/mnt b.gcr.io/tensorflow/tensorflow`

### GPU things

Firstly, the GPU has to have [CUDA compute capability](https://developer.nvidia.com/cuda-gpus) 3.5 or better, so the GTX-680s aren't good enough. Get a Titan-and-docker-enabled node with e.g. `qsub -I -l nodes=1:gpus=1:gtxtitan:docker:shared -q active`

Secondly, the [GPU-setup script](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/tools/docker/docker_run_gpu.sh) provided by TensorFlow needs tweaking. Replace

```
export CUDA_SO=$(\ls /usr/lib/x86_64-linux-gnu/libcuda.* | xargs -I{} echo '-v {}:{}')
```

with 
```
export CUDA_SO=$(\ls /usr/lib64/libcuda.* | xargs -I{} echo '-v {}:{}')
```

Thirdly, once you're in the Docker container you need to update `LD_LIBRARY_PATH` so it can find `libcuda.so.1`,
```
# export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64/
# ldconfig
```

# Errors

Some errors I have seen and their fixes:

### Unable to find libcuda.so.1

```
tensorflow/stream_executor/dso_loader.cc:105] successfully opened CUDA library libcublas.so locally
tensorflow/stream_executor/dso_loader.cc:105] successfully opened CUDA library libcudnn.so locally
tensorflow/stream_executor/dso_loader.cc:105] successfully opened CUDA library libcufft.so locally
tensorflow/stream_executor/dso_loader.cc:99] Couldn't open CUDA library libcuda.so.1. LD_LIBRARY_PATH: /usr/local/nvidia/lib:/usr/local/nvidia/lib64:
tensorflow/stream_executor/cuda/cuda_diagnostics.cc:121] hostname: 137addbf2d79
tensorflow/stream_executor/cuda/cuda_diagnostics.cc:146] libcuda reported version is: Not found: was unable to find libcuda.so DSO loaded into this program
tensorflow/stream_executor/cuda/cuda_diagnostics.cc:257] driver version file contents: """NVRM version: NVIDIA UNIX x86_64 Kernel Module  352.39  Fri Aug 14 18:09:10 PDT 2015
GCC version:  gcc version 4.4.7 20120313 (Red Hat 4.4.7-16) (GCC)

tensorflow/stream_executor/cuda/cuda_diagnostics.cc:150] kernel reported version is: 352.39
tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:1051] LD_LIBRARY_PATH: /usr/local/nvidia/lib:/usr/local/nvidia/lib64:
tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:1052] failed to find libcuda.so on this system: Failed precondition: could not dlopen DSO: libcuda.so.1; dlerror: libcuda.so.1: wrong ELF class: ELFCLASS32
tensorflow/stream_executor/dso_loader.cc:105] successfully opened CUDA library libcurand.so locally
```

**Fix**: follow the steps in [GPU things](https://github.com/ratschlab/lab/wiki/TensorFlow#gpu-things), specifically make sure `LD_LIBRARY_PATH` is set. You can try to make sure `libcuda.so.1` has been linked/found with
```
ldconfig -p | grep libcuda
```

### Using a GTX-680

```
tensorflow/core/common_runtime/gpu/gpu_device.cc:684] Ignoring gpu device (device: 0, name: GeForce GTX 680, pci bus id: 0000:03:00.0) with Cuda compute cap
ability 3.0. The minimum required Cuda capability is 3.5.
tensorflow/core/common_runtime/gpu/gpu_device.cc:684] Ignoring gpu device (device: 1, name: GeForce GTX 680, pci bus id: 0000:04:00.0) with Cuda compute cap
ability 3.0. The minimum required Cuda capability is 3.5.
tensorflow/core/common_runtime/gpu/gpu_device.cc:684] Ignoring gpu device (device: 2, name: GeForce GTX 680, pci bus id: 0000:83:00.0) with Cuda compute cap
ability 3.0. The minimum required Cuda capability is 3.5.
tensorflow/core/common_runtime/gpu/gpu_device.cc:684] Ignoring gpu device (device: 3, name: GeForce GTX 680, pci bus id: 0000:84:00.0) with Cuda compute cap
ability 3.0. The minimum required Cuda capability is 3.5.
```

**Fix**: Stop using the GTX-680s.

### GPUs in exclusive compute mode

```
I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:900] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA n
ode, so returning NUMA node zero
I tensorflow/core/common_runtime/gpu/gpu_init.cc:102] Found device 0 with properties:
name: GeForce GTX TITAN
major: 3 minor: 5 memoryClockRate (GHz) 0.8755
pciBusID 0000:03:00.0
Total memory: 6.00GiB
Free memory: 5.92GiB
I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:900] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA n
ode, so returning NUMA node zero
I tensorflow/core/common_runtime/gpu/gpu_init.cc:102] Found device 1 with properties:
name: GeForce GTX TITAN
major: 3 minor: 5 memoryClockRate (GHz) 0.8755
pciBusID 0000:04:00.0
Total memory: 6.00GiB
Free memory: 5.92GiB
I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:900] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA n
ode, so returning NUMA node zero
I tensorflow/core/common_runtime/gpu/gpu_init.cc:102] Found device 2 with properties:
name: GeForce GTX TITAN
major: 3 minor: 5 memoryClockRate (GHz) 0.8755
pciBusID 0000:83:00.0
Total memory: 6.00GiB
Free memory: 5.92GiB
I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:900] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA n
ode, so returning NUMA node zero
I tensorflow/core/common_runtime/gpu/gpu_init.cc:102] Found device 3 with properties:
name: GeForce GTX TITAN
major: 3 minor: 5 memoryClockRate (GHz) 0.8755
pciBusID 0000:84:00.0
Total memory: 6.00GiB
Free memory: 5.92GiB
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 0 to device ordinal 2
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 0 to device ordinal 3
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 1 to device ordinal 2
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 1 to device ordinal 3
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 2 to device ordinal 0
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 2 to device ordinal 1
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 3 to device ordinal 0
I tensorflow/core/common_runtime/gpu/gpu_init.cc:59] cannot enable peer access from device ordinal 3 to device ordinal 1
I tensorflow/core/common_runtime/gpu/gpu_init.cc:126] DMA: 0 1 2 3
I tensorflow/core/common_runtime/gpu/gpu_init.cc:136] 0:   Y Y N N
I tensorflow/core/common_runtime/gpu/gpu_init.cc:136] 1:   Y Y N N
I tensorflow/core/common_runtime/gpu/gpu_init.cc:136] 2:   N N Y Y
I tensorflow/core/common_runtime/gpu/gpu_init.cc:136] 3:   N N Y Y
I tensorflow/core/common_runtime/gpu/gpu_device.cc:717] Creating TensorFlow device (/gpu:0) -> (device: 0, name: GeForce GTX TITAN, pci bus id: 0000:03:00.0)
I tensorflow/core/common_runtime/gpu/gpu_device.cc:717] Creating TensorFlow device (/gpu:1) -> (device: 1, name: GeForce GTX TITAN, pci bus id: 0000:04:00.0)
I tensorflow/core/common_runtime/gpu/gpu_device.cc:717] Creating TensorFlow device (/gpu:2) -> (device: 2, name: GeForce GTX TITAN, pci bus id: 0000:83:00.0)
I tensorflow/core/common_runtime/gpu/gpu_device.cc:717] Creating TensorFlow device (/gpu:3) -> (device: 3, name: GeForce GTX TITAN, pci bus id: 0000:84:00.0)
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:51] Creating bin of max chunk size 1.0KiB
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:51] Creating bin of max chunk size 16.0KiB
...
(lines like this for a while)
...
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:51] Creating bin of max chunk size 4.00GiB
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:51] Creating bin of max chunk size 8.00GiB
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:73] Allocating 5.62GiB bytes.
I tensorflow/core/common_runtime/gpu/gpu_bfc_allocator.cc:83] GPU 0 memory begins at 0x4310b00000 extends to 0x4478618a67
F tensorflow/stream_executor/cuda/cuda_driver.cc:383] Check failed: CUDA_SUCCESS == dynload::cuCtxSetCurrent(context) (0 vs. 216)
Aborted
```

**Fix**: You need to set the compute mode of the GPUs to _non_-exclusive, by including `shared` in the `qsub` command, e.g.
```
qsub -I -q active -l nodes=1:gpus=1:gtxtitan:docker:shared
```
See also [this issue, sort of](https://github.com/tensorflow/tensorflow/issues/1534).