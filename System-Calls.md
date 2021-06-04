# GoTEE system calls

To provide a meaningful interface between the Trusted Applet (PL0 - user mode)
and the Trusted OS (PL1 - system mode), [system calls](https://en.wikipedia.org/wiki/System_call)
must be implemented.

A system call API defines a convention between the two execution contexts to
pass requests, responses and related data using shared memory and/or registers.

On ARM, system calls are issued through a [supervisor call](https://developer.arm.com/documentation/dui0471/m/handling-processor-exceptions/supervisor-calls),
a dedicated exception to request privileged operations.

The GoTEE API implements system calls in the [syscall](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/syscall)
package with two types of operations:

  * basic Go runtime functions needed for bare metal execution (see [TamaGo internals](https://github.com/f-secure-foundry/tamago/wiki/Internals#go-runtime-changes))
  * a generic JSON-RPC interface for arbitrary Trusted OS <> Trusted Applet communication

It is important to emphasize that any freestanding user mode executable can
implement this system call API, as it is *not* exclusive to TamaGo unikernels.

# Example: Print()

The [Print](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/syscall#Print)
syscall allows user mode to print a string to standard output.

This is necessary as user mode does not typically have direct access to mapped
peripherals such as the serial console, therefore this is a privileged
operation.

The function is [implemented](https://github.com/f-secure-foundry/GoTEE/blob/master/syscall/syscall.s)
as follows:

```go
// func Print(c byte)
TEXT ·Print(SB),$0-1
	MOVW	$const_SYS_WRITE, R0
	MOVB	c+0(FP), R1

	SWI	$0

	RET
```

The system call constant is placed in register r0 while the single byte
character to be printed is placed in r1, after this is done the supervisor call
(`SWI`) is issued.

The Trusted OS can then inspect the registers and take action as done [here](https://github.com/f-secure-foundry/GoTEE/blob/master/monitor/handler.go):

```go
	switch num := ctx.R0; num {
...
	case syscall.SYS_WRITE:
		imx6.UART2.Tx(byte(ctx.R1))
```

In TamaGo unikernels the `printk` function must be defined to allow any write
to standard output, therefore a user mode TamaGo unikernel simply needs to map
the [Print](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/syscall#Print)
syscall to the `printk` function to have all Go `fmt.Print`,
`log.Print` and similar functions working as expected.

The [applet](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/applet)
package does this automatically [here](https://github.com/f-secure-foundry/GoTEE/blob/master/applet/applet.go):

```go
//go:linkname printk runtime.printk
func printk(c byte) {
	syscall.Print(c)
}
```

The same approach is used for getting random data or CPU ticks (e.g. timers),
all of this is automatically taken care of when importing the
[applet](https://github.com/f-secure-foundry/GoTEE/blob/master/applet/applet.go)
package.

# Example: RPC

To allow easy creation of arbitrary Trusted OS <> Trusted Applet interfaces
GoTEE simply uses the standard Go
[jsonrpc](https://golang.org/pkg/net/rpc/jsonrpc/) package, used over a
connection object that relays requests/responses over the [Write](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/syscall#Write)
and [Read](https://pkg.go.dev/github.com/f-secure-foundry/GoTEE/syscall#Read)
system calls rather than conventional TCP/IP networking.

The use of [jsonrpc](https://golang.org/pkg/net/rpc/jsonrpc), opposed to plain
[rpc](https://golang.org/pkg/net/rpc), is to make easier non-TamaGo Trusted
Applet integration (e.g. C, Rust) of the RPC API.

The choice of Go RPC interface allows convenient registration of Trusted OS
methods for Trusted Applet use, as the conventional
[rpc](https://golang.org/pkg/net/rpc) interface still applies.

As an example a structure and its methods such as the following:

```go
type Receiver struct{}

func (rcv *Receiver) Echo(in string, out *string) error {
	*out = in
	return nil
}
```

Can be simply registered for Trusted Applet use:

```go
ta.Server.Register(&Receiver{})
```

Which can then invoke it as follows:

```go
var res string
syscall.Call("Receiver.Echo", "hello", &res)
```

This sample run is taken from the GoTEE
[examples](https://github.com/f-secure-foundry/GoTEE/tree/master/examples) with
some additional debugging to show the JSON-RPC payloads:

```
PL0 requests echo via RPC: hello
PL1 JSON-RPC req: {"method":"Receiver.Echo","params":["hello"],"id":0}
PL1 JSON-RPC res: {"id":0,"result":"hello","error":null}
PL0 received echo via RPC: hello
```

# Next

➞ [Main OS execution](https://github.com/f-secure-foundry/GoTEE/wiki/Main-OS-execution)
