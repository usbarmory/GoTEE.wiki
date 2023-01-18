# Examples

## TamaGo unikernel as Main OS

The [GoTEE example](https://github.com/usbarmory/GoTEE-example),
when launched on real hardware such as the [USB armory Mk II](https://github.com/usbarmory/usbarmory/wiki),
allows to test the restrictions shown in this tutorial and demonstrates NonSecure
operation, also using a TamaGo unikernel as Main OS, before and after TrustZone
restrictions are in effect.

The sequence of events triggered by the `gotee` command through the example SSH
console is as follows:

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
> gotee

00:00:00 SM loaded applet addr:0x9c000000 entry:0x9c072820 size:4942277
00:00:00 SM loaded kernel addr:0x80000000 entry:0x800710ec size:4616813
00:00:00 SM waiting for applet and kernel
00:00:00 SM starting mode:SYS sp:0x00000000 pc:0x800710ec ns:true
00:00:00 SM starting mode:USR sp:0x9e000000 pc:0x9c072820 ns:false
00:00:00 tamago/arm (go1.19.4) • system/supervisor (Non-secure)
00:00:00 supervisor is about to perform DCP key derivation
00:00:00 supervisor successfully used DCP (aaf81241bc59b59a2652cc1f7a55a181)
00:00:00 supervisor is about to yield back
00:00:00    r0:00000000  r1:814263f0  r2:00000001  r3:00000000
00:00:00    r4:00000000  r5:00000000  r6:00000000  r7:8146bf14
00:00:00    r8:00000007  r9:0000002b r10:814060f0 r11:80309d89 cpsr:600001d6 (MON)
00:00:00   r12:00000073  sp:8146bf54  lr:801959c8  pc:80195aa8 spsr:600001df (SYS)
00:00:00 SM stopped mode:SYS sp:0x8146bf54 lr:0x801959c8 pc:0x80195aa8 ns:true err:exit
00:00:00 tamago/arm (go1.19.4) • TEE user applet
00:00:00 applet obtained 16 random bytes from monitor: cbf4d3c519492024336e85dda0e96bd5
00:00:00 applet requests echo via RPC: hello
00:00:00 applet received echo via RPC: hello
...
00:00:05 applet is about to read secure memory at 0x98010000
00:00:06    r0:98010000  r1:9c8240c0  r2:98010000  r3:00000000
00:00:06    r4:00000000  r5:00000000  r6:00000000  r7:9c86bec8
00:00:06    r8:00000007  r9:0000003d r10:9c8020f0 r11:9c342f71 cpsr:600001d7 (ABT)
00:00:06   r12:00000061  sp:9c86bf08  lr:9c1b1e24  pc:9c011330 spsr:600001d0 (USR)
00:00:06 SM stopped mode:USR sp:0x9c86bf08 lr:0x9c1b1e24 pc:0x9c011330 ns:false err:ABT
00:00:06 SM re-launching kernel with TrustZone restrictions
00:00:06 SM loaded kernel addr:0x80000000 entry:0x800710ec size:4616813
00:00:06 SM starting mode:SYS sp:0x00000000 pc:0x800710ec ns:true
00:00:06 tamago/arm (go1.19.4) • system/supervisor (Non-secure)
00:00:06 supervisor is about to perform DCP key derivation
00:00:06 SM trapped Non-secure data abort pc:0x80011328
00:00:06 supervisor failed to use DCP (co-processor is not initialized)
00:00:06 supervisor is about to yield back
00:00:06    r0:00000000  r1:814263f0  r2:00000001  r3:00000000
00:00:06    r4:00000000  r5:00000000  r6:00000000  r7:8146bf14
00:00:06    r8:00000007  r9:0000002b r10:814060f0 r11:80309d89 cpsr:600001d6 (MON)
00:00:06   r12:00000073  sp:8146bf54  lr:801959c8  pc:80195aa8 spsr:600001df (SYS)
00:00:06 SM stopped mode:SYS sp:0x8146bf54 lr:0x801959c8 pc:0x80195aa8 ns:true err:exit
00:00:06 SM in Secure World is about to perform DCP key derivation
00:00:06 SM in Secure World successfully used DCP (aaf81241bc59b59a2652cc1f7a55a181)
```

## Linux as Main OS

The [GoTEE example](https://github.com/usbarmory/GoTEE-example) also allows execution of
the [USB armory Debian base image](https://github.com/usbarmory/usbarmory-debian-base_image)
Linux kernel as Main OS in NonSecure World, also only when launched on the [USB armory Mk II](https://github.com/usbarmory/usbarmory/wiki)
and through the `linux` command.

> :warning: only USB armory Debian base image releases >= 20211129 are
> supported for NonSecure World operation.

Example (Debian image on external microSD card):

```
> linux uSD
armory-boot: loading configuration at /boot/armory-boot-nonsecure.conf
```

Example (Debian image on internal eMMC flash):

```
> linux eMMC
armory-boot: loading configuration at /boot/armory-boot-nonsecure.conf
```

This spawns Linux in NonSecure World, yielding USB access back to it. For this reason the GoTEE output
remains visible only on the USB armory serial console, accessible through the
[debug accessory](https://github.com/usbarmory/usbarmory/tree/master/hardware/mark-two-debug-accessory),
which remains shared with Linux.

It is possible to yield back to the GoTEE monitor, which keeps running in Secure World, by re-loading the `optee` kernel
module:

```
root@usbarmory:~# modprobe -r optee
root@usbarmory:~# modprobe optee
optee: probing for conduit method.
00:01:04 TODO: Secure <> NonSecure API
optee: api uid mismatch
optee: probe of firmware:optee failed with error -22
```

To probe the OP-TEE API version the module issues an SMC call, the GoTEE monitor
activity can be seen in its [log](https://github.com/usbarmory/GoTEE/blob/master/monitor/handler.go#L57)
issued from Secure World.

Using [devmem2](https://raw.githubusercontent.com/hackndev/tools/master/devmem2.c)
TrustZone restrictions for Secure World memory (from `0x98000000` to `0xa0000000`) can be verified:

```
# devmem2 0x98000000
/dev/mem opened.00:04:56    r0:00000000  r1:00000000  r2:b6f08000  r3:b6f08000
00:04:56    r4:00431000  r5:00000000  r6:00000000  r7:beac1cc0
00:04:56    r8:00000000  r9:00000000 r10:00431000 r11:00000000 cpsr:600701d6 (MON)
00:04:56   r12:00431014  sp:beac1cb8  lr:b6e2e47f  pc:004208e4 spsr:60070030 (USR)
00:04:56 PL1 stopped mode:SVC ns:true sp:0xbeac1cb8 lr:0xb6e2e47f pc:0x004208e4 err:DATA_ABORT
```
