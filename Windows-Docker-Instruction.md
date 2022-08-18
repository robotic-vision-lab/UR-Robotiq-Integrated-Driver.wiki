Download and install [Docker Desktop for Windows](https://www.docker.com/get-started/). You will be asked to log out to complete the
installation.

After installation is completed, enable Docker Backend for WSL 2.

![](media/docker-wsl.gif)

Once completed, verify Ubuntu have access to docker commands.

```console
wsl-user@host:~$ docker --version
Docker version 20.10.17, build 100c701
```

You would probably want to test NVIDIA accessibility, if applicable.

```console
wsl-user@host:~$ docker run --rm --gpus all nvidia/cuda:11.0.3-base-ubuntu20.04 nvidia-smi
Unable to find image 'nvidia/cuda:11.0.3-base-ubuntu20.04' locally
11.0.3-base-ubuntu20.04: Pulling from nvidia/cuda
d7bfe07ed847: Pull complete
75eccf561042: Pull complete
191419884744: Pull complete
a17a942db7e1: Pull complete
16156c70987f: Pull complete
Digest: sha256:57455121f3393b7ed9e5a0bc2b046f57ee7187ea9ec562a7d17bf8c97174040d
Status: Downloaded newer image for nvidia/cuda:11.0.3-base-ubuntu20.04
Thu Aug 18 03:32:19 2022
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 515.65.01    Driver Version: 516.94       CUDA Version: 11.7     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  Quadro P4000        On   | 00000000:01:00.0  On |                  N/A |
| 49%   49C    P0    30W / 105W |   1702MiB /  8192MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

This may have an impact on ROS depending on your usage. See [ROS (Docker) Hardware
Acceleration](http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration).

Now is also a good time to define Docker resources, defined by .wslconfig under your user directory
on Windows. See [Advanced settings configuration in
WSL](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig).
Mine is placed at `C:\Users\my_user_name\.wslconfig` and looked something like this:

```desktop
[wsl2]

# An absolute Windows path to a custom Linux kernel.
# Default is the Microsoft built kernel provided inbox
# Eaxmple: C:\\temp\\myCustomKernel
# kernel =

# How much memory to assign to the WSL 2 VM.
# Default to 50% of total memory on Windows or 8GB, whichever is less;
# on builds before 20175: 80% of your total memory on Windows
memory = 16GB

# How many processors to assign to the WSL 2 VM.
# Default is the same number of processors on Windows
processors = 6

# Boolean specifying if ports bound to wildcard or
# localhost in the WSL 2 VM should be connectable from
# the host via localhost:port.
localhostForwarding = true

# Additional kernel command line arguments.
# Example:vsyscall=emulate
# kernelCommandLine =

# How much swap space to add to the WSL 2 VM, 0 for no swap file.
# Swap storage is disk-based RAM used when memory demand exceeds limit on hardware device.
# Default to 25% of memory size on Windows rounded up to the nearest GB
swap = 8GB

# An absolute Windows path to the swap virtual hard disk.
# Example: C:\\temp\\wsl-swap.vhdx
swapFile = %USERPROFILE%\\AppData\\Local\\Temp\\swap.vhdx

# Default true setting enables Windows to reclaim unused memory allocated to WSL 2 virtual machine.
pageReporting = true

# Boolean to turn on or off support for GUI applications (WSLg) in WSL.
# WARNING: Only available for Windows 11.
guiApplications = true

# Boolean to turn on an output console Window that shows the contents of dmesg upon start of a WSL 2 distro instance.
# WARNING: Only available for Windows 11.
debugConsole = false

# Boolean to turn on or off nested virtualization, enabling other nested VMs to run inside WSL 2.
# WARNING: Only available for Windows 11.
nestedVirtualization = true

# The number of milliseconds that a VM is idle, before it is shut down.
# WARNING: Only available for Windows 11.
vmIdleTimeout = 60000
```

You would need to restart WSL backend for this to take effect, simply shut it down and reopen
another WSL terminal.

```console
user@host:~$ wsl --shutdown
```

Verify your RAM and CPU count are correct. The line `localhostForwarding = true` may have some
significance for later network configuration stuff. Choose your processor count wisely depending on
your specific usage.

![](media/htop.png)

You can now continue to [Repository Setup](Repository-Setup).