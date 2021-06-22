GoTEE
=====

The GoTEE framework implements concurrent instantiation of
[TamaGo](https://github.com/f-secure-foundry/tamago) based unikernels in
privileged and unprivileged modes, interacting with each other through monitor
mode and custom system calls.

With these capabilities GoTEE implements a [TamaGo](https://github.com/f-secure-foundry/tamago)
based Trusted Execution Environments (TEE), bringing Go memory safety,
convenience and capabilities to bare metal execution within TrustZone Secure
World or equivalent isolation technology.

GoTEE can supervise pure Go, Rust or C based freestanding Trusted Applets, implementing the GoTEE API,
as well as any operating system capable of running in TrustZone Normal World such as Linux.

A compatibility layer for
[libutee](https://optee.readthedocs.io/en/latest/architecture/libraries.html#libutee)
is planned, allowing execution of/as [OP-TEE](https://www.op-tee.org/)
compatible applets.

<img src="https://github.com/f-secure-foundry/GoTEE/wiki/images/diagram.jpg" width="350">

Tutorial
========

This tutorial introduces the API implemented by the [GoTEE](https://github.com/f-secure-foundry/GoTEE) project
which allows multiple execution domains under a trusted [TamaGo](https://github.com/f-secure-foundry/tamago) unikernel.

The tutorial is implemented in the [GoTEE example](https://github.com/f-secure-foundry/GoTEE-example).

1. [Introduction](https://github.com/f-secure-foundry/GoTEE/wiki/Introduction)  
2. [Trusted OS and Applet execution](https://github.com/f-secure-foundry/GoTEE/wiki/Trusted-OS-and-Applet-execution)
3. [System Calls](https://github.com/f-secure-foundry/GoTEE/wiki/System-Calls)  
4. [Main OS execution](https://github.com/f-secure-foundry/GoTEE/wiki/Main-OS-execution)
5. [TrustZone configuration](https://github.com/f-secure-foundry/GoTEE/wiki/TrustZone-configuration)

Examples
========

See the [GoTEE-example](https://github.com/f-secure-foundry/GoTEE-example)
repository and its [README](https://github.com/f-secure-foundry/GoTEE-example/blob/master/README.md)
for compilation/execution instructions.

GoTEE API
=========

The GoTEE package API documentation can be found on [pkg.go.dev](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE).

Supported hardware
==================

The following table summarizes currently supported SoCs and boards.

| SoC           | Board                                                                                                                                                                                | SoC package                                                                   | Board package                                                                                          |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| NXP i.MX6ULZ  | [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki)                                                                                                               | [imx6](https://github.com/f-secure-foundry/tamago/tree/master/soc/imx6)       | [usbarmory/mark-two](https://github.com/f-secure-foundry/tamago/tree/master/board/f-secure/usbarmory)  |
| NXP i.MX6ULL  | [MCIMX6ULL-EVK](https://www.nxp.com/design/development-boards/i-mx-evaluation-and-development-boards/evaluation-kit-for-the-i-mx-6ull-and-6ulz-applications-processor:MCIMX6ULL-EVK) | [imx6](https://github.com/f-secure-foundry/tamago/tree/master/soc/imx6)       | [mx6ullevk](https://github.com/f-secure-foundry/tamago/tree/master/board/nxp/mx6ullevk)                |

Implementation status
=====================

- [x] PL0/PL1 separation
- [ ] PL0 virtual address space
- [x] PL0/PL1 base syscall API
- [x] PL0/PL1 user net/rpc API
- [x] Secure World execution
- [x] Normal World execution
- [x] Normal World isolation
- [ ] Secure/Normal World TEE Client API

Authors
=======

Andrea Barisani  
andrea.barisani@f-secure.com | andrea@inversepath.com  

Andrej Rosano  
andrej.rosano@f-secure.com | andrej@inversepath.com  

License
=======

Copyright (c) F-Secure Corporation

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation under version 3 of the License.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU General Public License for more details.

See accompanying LICENSE file for full details.
