Welcome to the Ellen wiki!

# Index:
## Architecture:
* [Files](https://github.com/mindaptiv/Ellen/wiki/Files)
* [Whiteboard](https://github.com/mindaptiv/Ellen/wiki/Whiteboard)

## Documentation:
* [Methods](https://github.com/mindaptiv/Ellen/wiki/Methods)
* [Structures](https://github.com/mindaptiv/Ellen/wiki/Structures)

## Project:
* [About](https://github.com/mindaptiv/Ellen/wiki/About)
* [Releases](https://github.com/mindaptiv/Ellen/wiki/Releases)

# Goal:
Ellen is a library targeted for Linux distros sporting the [LSB](https://en.wikipedia.org/wiki/Linux_Standard_Base).  Ellen only makes use of traditional libc, libstd++, etc. calls, and uses dynamic linking for any other method not available in the standard base to help maximize compatibility with a wide range of distros.  The final version of this library will gather as much information as it can to create a portable profile for information about the user, hardware, and operating system.  This profile structure can be stored and exported or utilized by your application.  All data types are C++ based, so information can easily be passed between platforms.