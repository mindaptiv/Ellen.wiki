# Methods
## Ellen.cpp
* [Producers](https://github.com/mindaptiv/Ellen/wiki/Methods#producers)
* [Builders](https://github.com/mindaptiv/Ellen/wiki/Methods#builders)
* [Linking](https://github.com/mindaptiv/Ellen/wiki/Methods#linking)

### Producers
Producer functions make calls to functions from other headers (typically libc, libstd++, dlfcn.h, etc.) to get relevant system, user and hardware information.  After retrieving this information, these functions format and store the data in a given [cylonStruct](https://github.com/mindaptiv/Ellen/wiki/structures).
* **void produceUserProfile(struct cylonStruct& tf)**
 * This function sets the pictureLocation field to a default value since this field is not used for the Linux side of the [Final Five Project](https://github.com/mindaptiv/Ellen/wiki/about).  It then retrieves the uid and passwd using traditional getters.  If the passwd struct is not null, the username is extracted and stored in the username field of the given cylonStruct.  A string is then created using the username field and a constant AVATAR_PATH value (the traditional path to a user's profile icon image in most Linux distros).  This path is then passed into an ifstream object, if the file is found to exist, the picturePath is set to the value of the string that was tested, and the pictureType field is set to the constant value of AVATAR_TYPE (which by default is ".png" but can be modified for your system if it stores user profile images as, say, ".jpg" instead).  If the file does not exist, the picturePath & pictureType fields are set to default values.  Finally, the ifstream object is closed.
In instances where the passwd struct is found to be NULL, the username, picturePath and pictureType fields are all set to default values.

* **void produceDateTimeZone(struct cylonStruct& et)**
 * This function creates a new time_t object using the std::time() call.  The value is then converted to a tm pointer via the localtime() method.  The milliseconds field of the given cylonStruct is set to a default value for the Linux version of the Final Five project as it is unavailable as its own field in the time header used in the [LSB](https://en.wikipedia.org/wiki/Linux_Standard_Base).  The seconds, minutes, day, date, month, year, dst, timeZoneName, and timeZone fields are all then either copied directly or slightly modified from the fields in the tm pointer and stored in the given cylonStruct.  To match the mapping used by other Final Five Project libraries, the month is incremented by 1 and the year is incremented by 1900.

* **void produceDeviceName(struct cylonStruct& et)**
 * This function makes a call to gethostname(), and if the result is found to be non-zero, just sets the given cylonStruct's deviceName field to a default value and returns early.  Otherwise, the char buffer used in the gethostname() call is converted to a string and stored in the deviceName field of the cylonStruct.

* **void produceProcessorInfo(struct cylonStruct& et)**
 * This function sets the processorCount field equal to that of the result of sysconf(_SC_NPROCESSORS_ONLN).  A FILE pointer is then opened on the "/proc/cpuinfo" object and read into a buffer before being closed.  If the result of the fread() call is 0 or greater than the size of the buffer itself, a default value is used for the given cylonStruct's hertz, processorLevel and architecture fields.  Otherwise, the buffer is null terminated and a char pointer is used with string stream to search the buffer for specific lines in the buffer that contain the values we wish to extract from the buffer and store in the given cylonStruct.  If the char* turns out to be null, a default value is used for the associated field.  Otherwise, sscanf() is called and the appropriate value is extracted from the correct line and stored in the related field of the cylonStruct.  For the hertz field, since cpuinfo stores clock speed in MHz, the value is first converted to Hz to match the mapping used by the Final Five Project.  To retrieve the architecture field, an utsname struct is populated using the uname() call.  If the result of this call is non-zero, a default value is used.  Otherwise, the machine field of the utsname struct is copied into the architecture field of the given cylonStruct.  

* **void produceMemoryInfo(struct cylonStruct& et)**
 * This function populates a sysinfo struct with the sysinfo() call.  The memoryBytes and bytesAvails fields are then copied from the totalram and freeram fields respectively.  The threshold field of the given cylonStruct is set to the totalram field multiplied by the lowMemory float established at the start of the method.  pageSize and allocationGranularity, being the same concept in Linux-based systems, are both set equal to the result of sysconf(_SC_PAGESIZE).  The minAppAddress and maxAppAddress fields are unused in the Linux version of the Final Five Project and are net to default values.  The lowMemory field of the given cylonStruct is calculated based on the ratio of freeram/totalram in relation to the lowMemory float established at the start of the method.  The osArchitecture field of the given cylonStruct are set equal to the value of __WORDSIZE if it is a multiple of two, otherwise it is set to a default value.

* **void produceDeviceInformation(struct cylonStruct& et)**
 * Currently unused.

* **void produceLog(struct cylonStruct& et)**
 * Prints out a quick log containing the cylonStruct's location in memory, as well as the values of all other fields (excluding lists related to devices).

### Builders
Builder functions are similar to constructors.  They call various producers to create an object, and then return the fully formed structure for consumption by another method.
* **struct cylonStruct buildEllen()**
 * This function acts similar to a constructor for a cylonStruct.  The struct is initialized and then filled by many of the above [producer methods](https://github.com/mindaptiv/Ellen/wiki/Methods#producers), finally returning the new cylonStruct.

* **struct deviceStruct buildDevice()**
 * Currently unused.

### Linking
Linking functions are used for dynamically loading in libraries that may or may not be available on a given version of Linux.  
* **void fillTable()**
 * This function fills the dynLib structure array "allLibs" with information on a given library at a set index.  Currently, an example of how this should be done for future libraries is in place for libc, which should be available on all Linux machines with the LSB installed.

* **void openLibs()**
 * This function attempts to open a library file via the dlopen() call, counting down in version number until the latest version installed is located.  If the dlopen() call is successful, the address for the library is stored in the proper location in allLibs, and the functions array of that lib's index in allLibs is populated utilizing a for loop that runs of the library's functionCount field and the dlsym() method.

* **void closeLibs()**
 * This function runs over the entirety of the allLibs structure and attempts to close the library using dlclose().  If the operation fails, an error message prints.