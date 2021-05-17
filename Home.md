# Introduction

> :warning: this project is at PoC stage

This project demonstrates concurrent instantiation of
[TamaGo](https://github.com/f-secure-foundry/tamago) based unikernels in
privileged and unprivileged modes, interacting with each other through
monitor/supervisor mode and custom system calls

GoTEE aims to implement a [TamaGo](https://github.com/f-secure-foundry/tamago)
based Trusted Execution Environments (TEE), bringing Go memory safety,
convenience and capabilities to bare metal execution within TrustZone Secure
World or equivalent isolation technology.

# Examples

See the [examples](https://github.com/f-secure-foundry/GoTEE/tree/master/examples) directory and the [README](https://github.com/f-secure-foundry/GoTEE/blob/master/README.md) for compilation/execution instructions.

# GoTEE API

The package API documentation can be found on [pkg.go.dev](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE).

# Tutorial

> :warning: this tutorial is a work-in-progress

This tutorial introduces the API implemented by the [GoTEE](https://github.com/f-secure-foundry/GoTEE) project
which allows multiple execution domains under a trusted [TamaGo](https://github.com/f-secure-foundry/tamago) unikernel.

The tutorial reflects the [GoTEE examples](https://github.com/f-secure-foundry/GoTEE/tree/master/examples).

1. [Introduction](https://github.com/f-secure-foundry/GoTEE/wiki/Introduction)  
2. [Trusted OS and Applet execution](https://github.com/f-secure-foundry/GoTEE/wiki/Trusted-OS-and-Applet-execution)
3. [System Calls](https://github.com/f-secure-foundry/GoTEE/wiki/System-Calls)  
4. [Main OS execution](https://github.com/f-secure-foundry/GoTEE/wiki/Main-OS-execution)
5. TODO: TEE Client API
