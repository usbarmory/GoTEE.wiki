GoTEE
=====

The GoTEE framework implements concurrent instantiation of
[TamaGo](https://github.com/usbarmory/tamago) based unikernels in
privileged and unprivileged modes, interacting with each other through monitor
mode and custom system calls.

With these capabilities GoTEE implements a
[TamaGo](https://github.com/usbarmory/tamago) based Trusted Execution
Environments (TEE), bringing Go memory safety, convenience and capabilities to
bare metal execution within ARM TrustZone Secure World or RISC-V Supervisor
Execution Environments.

GoTEE can supervise pure Go, Rust or C based freestanding Trusted Applets,
implementing the GoTEE API, as well as any operating system capable of running
in ARM TrustZone Normal World or RISC-V S-mode such as Linux.

<img src="https://github.com/usbarmory/GoTEE/wiki/images/diagram.jpg" width="350">

Features
========

* [Isolated execution contexts](https://github.com/usbarmory/GoTEE/wiki/Trusted-OS-and-Applet-execution) for ARM User mode, TrustZone Normal World or RISC-V Supervisor Mode

* [Opportunistic soft lockstep for fault detection](https://github.com/usbarmory/GoTEE/wiki/Examples#opportunistic-soft-lockstep)

* [API for Trusted OS implementation](https://github.com/usbarmory/GoTEE/wiki/System-Calls#gotee-system-calls) (Syscall, JSON-RPC and exception handlers)

Tutorial
========

This tutorial introduces the API implemented by the [GoTEE](https://github.com/usbarmory/GoTEE) project
which allows multiple execution domains under a trusted [TamaGo](https://github.com/usbarmory/tamago) unikernel.

The tutorial is implemented in the [GoTEE example](https://github.com/usbarmory/GoTEE-example).

1. [Introduction](https://github.com/usbarmory/GoTEE/wiki/Introduction)  
2. [Trusted OS and Applet execution](https://github.com/usbarmory/GoTEE/wiki/Trusted-OS-and-Applet-execution)
3. [System Calls](https://github.com/usbarmory/GoTEE/wiki/System-Calls)  
4. [Main OS execution](https://github.com/usbarmory/GoTEE/wiki/Main-OS-execution)
5. [TrustZone configuration](https://github.com/usbarmory/GoTEE/wiki/TrustZone-configuration)
6. [Examples](https://github.com/usbarmory/GoTEE/wiki/Examples)

Examples
========

See the [GoTEE-example](https://github.com/usbarmory/GoTEE-example)
repository and its [README](https://github.com/usbarmory/GoTEE-example/blob/master/README.md)
for compilation/execution instructions.

GoTEE API
=========

The GoTEE package API documentation can be found on [pkg.go.dev](https://pkg.go.dev/github.com/usbarmory/GoTEE).

Supported hardware
==================

The following table summarizes currently supported SoCs and boards.

| SoC             | Board                                                                                                                                                                                | SoC package                                                               | Board package                                                                        |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| NXP i.MX6ULZ    | [USB armory Mk II](https://github.com/usbarmory/usbarmory/wiki)                                                                                                                      | [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul)  | [usbarmory/mk2](https://github.com/usbarmory/tamago/tree/master/board/usbarmory)     |
| NXP i.MX6ULL    | [MCIMX6ULL-EVK](https://www.nxp.com/design/development-boards/i-mx-evaluation-and-development-boards/evaluation-kit-for-the-i-mx-6ull-and-6ulz-applications-processor:MCIMX6ULL-EVK) | [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul)  | [mx6ullevk](https://github.com/usbarmory/tamago/tree/master/board/nxp/mx6ullevk)     |
| NXP i.MX8M Plus | [8MPLUSLPD4-EVK](https://www.nxp.com/design/design-center/development-boards-and-designs/8MPLUSLPD4-EVK)                                                                             | [imx8mp](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx8mp)  | [imx8mpevk](https://github.com/usbarmory/tamago/tree/master/board/nxp/imx8mpevk)     |
| SiFive FU540    | [QEMU sifive_u](https://www.qemu.org/docs/master/system/riscv/sifive_u.html)                                                                                                         | [fu540](https://github.com/usbarmory/tamago/tree/master/soc/sifive/fu540) | [qemu/sifive_u](https://github.com/usbarmory/tamago/tree/master/board/qemu/sifive_u) |

Applications using GoTEE
========================

* [ArmoredWitness](https://github.com/transparency-dev/armored-witness) - cross-ecosystem witness network

Authors
=======

Andrea Barisani  
andrea@inversepath.com  

Andrej Rosano  
andrej@inversepath.com  

License
=======

GoTEE | https://github.com/usbarmory/GoTEE  
Copyright (c) The GoTEE authors. All Rights Reserved.

These source files are distributed under the BSD-style license found in the
[LICENSE](https://github.com/usbarmory/GoTEE/blob/master/LICENSE) file.
