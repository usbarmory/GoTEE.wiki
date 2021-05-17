# Introduction

This tutorial demonstrates concurrent instantiation of
[TamaGo](https://github.com/f-secure-foundry/tamago) based unikernels in
privileged and unprivileged modes, interacting with each other through
monitor/supervisor mode and custom system calls

The same API is used by [GoTEE](https://github.com/f-secure-foundry/GoTEE) to implement a pure
Go Trusted Execution Environments (TEE), bringing Go memory safety,
convenience and capabilities to bare metal execution within TrustZone Secure
World or equivalent isolation technology.

# Privilege levels

The ARM architecture, like most CPU architectures, provides different privilege levels which allow
execution of code in an isolated context. This principle is what isolates your operating system kernel
(e.g. Linux) from let's say your browser.

If we look at the following diagram, on a typical Linux installation your operating system kernel would
run by default in Secure PL1 state, being responsible for drivers and exception handling, while all user
applications (e.g. daemons, shells, programs, etc.) would run in Secure PL0 state (user mode).

![diagram](https://documentation-service.arm.com/static/5fbd26f271eff94ef49c7037?token=)

Certain architectures provide an additional level of separation, which on modern ARM ones consists of the
separation between Non-secure and Secure states which is also known as [TrustZone](https://developer.arm.com/ip-products/security-ip/trustzone).

Such isolation technologies allow the creation of a parallel execution context, isolated from the "main" PL0/PL1
privilege levels, which can be isolated in terms of hardware peripheral access.

Typically a secure bare metal kernel would be instantiated in the secure context (e.g. Secure World in case of TrustZone)
handling sensitive key material and related cryptographic operations, while the regular "rich" OS would be instantiated
in the less privileged (e.g. NonSecure World) domain.

This isolation is not to be confused with virtualization, where resources are emulated, as both domains run on the actual
non-emulated hardware, but merely TrustZone aware peripherals controllers act as "hardware firewalls" assigning memory and I/O
exclusively, or shared, to each context depending on user configuration.

# TamaGo

The [TamaGo framework](https://github.com/f-secure-foundry/tamago) enables Go compiled programs to run under bare metal, without
the need for Operating System support, with pure Go drivers and boot up procedure.

This framework is ideally suited for unikernels running in the secure domain as it brings the memory safety, standard runtime and
crypto packages convenience, and overall simplicity to code that has been traditionally developed only in bare metal C (which
undermines the security goals of such sensitive kernels).

# Trusted Applets

Most TEE frameworks implement so called "trusted applets", running in bare metal user mode within the secure partition, to allow users
to execute their secure code under the TEE framework.

Some of the reasons behind the need for applets are:

  1. the desire to isolate multiple different applets and ensure that compromise of one would not leak the memory of the
     other (or the trusted OS);

  2. allowing an Open Source TEE framework to run closed applets deployed as binary blobs;

We believe that using a high level language such as Go mostly mitigates the concerns behind 1., as applets and Trusted OS can potentially
co-exist freely as imported libraries within the same execution context.

Regardless of this aspect, and skipping any philosophical debate on 2., we think it is a useful exercise to have a bare metal Go framework
that allows this architecture.

## Concurrent TamaGo PL0/Pl1 unikernels.

Let us see how two concurrent TamaGo unikernels can be scheduled in different privilege domains.

The [monitor](https://github.com/f-secure-foundry/GoTEE/tree/master/monitor) package provides privileged support for instantiating
bare metal Go in user mode, while the [applet](https://github.com/f-secure-foundry/GoTEE/tree/master/applet) package provides applet support.

We call the privileged unikernel the "Trusted OS", running in privileged modes (PL1) while the unprivileged (PL0) unikernel is known as
the "Trusted Applet", both running in TrustZone Secure World.

Let us assume that our Trusted OS has the Trusted Applet ELF binary, compiled with TamaGo of course, somewhere in memory, we can load it
as follows:

```
ta, err := monitor.Load(appletELF, appletStart, appletSize)
```

The `appletStart` and `appletSize` variables must be set with the physical memory start address and size that we want to assign to the applet, the GoTEE example defines the memory layout [here](https://github.com/f-secure-foundry/GoTEE/blob/master/examples/mem.go).

The returned `ta` is a [monitor.ExecCtx](https://github.com/f-secure-foundry/GoTEE/blob/master/monitor/exec.go) structure which holds
the entire execution context state.

We can invoke `ta.Print()` to see the initial applet state:

```
        r0:00000000   r1:00000000   r2:00000000   r3:00000000
        r1:00000000   r2:00000000   r3:00000000   r4:00000000
        r5:00000000   r6:00000000   r7:00000000   r8:00000000
        r9:00000000  r10:00000000  r11:00000000  r12:00000000
        sp:00000000   lr:00000000   pc:8206dab8 spsr:000001d0
```

As expected all user registers are not set at the beginning, while the program counter matches the entry point information found
within the ELF binary by `Load()`. The [Saved Program Status Register](https://developer.arm.com/documentation/ddi0406/b/System-Level-Architecture/The-System-Level-Programmers--Model/ARM-processor-modes-and-core-registers/Program-Status-Registers--PSRs-?lang=en) is
initialized which corresponds to user mode.

Using TamaGo [dma](https://pkg.go.dev/github.com/f-secure-foundry/tamago/dma) package the ELF is placed in physical memory between `appletStart` and `appletStart+appletSize` which is now reserved exclusively for this context and not directly mapped by the Trusted OS
Go runtime.

Using TamaGo arm package [ConfigureMMU](https://pkg.go.dev/github.com/f-secure-foundry/tamago/arm#CPU.ConfigureMMU) function the memory
is already flagged with PL0+PL1 privilege level, while the Trusted OS Go runtime remains PL1 only by default.


