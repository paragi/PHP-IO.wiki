'''Number = io_read(Number $file_descriptor,Number $bytes_to_read [, char $end_char]</nowiki>)'''

Reads from an open file or device, up to $bytes_to_read chars from the device. If $end_char is specified, reading is immediately stopped, when a character matching $end_char is read from the device.

Whether read will wait indefinitely for input (Blocking mode) time out or return immediately (non blocking mode) is determined with io_ioctl or other settings.

== Parameters ==
* $file_descriptor: an OS global file descriptor returned by the io_open function.
* $bytes_to_read: The maximum number of bytes to read from the device.
* $end_char: Specify a character to act as End Of Transmission (EOT) (Only the first character of the string i used)

== Return value ==
Returns the string read or an empty string if none.

== Example: ==

    $file_descriptor = io_open("/dev/ttyUSB0","d");
    if($file_descriptor >= 0){
        $data_received = io_read($file_descriptor,27,"\n");
        echo "Data received: $data_received";
        io_close($file_descriptor);
    }