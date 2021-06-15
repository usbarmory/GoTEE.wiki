The [previous tutorial](https://github.com/f-secure-foundry/GoTEE/wiki/Main-OS-execution)
covers load and execution of code in TrustZone NonSecure World without any
specific restrictions, accomplishing the bare minimum required for working (but
unsafe) NonSecure execution.

We now fully explore TrustZone protections to ensure isolation of the Secure
World execution context.

# Introduction

The ARM Security Extensions, which are marketed as TrustZone (TZ), represent a
technology aimed to replace the need for a separate dedicated security core.
The extensions allow separation of the execution environment between two
virtual processors, each implementing its own “world”.

The "Secure World" holds a secure execution context which is meant to performed
sensitive operations and handle data which is not meant to be ever seen by the
"Normal World" (or NonSecure World).

This domain separation is achieved by propagating the `NS` (NonSecure) bit
throughout the system at both CPU core level and peripheral level.

Example use cases for TrustZone include protected encryption/decryption
operations (to prevent main OS from ever seeing the key, such as in DRM uses).

The enforcement of TrustZone security happens fundamentally at two levels:

  * ARM core support: this represents a standardized layer, part of the
    ARM core architecture and identical to all cores sharing the same
    instruction set and featuring ARM security extensions.

  * Peripheral support: this is a vendor specific implementation which changes
    across vendors and even System-on-Chips (SoCs) of the same family.

# ARM core support

The GoTEE execution context, implemented by the
[monitor](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/monitor)
package, provides TrustZone configuration support for the CPU.

To [Load](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/monitor#Load)
a NonSecure execution context the `false` boolean argument must be set:

```go
os, err := monitor.Load(osELF, NonSecureStart, NonSecureSize, false)
```

When loading the execution context as NonSecure the processor state is
automatically assigned to system mode, additionally ARM debugging is disabled
and the related register block is configured as Secure to prevent NonSecure
World from re-enabling it.

If ARM co-processor access is required in NonSecure World, it can be allowed through the
[Non-Secure Access Control Register](https://developer.arm.com/documentation/ddi0438/d/System-Control/Register-descriptions/Non-Secure-Access-Control-Register?lang=en):

```go
// grant access to CP10 and CP11
imx6.CPU.NonSecureAccessControl(1<<11 | 1<<10)
```

This execution context, when executed with
[Run](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/monitor#ExecCtx.Run)
will start in NonSecure World.

The context will yield back to the Trusted OS in Secure World if one of the
following conditions arises:

  * the NonSecure triggers a monitor exception
  * a secure hardware interrupt is received (e.g. TrustZone aware timer)

# Peripheral support: NXP i.MX6 family

On the NXP i.MX6 series peripheral access is controlled by the following
components:

  * The Central Security Unit (CSU) allows to define restrictions to individual
    (or groups of) peripherals (e.g. can NonSecure access the USB controller?)
    as well defining the bus privilege level when memory access is made
    (e.g. is the USB controller seen as a Secure or NonSecure?).

> :warning: an inconsistent CSU configuration would allow protections bypass,
> for instance if the NonSecure World is allowed to access a peripheral which
> can originate Secure accesses then it would be able to execute DMA to Secure
> World memory. It is therefore vital to understand and configure the CSU
> correctly.

  * The [TrustZone Address Space Controller](http://www.droid-developers.org/images/7/78/Trustzone_pl380.pdf)
    (TZASC) monitors external memory accesses (e.g. DDR) and allows to protect
    Secure World memory from NonSecure accesses.

  * The internal RAM controller (OCRAM) is TrustZone aware and allows access
    configuration.

  * The TrustZone Watchdog (TZ WDOG) allows forced switching from NonSecure
    World to Secure World, to prevent Denial-of-Service scenarios.

## Central Security Unit (CSU)

The TamaGo [csu](https://pkg.go.dev/github.com/f-secure-foundry/tamago/soc/imx6/csu)
package provides support for CSU re-configuration.

A list of available peripherals is available in csu package
[constants](https://pkg.go.dev/github.com/f-secure-foundry/tamago/soc/imx6/csu#pkg-constants).

The Config Security Level (CSL) defines restrictions for accessing individual
(or groups of) peripherals (e.g. whether a peripheral can be accessed from
NonSecure World), it can be set with
[SetSecurityLevel](https://pkg.go.dev/github.com/f-secure-foundry/tamago/soc/imx6/csu#SetSecurityLevel)
for a specific peripheral identifier and slave index.

Typically a NonSecure CSL is granted to all available peripherals before
further restrictions are set:

```go
// grant NonSecure access to all peripherals
for i := csu.CSL_MIN; i <= csu.CSL_MAX; i++ {
	csu.SetSecurityLevel(i, 0, csu.SEC_LEVEL_0, false)
	csu.SetSecurityLevel(i, 1, csu.SEC_LEVEL_0, false)
}
```

The Security Access (SA) defines the peripheral access policy (e.g.  whether a
peripheral makes bus accesses as Secure or NonSecure), it can be set with
[SetAccess](https://pkg.go.dev/github.com/f-secure-foundry/tamago/soc/imx6/csu#SetAccess)
for a specific peripheral group.

Typically a NonSecure SA is granted to all available peripherals before further
allowances are set:

```go
// set all controllers to NonSecure
for i := csu.SA_MIN; i < csu.SA_MAX; i++ {
	csu.SetAccess(i, false, false)
}
```

We can now proceed to lock down peripherals based on our security goals, on the
NXP i.MX6 at minimum the following peripherals must be protected:

  * The ROM Controller (ROMCP) as it can be used to patch the internal ROM
    which might be used by Secure World or allow privileged DMA.

  * The TZASC (see next section) as it controls external memory protection and
    might be re-configured if it has not been locked down at first configuration.

As an additional example for the i.MX6ULZ we restrict GPIO4 as well as
[DCP](https://github.com/f-secure-foundry/mxs-dcp) access, to restrict LED use and
device-unique key derivation only within Secure World.

> :warning: restricting visual feedback, such as LEDs, to Secure World is a convenient way
> to ensure to the user that some action is taking place securely. An example application is
> secure input (e.g. PIN/passphrase) prompt by Secure World, to exclude any "phishing" by
> malicious NonSecure code.

To prevent NonSecure access to these peripherals we re-configure them with
security level 4 (exclusive Secure World R/W access):

```go
// restrict access to ROMCP
csu.SetSecurityLevel(13, 0, csu.SEC_LEVEL_4, false)

// restrict access to TZASC
csu.SetSecurityLevel(16, 1, csu.SEC_LEVEL_4, false)

// restrict access to LEDs (GPIO4, IOMUXC)
csu.SetSecurityLevel(2, 1, csu.SEC_LEVEL_4, false)
csu.SetSecurityLevel(6, 1, csu.SEC_LEVEL_4, false)

// restrict access to DCP
csu.SetSecurityLevel(34, 0, csu.SEC_LEVEL_4, false)
```

> :warning: note that, on the i.MX6, security level 4 is also required on the
> `IOMUXC_GPR` block to prevent re-enabling of ARM debugging, however this is
> automatically done by
> [Load](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/monitor#Load).

Finally we must set the SA for the DCP, as we want it to perform DMA of
input/output data buffers located in Secure World memory.

```go
// set DCP as Secure
csu.SetAccess(14, true, false)
```

## TZASC

The TamaGo [tzasc](https://pkg.go.dev/github.com/f-secure-foundry/tamago/soc/imx6/tzasc)
package provides support for TZASC re-configuration.

By default the TZASC sets Secure World exclusive access to the entire memory
(region 0), NonSecure World access must be allowed to the Main OS assigned memory
region:

```go
tzasc.EnableRegion(1, NonSecureStart, NonSecureSize, (1 << tzasc.SP_NW_RD) | (1 << tzasc.SP_NW_WR))
```

This TZASC re-configuration is automatically done by
[Load](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/monitor#Load) on all NonSecure execution contexts.

## OCRAM

The internal RAM controller (OCRAM) on the i.MX6 is TrustZone aware, by default
it allows both Secure and NonSecure access but it can be re-configured for
exclusive Secure World access.

In TamaGo the internal RAM is used only as default DMA area, rather than
re-configuring the OCRAM we can simply re-assign the DMA area to external
memory already protected by the TZASC.

The GoTEE example does so with this memory layout
[here](https://github.com/f-secure-foundry/GoTEE-example/blob/master/mem/const.go).

```go
 dma.Init(SecureDMAStart, SecureDMASize)
```

# Examples

The [GoTEE example](https://github.com/f-secure-foundry/GoTEE-example),
when launched on real hardware such as the [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki),
implement the restrictions shown in this tutorial and demonstrates NonSecure
operation before and after TrustZone restrictions are in effect.

The sequence of events is as follows:

  1. The Trusted OS (S) loads and launches the Trusted Applet (S) and Main OS
     (NS). The bare minimum set of permissions is configured to allow NonSecure
     World operation (e.g. insecure configuration).

  2. The Main OS (NS) attempts to use the DCP to derive a key, with success.

  3. The Main OS (NS) yields back to the Trusted OS (S) with a monitor call.

  4. The Trusted Applet (S) issues GoTEE system calls to obtain random numbers
     and perform an RPC call.

  5. The Trusted Applet (S) attempts to read privileged Trusted OS (S) memory,
     it fails and triggers a data abort exception

  6. The Trusted OS (S) re-launches the Main OS (NS) with TrustZone
     restrictions in place, including ones for the DCP.

  7. The Main OS (NS) attempts to use the DCP to derive a key, it fails and
     triggers a monitor exception.

  8. The Trusted OS (S) attempts to use the DCP to derive a key, with success.

Example:

```
00:00:00 PL1 tamago/arm (go1.16.4) • TEE system/monitor (Secure World)
00:00:00 PL1 loaded applet addr:0x82000000 size:3897203 entry:0x8206dab8
00:00:00 PL1 loaded kernel addr:0x84000000 size:3840614 entry:0x8406c6c4
00:00:00 PL1 waiting for applet and kernel
00:00:00 PL1 starting mode:USR ns:false sp:0x00000000 pc:0x8206dab8
00:00:00 PL1 starting mode:SYS ns:true sp:0x00000000 pc:0x8406c6c4
00:00:00 PL1 tamago/arm (go1.16.4) • system/supervisor (Normal World)
00:00:00 PL1 in Normal World is about to perform DCP key derivation
00:00:00 PL1 in Normal World successfully used DCP (e777b98dd28a4071a0c94821b7a1a4d1)
00:00:00 PL1 in Normal World is about to yield back
00:00:00 	r0:00000000   r1:848220c0   r2:00000001   r3:00000000
00:00:00 	r1:848220c0   r2:00000001   r3:00000000   r4:00000000
00:00:00 	r5:00000000   r6:00000000   r7:00000000   r8:00000007
00:00:00 	r9:00000034  r10:848000e0  r11:802c2a48  r12:00000000
00:00:00 	sp:8484ff50   lr:841503c0   pc:8414a86c spsr:600c00df
00:00:00 PL1 stopped mode:SYS ns:true sp:0x8484ff50 lr:0x841503c0 pc:0x8414a86c err:exception mode MON
00:00:00 PL0 tamago/arm (go1.16.4) • TEE user applet (Secure World)
00:00:00 PL0 obtained 16 random bytes from PL1: 3bb44c128a13c33f3000ec65022bd8e5
00:00:00 PL0 requests echo via RPC: hello
00:00:00 PL0 received echo via RPC: hello
...
00:00:05 PL0 is about to read PL1 Secure World memory at 0x80010000
00:00:05 	r0:80010000   r1:828220c0   r2:80010000   r3:00000000
00:00:05 	r1:828220c0   r2:80010000   r3:00000000   r4:00000000
00:00:05 	r5:00000000   r6:00000000   r7:00000000   r8:00000007
00:00:05 	r9:00000037  r10:828000e0  r11:802c2a48  r12:00000000
00:00:05 	sp:8284df1c   lr:8215965c   pc:82011374 spsr:600c00d0
00:00:05 PL1 stopped mode:USR ns:false sp:0x8284df1c lr:0x8215965c pc:0x82011374 err:exception mode ABT
00:00:05 PL1 loaded kernel addr:0x84000000 size:3840614 entry:0x8406c6c4
00:00:05 PL1 re-launching kernel with TrustZone restrictions
00:00:05 PL1 starting mode:SYS ns:true sp:0x00000000 pc:0x8406c6c4
00:00:05 PL1 tamago/arm (go1.16.4) • system/supervisor (Normal World)
00:00:05 PL1 in Normal World is about to perform DCP key derivation
00:00:05 	r0:02280000   r1:8484e3a0   r2:00000001   r3:00000000
00:00:05 	r1:8484e3a0   r2:00000001   r3:00000000   r4:00000000
00:00:05 	r5:00000000   r6:00000000   r7:00000000   r8:00000007
00:00:05 	r9:00000044  r10:848000e0  r11:802c2a48  r12:00000000
00:00:05 	sp:8484ff34   lr:8414a990   pc:84011374 spsr:200c00df
00:00:05 PL1 stopped mode:SYS ns:true sp:0x8484ff34 lr:0x8414a990 pc:0x84011374 err:exception mode MON
00:00:05 PL1 in Secure World is about to perform DCP key derivation
00:00:05 PL1 in Secure World World successfully used DCP (e777b98dd28a4071a0c94821b7a1a4d1)
00:00:05 PL1 says goodbye
```

# Next

➞ TODO: TEE Client API
