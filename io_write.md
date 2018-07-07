'''Bolean = io_write(Number $file_descriptor, String $data)'''

Write a string of chars to an open device or file.
The io_write function will try to write all data to the device and will return when data is delivered to the driver.

== Parameters ==
* $file_descriptor: an OS global file descriptor returned by the io_open function.
* $data: a string containing data in char format (0 - 255) 

== Return value ==
Returns the number of bytes written.

== Example: ==

    $file_descriptor = io_open("/dev/ttyUSB0","d");
    if($file_descriptor >= 0){
       $bytes_written = io_write($file_descriptor,"some data\n");
       io_close($file_descriptor);
    }