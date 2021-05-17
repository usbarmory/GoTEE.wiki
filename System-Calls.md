# GoTEE system calls

To provide a meaningful interface between the Trusted Applet (PL0 - user mode) and the Trusted OS (PL1 - system mode), [system calls](https://en.wikipedia.org/wiki/System_call) must be implemented.

In a nutshell a system call API defines a convention between the two execution contexts to pass requests, responses and related data
using shared memory and/or registers.

A system call is issued through a [supervisor call](https://developer.arm.com/documentation/dui0471/m/handling-processor-exceptions/supervisor-calls), a dedicated exception to request privileged operations.

The GoTEE project implements a system call API in its [syscall](https://github.com/f-secure-foundry/GoTEE/tree/master/syscall) package, the API implements two basic set of system calls:

  * basic syscalls to support the required user mode Go runtime functions, needed for bare metal execution (see [TamaGo internals](https://github.com/f-secure-foundry/tamago/wiki/Internals#go-runtime-changes))
  * a generic JSON-RPC interface, channeled through system calls, for arbitrary OS/applet communication

It is important to emphasize that any freestanding user mode executable can implement this system call API, which is *not* exclusive to TamaGo unikernels.

# Example: Print()

The `Print()` function allows the user mode executable to print a string to standard output. As user mode does not have direct access to
mapped peripherals such as the serial console, this is a privileged operation.

The function is [implemented](https://github.com/f-secure-foundry/GoTEE/blob/master/syscall/syscall.s) as follows:

```go
// func Print(c byte)
TEXT ·Print(SB),$0-1
	MOVW	$const_SYS_WRITE, R0
	MOVB	c+0(FP), R1

	SWI	$0

	RET
```

The system call constant is placed in register r0 while the single byte character to be printed is placed in r1, after this is done the
supervisor call (`SWI`) is issued.

The Trusted OS can then inspect the registers and take action as done [here](https://github.com/f-secure-foundry/GoTEE/blob/master/monitor/syscall.go):

```go
	switch num := ctx.R0; num {
...
	case syscall.SYS_WRITE:
		imx6.UART2.Tx(byte(ctx.R1))
```

In TamaGo unikernels the `printk` function must be defined to allow any write to stdout to be printed using hardware, therefore a user mode
TamaGo unikernel simply needs to map the `Print()` system call to the `printk` function to have all Go `fmt.Print`, `log.Print` and similar
functioning as expected.

The applet package does this automatically [here](https://github.com/f-secure-foundry/GoTEE/blob/master/applet/applet.go):

```go
//go:linkname printk runtime.printk
func printk(c byte) {
	syscall.Print(c)
}
```

The same approach is used for getting random data or CPU ticks (e.g. timers), all of this is automatically taken care of when importing
the [applet](https://github.com/f-secure-foundry/GoTEE/blob/master/applet/applet.go) package.

# Example: RPC

To allow easy creation of arbitrary Trusted OS <> Trusted Applet interfaces GoTEE simply uses the standard Go [jsonrpc](https://golang.org/pkg/net/rpc/jsonrpc/) package, used over a connection object that relays requests/responses over the `Write()` and `Read()` system calls rather than your conventional TCP/IP network.

The use of JSON-RPC, rather than `net/rpc`, is to make it easier for non-TamaGo user mode executable (e.g. C, Rust) to implement this API.

The choice of Go RPC interface is to allow easy registration of Trusted OS methods for Trusted Applet use, as the conventional [net/rpc](https://golang.org/pkg/net/rpc) interface applies

An example method:

```go
type Receiver struct{}

func (rcv *Receiver) Echo(in string, out *string) error {
	*out = in
	return nil
}
```

Its registration for Trusted Applet use:

```go
ta.Server.Register(&Receiver{})
```

Its invocation within the Trusted Applet:

```go
var res string
syscall.Call("Receiver.Echo", "hello", &res)
```

This is a sample run taken from the GoTEE [examples](https://github.com/f-secure-foundry/GoTEE/tree/master/examples) with
additional debugging to show the JSON-RPC payloads:

```go
PL0 requests echo via RPC: hello
PL1 JSON-RPC req: {"method":"Receiver.Echo","params":["hello"],"id":0}
PL1 JSON-RPC res: {"id":0,"result":"hello","error":null}
PL0 received echo via RPC: hello
```

# Next

➞ [Main OS execution](https://github.com/f-secure-foundry/GoTEE/wiki/Main-OS-execution)
