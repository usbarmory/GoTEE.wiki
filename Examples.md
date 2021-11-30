# Examples

## TamaGo unikernel as Main OS

The [GoTEE example](https://github.com/f-secure-foundry/GoTEE-example),
when launched on real hardware such as the [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki),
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

00:00:00 PL1 tamago/arm (go1.17.1) • TEE system/monitor (Secure World)
00:00:00 PL1 loaded applet addr:0x94000000 size:4093296 entry:0x9406e3a4
00:00:00 PL1 loaded kernel addr:0x80000000 size:3767953 entry:0x8006ce14
00:00:00 PL1 waiting for applet and kernel
00:00:00 PL1 starting mode:SYS ns:true sp:0x00000000 pc:0x8006ce14
00:00:00 PL1 starting mode:USR ns:false sp:0x96000000 pc:0x9406e3a4
00:00:00 PL1 tamago/arm (go1.17.1) • system/supervisor (Normal World)
00:00:00 PL1 in Normal World is about to perform DCP key derivation
00:00:00 PL1 in Normal World successfully used DCP (e777b98dd28a4071a0c94821b7a1a4d1)
00:00:00 PL1 in Normal World is about to yield back
00:00:00    r0:00000000  r1:814223f0  r2:00000001  r3:00000000
00:00:00    r4:00000000  r5:00000000  r6:00000000  r7:00000000
00:00:00    r8:00000007  r9:00000034 r10:814000f0 r11:802915a9 cpsr:600c01d6 (MON)
00:00:00   r12:00000000  sp:81441f54  lr:8014bad8  pc:80147ae8 spsr:600c00df (SYS)
00:00:00 PL1 stopped mode:SYS ns:true sp:0x81441f54 lr:0x8014bad8 pc:0x80147ae8 err:exit
00:00:00 PL0 tamago/arm (go1.17.1) • TEE user applet (Secure World)
00:00:00 PL0 obtained 16 random bytes from PL1: 714f378a9733a1a99dcd7faab2fd6936
00:00:00 PL0 requests echo via RPC: hello
00:00:00 PL0 received echo via RPC: hello
...
00:00:05 PL0 is about to read PL1 Secure World memory at 0x90010000
00:00:05    r0:90010000  r1:948220c0  r2:90010000  r3:00000000
00:00:05    r4:00000000  r5:00000000  r6:00000000  r7:00000000
00:00:05    r8:00000007  r9:00000044 r10:948000f0 r11:942cba81 cpsr:600c01d7 (ABT)
00:00:05   r12:00000000  sp:9484ff04  lr:94168868  pc:9401132c spsr:600c00d0 (USR)
00:00:05 PL1 stopped mode:USR ns:false sp:0x9484ff04 lr:0x94168868 pc:0x9401132c err:ABT
00:00:05 PL1 loaded kernel addr:0x80000000 size:3767953 entry:0x8006ce14
00:00:05 PL1 re-launching kernel with TrustZone restrictions
00:00:05 PL1 starting mode:SYS ns:true sp:0x00000000 pc:0x8006ce14
00:00:05 PL1 tamago/arm (go1.17.1) • system/supervisor (Normal World)
00:00:05 PL1 in Normal World is about to perform DCP key derivation
00:00:05    r0:02280000  r1:814403a0  r2:00000001  r3:00000000
00:00:05    r4:00000000  r5:00000000  r6:00000000  r7:00000000
00:00:05    r8:00000007  r9:00000044 r10:814000f0 r11:802915a9 cpsr:200c01d6 (MON)
00:00:05   r12:00000000  sp:81441f38  lr:80147b14  pc:8001132c spsr:200c00df (SYS)
00:00:05 PL1 stopped mode:SYS ns:true sp:0x81441f38 lr:0x80147b14 pc:0x8001132c err:DATA_ABORT
00:00:05 PL1 in Secure World is about to perform DCP key derivation
00:00:05 PL1 in Secure World World successfully used DCP (e777b98dd28a4071a0c94821b7a1a4d1)
00:00:05 PL1 says goodbye
```

## Linux as Main OS

The [GoTEE example](https://github.com/f-secure-foundry/GoTEE-example) also allows execution of
the [USB armory Debian base image](https://github.com/f-secure-foundry/usbarmory-debian-base_image)
Linux kernel as Main OS in NonSecure World, also only when launched on the [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki)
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
[debug accessory](https://github.com/f-secure-foundry/usbarmory/tree/master/hardware/mark-two-debug-accessory),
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
activity can be seen in its [log](https://github.com/f-secure-foundry/GoTEE/blob/master/monitor/handler.go#L71)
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
