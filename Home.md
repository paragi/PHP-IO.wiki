# PHP-IO
PHP extension for direct access to operating system I/O drivers 

Features:
- Operate on file descriptors
- IOCTL access to driver control functions
- Easy serial port setup

PHP is fast becoming an important language in unexpected areas, primary do to the gentle learning curve and versatility. However it lacks access to lower level I/O functions, to be fully useful with embedded  programming and IOT. This package is an attempt to remedy that.

[Install]

# Functions:

## Basics:
- [io_open](https://github.com/paragi/PHP-IO/wiki/io_open): Open device or file with file descriptor
- [io_close](https://github.com/paragi/PHP-IO/wiki/io_close): Close file descriptor
- [io_read](https://github.com/paragi/PHP-IO/wiki/io_read): Read fromk device
- [io_write](https://github.com/paragi/PHP-IO/wiki/io_write): Write to device

## Serial:
- [io_set_serial](https://github.com/paragi/PHP-IO/wiki/io_set_serial): get/set subset of serial port settings: speed bit format, hard and soft flow control.

## Direct driver controle:
- [io_ioctl](https://github.com/paragi/PHP-IO/wiki/io_ioctl): Driver specific control function for common interfaces.
- [io_ioctl_raw](https://github.com/paragi/PHP-IO/wiki/io_ioctl_raw): Driver specific binary control function access. (Not in Safe_mode)

## Error handling
All functions throws errors, when an abnormal situation occurs, that prevent the function to complete.
The programmer is responsible for catching all error conditions.

Example with try/catch:

    try{
        $fd = io_open("/dev/ttyUSB0","19200,N,8,1");
        $written_bytes = io_write($fd,"Send status report");
        if( $written_bytes != 18 ) 
            throw( new ErrorException( "Failed to write message to device"));
        $status = io_read($fd,1024,"\x01");
    } catch (Exception $e){
        echo "Failed to write to device: ", $e->getMessage() ,"\n";
    }
    io_close($fd);
    echo "Device Status: $status\n";


### Example with exception handler:

    function exception_handler( $exception ){
        print "<div style='color:red;'>";
        print "Program failed with '" . get_class( $exception ) . "'</br>";
        print "Message: {$exception->getMessage()}<br>";
        print "File: {$exception->getFile()}<br>";
        print "Line: {$exception->getLine()}<br>";
        print "</div>";
        exit();
    }
    set_exception_handler( "exception_handler" );
    
    $fd = io_open("/dev/ttyUSB0","19200,N,8,1");
    $written_bytes = io_write($fd,"Send status report");
    if( $written_bytes != 18 ) 
        throw( new ErrorException( "Failed to write message to device"));
    $status = io_read($fd,1024,"\x01");
    io_close($fd);
    echo "Device Status: $status\n";


# Changes
* 0.7.2		Published on GitHub
		Name and function prefix changed to the shorter “io”
		Exceptions thrown on all failures
		Parameter interpretation strategy loosed towards best guess and reasonable defaults, rather than failing.
		

# Help
I appreciate contributions. Code should look good and compact, and be covered by a test case or example.
Please don't change the formatting style laid out, without a good reason. I know its not the most common standard, but its a rather efficient one with node.

Don't hesitate to submit an issue on github. But please provide a reproducible example.

Help is needed to:
- Create a windows compatible version of the library
- Create a better test environment
- Bring code and documentation up to version 1.0 level.