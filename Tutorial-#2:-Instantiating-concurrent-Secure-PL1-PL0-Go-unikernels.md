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

We can now "run" the applet context to schedule its execution:

```
ta.Run()
```

This will yield CPU time to the applet until one of the following conditions arises:

  * the applet triggers an error exception (e.g. invalid memory access)
  * the applet triggers a supervisor exception (e.g. system call)

When either of these conditions apply the Trusted OS Go runtime will get the chance to:

  1. schedule goroutines using [runtime.Gosched()](https://golang.org/pkg/runtime/#Gosched)
  2. serve GoTEE system calls using package [syscall](https://github.com/f-secure-foundry/GoTEE/tree/master/syscall)
  3. handle exceptions using TamaGo [arm](https://pkg.go.dev/github.com/f-secure-foundry/tamago/arm) package handlers

The `Run()` function takes care of all of this automatically, as it will exit only if the `Exit()` GoTEE system call is
invoked by the applet.

The GoTEE default system call handler can be overridden by setting `ta.Handler` with a custom function, the TamaGo default
exception handler can be overridden using the [arm.SetVectorTable](https://pkg.go.dev/github.com/f-secure-foundry/tamago/arm#SetVectorTable) function.

This API gives flexibility to the Trusted OS implementor to implement the desired supervision for the trusted applet.

# Next

➞ [System Calls](https://github.com/f-secure-foundry/GoTEE/wiki/Tutorial:-System-Calls)
