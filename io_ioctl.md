'''Number = io_ioctl(Number $file_descriptor, Number $command, [,Mixed $Control_parameters]</nowiki>)'''

io_ioctl will send a predefined command to the device driver of the open file descriptor, and return a value of driver dependent type, containing the reply, if any.
This function gives access to operating system driver settings on a low level.

NB: Use of this function makes your code operating system dependent. When ever possible, use one of the well defined functions for driver control, like io_set_serial.

NB: The system ioctl function has no over all well defined behaviour. It's all up to the operating system driver, to respond to controls, in a specific manner.

== Parameters ==
* $file_descriptor: an OS global file descriptor returned by the io_open function.
* $command: an integer specifying the command and interpretation of the parameters. Only a selected number of commands are supported. Use io_ioctl_raw for full access.
* controle_parameters: driver dependent value(s) matching the drivers specification. If omitted, parameters at defaulted to zero or some such to the same effect.

== Return value ==
Returns a value or not. It can be an integer, char or even an array, depending on the command.


== Commands ==
This is a list of supported commands. The exact values an interpretations of parameters and returned values is described in the operating system documentation.

::{|
|Code
|Command
|Return
|-
|0x00005401
|TCGETS
|struct termios *
|-
|}

== Example: ==

    $file_descriptor = io_open("/dev/ttyUSB0","d");
    if($file_descriptor >= 0){
        $line_status = io_ioctl($file_descriptor,0x5415,0x166);
        io_close($file_descriptor);
    }