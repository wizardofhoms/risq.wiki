
| TOOL          | FEATURES                                                        |
| ------------- | --------------------------------------------------------------- |
| qvm-pass      | Program used transmit pass requests to the vault qube           |
| risq          | The CLI used to interact with the vault                         |


## qvm-pass

The [qubes-pass](https://github.com/Rudd-O/qubes-pass) program consists in a client program (in the AppVM) and a set of
Qubes policies (in dom0 and in the vault) allowing a client VM to query a password-store
into a vault VM.

Note that this software is in itself not essential, just like `risq`, as you could reproduce its most
important functionality by copy-pasting a password from the vault VM (`Ctrl-C` + `Ctrl-Shift-C`),
and copying it into the client AppVM (`Ctrl-Shift-V` + `Ctrl-V`)

The interest of the `qvm-pass` program is that it can emulate more than just showing (`pass show`)
passwords, and it can also insert new ones, modify them, etc.

Lastly, note that the `risq` client differs from the [original version](https://github.com/19hundreds/risks-scripts) in a significant way:
it does **not** make use of the `spectre` password manager tool, because we should **never** have to
type any root/master password in the client AppVM, which is considered untrusted.
