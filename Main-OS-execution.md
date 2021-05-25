The execution of a main "rich" operating system, which co-exists with the Trusted OS and Applet covered earlier, happens in the "normal"
domain of the secure isolation technology.

In ARM TrustZone the regular OS (or its bootloader) is launched in NonSecure World, also known as Normal World.

To do so we load the executable just like we did for the Trusted Applet:

```go
os, err := monitor.Load(osELF, nonSecureStart, nonSecureSize, false)
```

> :warning: this step does not necessarily need to be performed by the Trusted OS, a first level bootloader could also load the Trusted OS
> and main OS while booting, without requiring the Trusted OS to do so.
>
> Alternatively a bootloader executable could replace the main OS in the example.

The `nonSecureStart` and `nonSecureSize` variables must be set with the physical memory start address and size that we want to assign to the main OS, the GoTEE example defines the memory layout [here](https://github.com/f-secure-foundry/GoTEE/blob/master/examples/mem.go).

The boolean argument requests non-secure execution (TrustZone Normal World), this will automatically assign the following
attributes in the resulting execution context:

```go
os.NonSecure = true
os.SPSR = monitor.SystemMode
```

Additionally we must grant, or deny, access to hardware peripherals according to our security goals. The GoTEE [example](https://github.com/f-secure-foundry/GoTEE/tree/master/examples) grants access to ARM CPU co-processors CP10 and CP11, as they are typically
required, through the [Non-Secure Access Control Register](https://developer.arm.com/documentation/ddi0438/d/System-Control/Register-descriptions/Non-Secure-Access-Control-Register?lang=en):

```go
// grant access to CP10 and CP11
monitor.NonSecureAccess(1<<11 | 1<<10)
```

While co-processor access can be changed through ARM standard registers, the peripheral access control is SoC specific and therefore
will change depending on the specific SoC IPs involved.

On the NXP i.MX6 series peripheral access is mediated by the Central Security Unity (CSU), the TamaGo [csu](https://github.com/f-secure-foundry/tamago/blob/master/soc/imx6/csu/csl.go) package provides an API for its re-configuration. By default the CSU sets Secure World
exclusive access to all peripherals, the example code opens it up as follows:

```go
// grant NonSecure access to all peripherals
for i := 0; i < 39; i++ {
	csu.SetSecurityLevel(i, csu.SEC_LEVEL_0, csu.SEC_LEVEL_0)
	csu.LockSecurityLevel(i)
}
```

> :warning: valid TrustZone uses almost certainly require locking down some peripherals (TODO: lockdown example)

Finally we need to protect Secure World exclusive memory from any access from Normal World, the NXP i.MX6 features ARM [TZASC](http://www.droid-developers.org/images/7/78/Trustzone_pl380.pdf), the TamaGo [tzasc](https://github.com/f-secure-foundry/tamago/blob/master/soc/imx6/tzasc/tzasc.go) package provides an API for its re-configuration. By default the TZASC sets Secure World exclusive access to the entire memory (region 0), the example code allows Normal World access to the memory region assigned to its execution context:

```go
tzasc.EnableRegion(1, NonSecureStart, NonSecureSize, (1 << tzasc.SP_NW_RD) | (1 << tzasc.SP_NW_WR))
```

Once the NonSecure execution context is set, we can launch it:

```go
os.Run()
```

The main OS can now yield control back to the Trusted OS with a secure monitor call exception (SMC):

```go
syscall.Monitor()
```

Example:

```
00:00:00 PL1 loaded kernel addr:0x84000000 size:3785829 entry:0x8406c6c4
00:00:00 PL1 starting mode:SYS ns:true  sp:0x00000000 pc:0x8406c6c4
00:00:00 PL1 tamago/arm (go1.16.4) • system/supervisor (NonSecure World)
00:00:00        r0:00000000   r1:848220c0   r2:00000001   r3:00000000
00:00:00        r1:848220c0   r2:00000001   r3:00000000   r4:00000000
00:00:00        r5:00000000   r6:00000000   r7:00000000   r8:00000007
00:00:00        r9:0000004b  r10:848000e0  r11:802bd9f0  r12:00000000
00:00:00        sp:8484ff84   lr:8414b10c   pc:841471b4 spsr:600000df
00:00:00 PL1 stopped mode:SYS ns:true sp:0x8484ff84 lr:0x8414b10c pc:0x841471b4 err:exception mode MON
```

# Next

➞ TODO: TEE Client API
