#### Number = io_open(String $path, String $flags [,Number $mode])

io_open opens the device at $path and returns an operating system file descriptor, which is a low integer, referring to a file descriptor structure in the OS. 

## Parameters
- $path:  A valid path to a device pseudo file (or a real file) like /dev/tty2 in Unix and com2: in windows.
- $flags: a string of flags specifying the the conditions for the open request. First letter must be one of the following:
  * 'd' = device. Read and Write immediately. suitable for duplex communication with a serial device. Equal to the c flags O_RDWR | O_DSYNC
  * 'r' = read only. Equal to the c flag O_RDONLY
  * 'w' = write only. The file will be truncated to 0 length. Equal to the c flags O_WRONLY | O_CREAT | O_TRUNC  
  * 'a' = append. Equal to the c flags O_APPEND | O_CREAT 
  * 'x' = Create and open for writing only. Fail if exists. Equal to the c flags O_WRONLY | O_EXCL | O_CREAT 
  * 'c' = Write only. If not exist, it is created but not truncated.. Equal to the c flags O_WRONLY | O_CREAT 

  optionally followed by one or more modifiers:
  * '+' = read and write. Equal to the c flags ~O_RDONLY & ~O_WRONLY & ~O_APPEND | O_RDWR
  * 's' = write data synchronously eg. [io_write](https://github.com/paragi/PHP-IO/wiki/io_write) function does not return until data is passed to the hardware. Equal to the c flag O_DSYNC
  * 'n' = nonblocking read. Equal to the c flag O_NONBLOCK
  * 'e' = close on exit (when OS supports). Equal to the c flag O_CLOEXEC
- $mode: binary access rights flags, used for file creation. Usually represented in octal notation where each digit represents user, group, anybody. the values are 1 = execute, 2 = write, 4 = read.

## Return value
Returns a OS global file descriptor positive integer of a low value, or -1 on failure. (An exception is thrown)

## Example:

    $file_descriptor = io_open("/dev/ttyUSB0","d");
    if($file_descriptor >= 0){
        $serial_settings = io_set_serial($file_descriptor,"9600,n,8,1");
        $bytes_written = io_write($file_descriptor,"some data to transmit\n");
        if($bytes_written == 22){
            $data_received = io_read($file_descriptor,27,"\n");
            echo "Data received: $data_received";
        }
        io_close($file_descriptor);
    }



