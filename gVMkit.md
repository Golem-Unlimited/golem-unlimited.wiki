# gVMkit

## How it works

### Why it's necessary

See: https://github.com/golemfactory/golem-unlimited/wiki/Golem-Unlimited-Roadmap#Runtime-Environments

### Modified QEMU

- gVMkit is a modified QEMU - without most drivers.
- Windows: VirtFS / 9P support was implemented.
- Tested on Linux, not tested on Mac yet.

### Init

- Init process is linked with musl C library.
- Its parameters are taken from kernel parameters (which is not ideal - see roadmap).
- Init loads kernel modules.
- It runs rngd process (random number generator).
- Then it creates three necessary directories (TODO) and mounts OverlayFS.
- Init chroots into main directory.
- It runs the requested command.

## Roadmap for gVMkit

gVMkit command line interface should be very similar to Docker's CLI.

### Command line parameters

Currently, gVMkit uses parameters that are provided to the Linux kernel running inside QEMU. It should instead read commands from a Virtio channel (two-way message queue, simple protocol - TODO).

### Support reading from Docker Registry

gVMkit should support reading from docker registry with a pull command similar to `docker pull`. TODO: Describe this in detail.

### Support for running commands inside gVMkit

gVMkit should support running commands like `docker exec` on a running VM.

### Support for other Docker options

#### Setting environmental variables

Similar to `docker run -e "name=value"`.

#### Setting Linux capabilities

Similar to `docker run --cap-add=WAKE_ALARM --cap-drop=NET_RAW`.
