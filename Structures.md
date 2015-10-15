##Ellen.h
* [Constants](https://github.com/mindaptiv/Ellen/wiki/Structures#constants)
* [typedefs](https://github.com/mindaptiv/Ellen/wiki/Structures#typedefs)
* [struct libFunc](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-libfunc)
* [struct dynLib](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-dynlib)
* [enum libraries](https://github.com/mindaptiv/Ellen/wiki/Structures#enum-libraries)
* [enum usbFunctions](https://github.com/mindaptiv/Ellen/wiki/Structures#enum-usbfunctions)
* [enum sdlFunctions](https://github.com/mindaptiv/Ellen/wiki/Structures#enum-sdlfunctions)

###Constants
* **static const float OLD_THUMB_MIN**
 * _Value for the minimum thumbstick value in SDL2_
* **static const float OLD_THUMB_MAX**
 * _Max possible value for a thumbstick in SDL2_
* **static const float OLD_THUMB_RANGE**
 * _Difference between two previous constants_
* **static const float NEW_THUMB_MIN**
 * _The minimum value for a thumbstick in a controllerStruct_
* **static const float NEW_THUMB_MAX**
 * _The max value for a thumbstick in a controllerStruct_
* **static const float NEW_THUMB_RANGE**
 * _The difference between the two previous constants_
* **static const float OLD_TRIGGER_MIN**
 * _The SDL2 min value for a trigger_
* **static const float OLD_TRIGGER_MAX**
 * _The SDL2 max value for a trigger_
* **static const float OLD_TRIGGER_RANGE**
 * _The difference between the two previous constants_
* **static const float NEW_TRIGGER_MIN**
 * _The min trigger value for a controllerStruct_
* **static const float NEW_TRIGGER_MAX**
 * _The max trigger value for a controllerStruct_
* **static const float NEW_TRIGGER_RANGE**
 * _The difference between the two previous constants_
* **static const std::string AVATAR_PATH**
 * _Path to user profile images in Ubuntu (tested in 14.04 and 15.04)_
* **static const std::string AVATAR_TYPE**
 * _".png" for filenames_
* **static const std::string ERROR_STRING**
 * _Default error value for strings_
* **static const std::string ERROR_INT**
 * _Default error value for integers_
* **static const int NUMBER_OF_VERSIONS_TO_LOOK_FORWARD**
 * _How many versions to check ahead of the currently assumed library's version number (for checking if a newer version of a dylib is installed and loading it instead)_
* **static const int LIBUSB_LATEST_VERSION**
 * _The latest known version of libusb (the last digit, so 0 in 1.2.0)_
* **static const char* LIBUSB_LIB_NAME**
 * _The name of the file to look up for dynamically opening_
* **static const char* LIBUSB_INIT**
* **static const char* LIBUSB_GET_DEVICE_LIST**
* **static const char* LIBUSB_GET_DEVICE_DESCRIPTOR**
* **static const char* LIBUSB_GET_ACTIVE_CONFIG_DESCRIPTOR**
* **static const char* LIBUSB_FREE_DEVICE_LIST**
* **static const char* LIBUSB_EXIT**
* **static const char* LIBUSB_GET_BUS_NUMBER**
 * _Names of various libusb symbols for dynamically loading_
* **static const int LIBSDL_LATEST_VERSION**
 * _Latest known version of libsdl (the last digit, so 0 in 1.2.0)_
* **static const char* LIBSDL_LIB_NAME**
 * _The name of the file to look up for dynamically loading libsdl_
* **static const char* SDL_NUMJOYSTICKS**
* **static const char* SDL_ISGAMECONTROLLER**
* **static const char* SDL_JOYSTICKOPEN**
* **static const char* SDL_GAMECONTROLLEROPEN**
* **static const char* SDL_GAMECONTROLLERNAME**
* **static const char* SDL_JOYSTICKINSTANCEID**
* **static const char* SDL_GAMECONTROLLERGETAXIS**
* **static const char* SDL_POLLEVENT**
* **static const char* SDL_GAMECONTROLLERNAMEFORINDEX**
* **static const char* SDL_JOYSTICKNAMEFORINDEX**
* **static const char* SDL_JOYSTICKGETAXIS**
* **static const char* SDL_SETHINT**
* **static const char* SDL_CREATEWINDOW**
* **static const char* SDL_INIT**
* **static const char* SDL_GL_SETATTRIBUTE**
* **static const char* SDL_SDL_JOYSTICKNAME**
* **static const char* SDL_GETNUMVIDEODISPLAYS**
* **static const char* SDL_GETDISPLAYNAME**
* **static const char* SDL_GETDISPLAYBOUNDS**
* **static const char* SDL_GETCURRENTDISPLAYMODE**
 * _Symbol names for dynamically loading methods from libsdl_

###Typedefs
Type definitions used for dynamically loaded symbols
* typedef int (*libusb_init_t)(libusb_context** context)
* typedef void (*libusb_exit_t)(libusb_context* context)
* typedef ssize_t (*libusb_get_device_list_t)(libusb_context* context, libusb_device*** list)
* typedef void (*libusb_free_device_list_t)(libusb_device** list, int unref_devices)
* typedef int (*libusb_get_device_descriptor_t) (libusb_device* device, libusb_device_descriptor* descriptor)
* typedef uint8_t (*libusb_get_bus_number_t)(libusb_device* dev)
* typedef SDL_bool (*SDL_IsGameController_t)(int joystick_index)
* typedef int (*SDL_NumJoysticks_t)(void)
* typedef SDL_Joystick* (*SDL_JoystickOpen_t)(int device_index)
* typedef SDL_GameController* (*SDL_GameControllerOpen_t)(int joystick _index)
* typedef const char* (*SDL_GameControllerName_t)(SDL_GameController* gamecontroller)
* typedef SDL_JoystickID (*SDL_JoystickInstanceID_t)(SDL_GameController* gamecontroller, SDL_GameControllerAxis axis)
* typedef Sint16 (*SDL_GameControllerGetAxis_t)(SDL_GameController* gamecontroller, SDL_GameControllerAxis axis)
* typedef int (*SDL_PollEvent_t)(SDL_Event* event)
* typedef const char* (*SDL_GameControllerNameForIndex_t)(int joystick_index)
* typedef const char* (*SDL_JoystickNameForIndex_t)(int joystick_index)
* typedef Sint16 (*SDL_JoystickGetAixs_t)(SDL_Joystick* joystick, int axis)
* typedef SDL_bool (*SDL_SetHint_t)(const char* name, const char* value)
* typedef SDL_Window* (*SDL_CreateWindow_t)(const char* title, int x, int y, int w, int h, Uint32 flags)
* typedef int (*SDL_Init_t)(Uint32 flags);
* typedef int (*SDL_GL_SetAttribute_t)(SDL_GLattr attr, int value)
* typedef const char* (*SDL_JoystickName_t)(SDL_Joystick* joystick)
* typedef int (*SDL_GetNumVidoeDisplays_t)(void)
* typedef const char* (*SDL_GetDisplayName_t)(int displayIndex)
* typedef int (*SDL_GetDisplayBounds_t)(int displayIndex, SDL_Rect* rect)
* typedef int (*SDL_GetCurrentDisplayMode_t)(int displayIndex, SDL_DisplayMode* mode)


###struct libFunc
A structure for representing a function that has been dynamically loaded using the dlsym() method.

####Variables
* **const char* funcName**
 * _the name of the function_
* **void* funcAddr**
 * _the address to the address, used as the return value for a dlsym() call_

###struct dynLib
A structure for representing a library that is to be dynamically linked with using the dlopen() method.

####Variables
* **const char* libName**
 * _the name of the library_
* **void* libAddr**
 * _an address used for the return value of dlopen()_
* **int versionNumber**
 * _a value representing the latest version (found in research) of a given library, usually tied to a constant defined in the [Ellen header file](https://github.com/mindaptiv/ellen/wiki/files#ellenh)_
* **int funcCount**
 * _a value representing the number of functions that will need to be dynamically loaded via dlsym(), usually tied to a constant defined in the Ellen header file_
* **libFunc* functions**
 * _a pointer to an array of type libFunc to hold all of the functions loaded dynamically via dlsym(), usually filled in at the top of the [Ellen source file](https://github.com/mindaptiv/ellen/wiki/files#ellencpp)
* **bool opened**
 * _a boolean value denoting if the library associated with this dynLib struct was successfully opened_

###enum libraries
An enum for representing all of the libraries to be dynamically linked with using the dlopen() method.

####Values
* libsdl
* libusb
* libCount

###enum usbFunctions
An enum for representing the value of every function to be dynamically loaded from libusb for fast by-name lookup in the allLibs table in ellen.cpp

####Values
* libusb_init_e
* libusb_get_device_list_e
* libusb_get_device_descriptor_e
* libusb_get_active_config_descriptor_e
* libsub_free_device_list_e
* libusb_exit_e
* libusb_get_bus_number_e
* libusbCount

###enum sdlFunctions
An enum for representing the value of every function to be dynamically loaded from libsdl for fast by-name lookup in the allLibs tables in ellen.cpp

####Values
* SDL_NumJoysticks_e
* SDL_IsGameController_e
* SDL_JoystickOpen_e
* SDL_GameControllerOpen_e
* SDL_GameControllerName_e
* SDL_JoystickInstanceID_e
* SDL_GameControllerGetAxis_e
* SDL_PollEvent_e
* SDL_GameControllerNameForIndex_e
* SDL_JoystickNameForIndex_e
* SDL_JoystickGetAxis_e
* SDL_SetHint_e
* SDL_CreateWindow_e
* SDL_Init_e
* SDL_JoystickName_e
* SDL_GL_SetAttribute_e
* SDL_GetNumVideoDisplays_e
* SDL_GetDisplayName_e
* SDL_GetDisplayBounds_e
* SDL_GetCurrentDisplayMode_e
* libsdlCount

##Cylon.h
* [struct cylonStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-cylonstruct)
 * [Time](https://github.com/mindaptiv/Ellen/wiki/Structures#time)
 * [Date](https://github.com/mindaptiv/Ellen/wiki/Structures#date)
 * [Time Zone](https://github.com/mindaptiv/Ellen/wiki/Structures#time-zone)
 * [Processor](https://github.com/mindaptiv/Ellen/wiki/Structures#processor)
 * [Memory](https://github.com/mindaptiv/Ellen/wiki/Structures#memory)
 * [Account Picture](https://github.com/mindaptiv/Ellen/wiki/Structures#account-picture)
 * [Device Information](https://github.com/mindaptiv/Ellen/wiki/Structures#device-information)
 * [Error](https://github.com/mindaptiv/Ellen/wiki/Structures#error)
* [struct deviceStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-devicestruct)
 * [Type](https://github.com/mindaptiv/Ellen/wiki/Structures#type)
 * [Location](https://github.com/mindaptiv/Ellen/wiki/Structures#location)
 * [Names](https://github.com/mindaptiv/Ellen/wiki/Structures#names)
 * [Usability](https://github.com/mindaptiv/Ellen/wiki/Structures#usability)
* [struct displayStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-displaystruct)
 * [Resolution](https://github.com/mindaptiv/Ellen/wiki/Structures#resolution)
 * [Parent](https://github.com/mindaptiv/Ellen/wiki/Structures#parent)
 * [Rotation](https://github.com/mindaptiv/Ellen/wiki/Structures#rotation)
 * [3D](https://github.com/mindaptiv/Ellen/wiki/Structures#3d)
* [struct controllerStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-controllerstruct)
 * [Parent](https://github.com/mindaptiv/Ellen/wiki/Structures#parent-1)
 * [Player](https://github.com/mindaptiv/Ellen/wiki/Structures#player)
 * [Buttons](https://github.com/mindaptiv/Ellen/wiki/Structures#buttons)
* [struct mouseStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-mousestruct)
 * [Parent](https://github.com/mindaptiv/Ellen/wiki/Structures#parent-2)
 * [Properties](https://github.com/mindaptiv/Ellen/wiki/Structures#properties)
* [struct storageStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-storagestruct)
* [struct sensorStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-sensorstruct)

###Constants
* **static const int SUNDAY**
* **static const int MONDAY**
* **static const int TUESDAY**
* **static const int WEDNESDAY**
* **static const int THURSDAY**
* **static const int FRIDAY**
* **static const int SATURDAY**
 * _values representing days of the week_
* **static const int JANUARY**
* **static const int FEBRUARY**
* **static const int MARCH**
* **static const int APRIL**
* **static const int MAY**
* **static const int JUNE**
* **static const int JULY**
* **static const int AUGUST**
* **static const int SEPTEMBER**
* **static const int OCTOBER**
* **static const int NOVEMBER**
* **static const int DECEMBER**
 * _Values representing months of the year_
* **static const int STANDARD_TIME**
* **static const int DAYLIGHT_TIME**
 * _Values representing if the user in daylight savings_
* **static const int A_BUTTON**
* **static const int B_BUTTON**
* **static const int X_BUTTON**
* **static const int Y_BUTTON**
* **static const int UP_DPAD**
* **static const int DOWN_DPAD**
* **static const int LEFT_DPAD**
* **static const int RIGHT_DPAD**
* **static const int START_BUTTON**
* **static const int SELECT_BUTTON**
* **static const int LEFT_THUMB**
* **static const int RIGHT_THUMB**
* **static const int LEFT_SHOULDER**
* **static const int RIGHT_SHOULDER**
* **static const int HOME_BUTTON**
 * _Values for specific buttons in controllerStruct "buttons" fields_
* **static const int ERROR_TYPE**
* **static const int GENERIC_TYPE**
* **static const int AUDIO_CAPTURE_TYPE**
* **static const int AUDIO_RENDER_TYPE**
* **static const int STORAGE_TYPE**
* **static const int VIDEO_CAPTURE_TYPE**
* **static const int IMAGE_SCANNER_TYPE**
* **static const int LOCATION_AWARE_TYPE**
* **static const int DISPLAY_TYPE**
* **static const int MOUSE_TYPE**
* **static const int KEYBOARD_TYPE**
* **static const int CONTROLLER_TYPE**
* **static const int TOUCHSCREEN_TYPE**
* **static const int TOUCH_PAD_TYPE**
* **static const int TRACKBALL_TYPE**
* **static const int STYLUS_TYPE**
* **static const int POSITION_TYPE**
* **static const int HID_TYPE**
* **static const int RUMBLE_TYPE**
* **static const int SENSOR_TYPE**
* **static const int BLUETOOTH_RADIO_TYPE**
* **static const int PHYSICAL_TYPE**
* **static const int PRINTER_TYPE**
* **static const int HUB_TYPE**
* **static const int COMMUNICATIONS_DATA_TYPE**
* **static const int SMART_CARD_TYPE**
* **static const int CONTENT_SECURITY_TYPE**
* **static const int PERSONAL_HEALTHCARE_TYPE**
* **static const int BILLBOARD_TYPE**
* **static const int WIRELESS_PHONE_TYPE**
 * _Types of devices for categorizing a deviceStruct_
* **static const int UNKNOWN_PANEL_LOCATION**
* **static const int FRONT_PANEL**
* **static const int BACK_PANEL**
* **static const int TOP_PANEL**
* **static const int BOTTOM_PANEL**
* **static const int LEFT_PANEL**
* **static const int RIGHT_PANEL**
 * _Locations for integrated deviceStructs in the system, where applicable_
* **static const int NO_ROTATION**
* **static const int LANDSCAPE**
* **static const int PORTRAIT**
* **static const int FLIPPED_LANDSCAPE**
* **static const int FLIPPED_PORTRAIT**
 * _Orientations for deviceStructs and displayStructs that can be rotated_
* **static const int CONTROLLERS_LIST_ID_SYNCH_ERROR**
 * _Notes when ellen code fails to correctly synchronize data between a cylonStruct's controllers and detectedDevices lists_
* **static const int INVALID_CONTROLLER_ID**
 * _Notes when ellen code fails to correctly get the ID of a controller device_

###struct cylonStruct
cylonStruct acts as a container for holding user profile information, system settings, and hardware specifications, and should be compatible with Ellen, as well as any other libraries as part of [the Final Five project.](https://github.com/mindaptiv/Ellen/wiki/About)

####Variables
####Time
* **uint32_t milliseconds**
 * _current milliseconds for local time_
* **uint32_t seconds**
 * _current seconds for local time_
* **uint32_t minutes**
 * _current minutes for local time_
* **uint32_t hours**
 * _current hours for local time, represented in 24 hour clock format_

####Date
* **uint32_t day**
 * _day of the week, supported values are:_
   * _1 = Sunday_
    * _2 = Monday_
    * _3 = Tuesday_
    * _4 = Wednesday_
    * _5 = Thursday_
    * _6 = Friday_
    * _7 = Saturday_
    * _0 = error/invalid/missing_
* **uint32_t date**
 * _today's date, 1-31_
* **uint32_t month**
 * _the current month, supported values are:
   * _0 = invalid/error/missing_
    * _1 = January_
    * _2 = February_
    * _3 = March_
    * _4 = April_
    * _5 = May_
    * _6 = June_
    * _7 = July_
    * _8 = August_
    * _9 = September_
    * _10 = October_
    * _11 = November_
    * _12 = December_
* **uint32_t year**
 * _the current year, valid responses are 1601 up until the cows come home_

####Time Zone
* **uint32_t dst**
 * _denotes if time is current in DST mode, supported values are:_
   * _0 = standard time_
    * _1 = daylight time_ 
    * _otherwise = invalid_
* **int32 timeZone**
 * _time zone bias expressed in minutes +/- UTC_
* **std::string timeZoneName**
 * _standard abbreviation for time zone (EST, MST, etc.)_

####Processor
* **std::string architecture**
 * _architecture of the processor_
* **uint16_t processorLevel**
 * _version of the processor_
* **uint32_t pageSize**
 * _page size utilized by processor, measured in bytes_
* **uint32_t processorCount**
 * _number of processors detected on the current machine_
* **uint32_t allocationGranularity**
 * _granularity for starting address where virtual memory can be allocated_
* **uintptr_t minAppAddress**
 * _lowest address in memory that an application can access, currently unused_
* **uintptr_t maxAppAaddress**
 * _highest address in memory that an application can access, currently unused_
* **float hertz**
 * _minimum supported value for processor speed measured in hertz_  

####Memory
* **uint64_t memoryBytes**
 * _the installed RAM measured in bytes_
* **uint32_t osArchitecture**
 * _operating system bit-level architecture, current supported values include:_
   * _0 = error/invalid/missing_
    * _16 = 16-bit OS_
    * _32 = 32-bit OS_
    * _64 = 64-bit OS_
* **uint64_t threshold**
 * _the amount of RAM in bytes that signifies the device is running low on memory_
* **uint64_t bytesAvails**
 * _the amount of RAM free in bytes_
* **int lowMemory**
 * _a value of 1 denotes that the device is running low on memory, otherwise the value is set to 0_

####Account Picture
* **uintptr_t pictureLocation**
 * _address value of pointer to a container for the presently logged-in user's account picture, currently unused_
* **std::string pictureType**
 * _gives the file extension of the picture variable, used for debugging purposes_
* **std::string picturePath**
 * _the file system path where the picture is stored_

####Device Information
* **uint32_t installedDeviceCount**
 * _total number of installed devices detected, currently unused_
* **uint32_t detectedDeviceCount**
 * _total number of currently detected devices, currently unused_
* **uint32_t portableStorageCount**
 * _total number of currently attached portable storage devices, currently unused_
* **uint32_t videoCount**
 * _total number of currently attached video capture devices, currently unused_
* **uint32_t micCount**
 * _total number of currently attached audio capture devices, currently unused_
* **uint32_t speakerCount**
 * _total number of currently attached audio rendering devices, currently unused_
* **uint32_t locationCount**
 * _total number of currently attached location aware devices, currently unused_
* **uint32_t scannerCount**
 * _total number of currently attached image scanning devices, currently unused_
* **std::list<struct deviceStruct> detectedDevices**
 * _doubly linked list filled with nodes of type [deviceStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-devicestruct), for holding all detected devices' metadata, currently unused_
* **std::list<struct displayStruct> displayDevices**
 * _doubly linked list filled with nodes of type [displayStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-displaystruct), for holding all detected displays' metadata, currently unused_
* **std::list<struct controllerStruct> controllers**
 * _doubly linked list filled with nodes of type [controllerStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-controllerstruct), for holding all detected controller's metadata, currently unused_
* **std::list<struct storageStruct> storages**
 * _doubly linked list filled with nodes of type [storageStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-storagestruct), for holding all detected storage device's metadata, currently unused_
* **std::list<struct sensorStruct> storages**
 * _doubly linked list filled with nodes of type [sensorStruct](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-sensorstruct), for holding all detected sensor's metadata, currently unused_
* **struct mouseStruct mice**
 * _holds pooled metadata for all detected mice in a singular container, currently unused_

####Error
* **int32 error**
 * _mask for holding raised error bits_

###struct deviceStruct
deviceStruct acts as a container for holding specific information for a detected device in a singular location.

####Variables
####Type
* **uint32_t deviceType**
 * _denotes the type of device described in the deviceStruct.  Additionally used for polymorphic structs for more specific deviceTypes that "inherit" from deviceStruct._
* **uint32_t displayIndex**
 * _denotes the index of this deviceStruct's corresponding displayStruct IFF its type is equal to 8, otherwise the value is defaulted to zero_
* **uint32_t controllerIndex**
 * _denotes the index of this deviceStruct's corresponding controllerStruct IFF its type is equal to 11, otherwise the value is defaulted to zero_
* **uint32_t sensorsIndex**
 * _denotes the index of this struct's corresponding sensorStruct IFF its type is equal to 19, otherwise the value is defaulted to zero_
* **uint32_t storageIndex**
 * _denotes the index of this struct's corresponding storageStruct IFF its type is equal to 17, otherwise the value is defaulted to zero_

####Location
* **uint32_t orientation**
 * _for cameras, denotes the orientation of the device IFF its type is equal to 5 (camera), otherwise defaults to 0.  While not yet implemented, this will also extend to devices of type 8 (display)_
* **uint32_t panelLocation**
 * _for built in devices, such as laptop webcams, this value denotes the location of the device on the computer, supported values are:_
   * _0 = error/invalid/unknown_
    * _1 = front_
    * _2 = back_
    * _3 = top_
    * _4 = bottom_
    * _5 = left_
    * _6 = right_
* **uint32_t inLid**
 * _true if device is located in the lid of the computer, false otherwise_
* **uint32_t inDock**
 * _true if device is located in the dock of the computer, false otherwise_

####Usability
* **uint32_t isEnabled**
 * _true if the device is presently enabled, false otherwise_
* **uint32_t isDefault**
 * _true if the device is the default option for its device type, false otherwise_

####ID's
* **std::string wName**
 * _name of the device, a string of "0" denotes a device with no valid name found_
* **std::string id_string**
 * _unique ID of the device, a string of "0" denotes a device with no valid ID found__
* **int id_int**
 * _unique ID number of the device, a value of 0 denotes a device without a unique ID in this field_
* **uint32_t vendorID**
 * _denotes the vendor ID of the device, when available_
* **uint32_t usb_bus**
 * _denotes the usb bus number of the device, when available_
* **uint32_t udev_deviceNumber**
 * _denotes the udev device number value for a device, when available_

###struct displayStruct
displayStruct holds additional information for a display device not normally found in a deviceStruct, but contains a pointer to a deviceStruct so that its location may be used for the list of deviceStructs found in [cylonStruct.](https://github.com/mindaptiv/Ellen/wiki/Structures#struct-cylonstruct)

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The displayStruct's parent deviceStruct container_

####Rotation
* **uint32_t rotationPreference**
 * _the preferred rotation of the current app, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **uint32_t currentRotation**
 * _the current rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **uint32_t nativeRotation**
 * _the native rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_

####Resolution
* **float resolutionScale**
 * _the current scale of the resolution in reference to the size of the primary monitor, as decimal multiplier (100% = 1.0, etc.)_
* **float logicalDPI**
 * _the logical dots per inch of the primary monitor_
* **float rawDPIX**
 * _the raw dots per inch across the width of the primary monitor_
* **float rawDPIY**
 * _the raw dots per inch across the height of the primary monitor_* **float logicalDPI**
 * _the logical dots per inch of the primary monitor_
* **uint32_t horizontalResolution**
 * _the number of pixels wide the display's resolution is_
* **uint32_t verticalResolution**
 * _the number of pixels high the display's resolution is_
* **float refreshRate**
 * _the refresh rate in hertz for the display device_

####Driver
* **void* driverData**
 * _a pointer to drive specific data for the display, when available_

####3D
* **uint32_t isStereoscopicEnabled**
 * _true of stereoscopic 3D is enabled on the primary monitor, false otherwise_

###struct controllerStruct
controllerStruct acts as a container for holding specific information for a detected controller in a singular location.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding deviceStruct for this controllerStruct_

####Player
* **uint32_t userIndex**
 * _The player number of the controller, starting from 0 (typically 0-3 for a 4 player game, so player 1 in a given match is userIndex 0)_
* **uint32_t id**
 * _Instance id number of the controller, if applicable (may be the same as userIndex on select platforms)_

####Buttons
* **uint32_t packetNumber**
 * _Used to track if changes to the controller have occurred between requests_
* **uint32_t buttons**
 * _Bit mask based on [Windows documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_gamepad(v=vs.85).aspx) that defines which buttons are currently being pressed_
* **float leftTrigger**
 * _Value between 0 & 1.0 representing how far the left trigger is depressed_
* **float rightTrigger**
 * _Value between 0 & 1.0 representing how far the right trigger is depressed_
* **float thumbLeftX**
 * _Left thumbstick x-axis value between -1 and 1, a value of 0 is centered, negative values signify left, positive values signify right_
* **float thumbRightX**
 * _Right thumbstick x-axis value between -1 and 1, a value of 0 is centered, negative values signify left, positive values signify right_
* **float thumbLeftY**
 * _Left thumbstick y-axis value between -1 and 1, a value of 0 is centered, negative values signify down, positive values signify up_
* **float thumbRightY**
 * _Right thumbstick y-axis value between -1 and 1, a value of 0 is centered, negative values signify down, positive values signify up_

###struct mouseStruct
mouseStruct stores a pooled set of data on the capabilities of all attached/detected mice, it is unused for the Ellen portion of the Final Five Project.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" deviceStruct for the mouseStruct_

####Properties
* **uint32_t anyRightLeftSwapped**
 * _True if any of the attached mice have their left/right click buttons swapped, false otherwise_
* **uint32_t anyVerticalWheelPresent**
 * _True if any of the attached mice have a vertical wheel, false otherwise_
* **uint32_t anyHorizontalWheelPresent**
 * _True if any of the attached mice have a horizontal wheel, false otherwise_
* **uint32_t maxNumberOfButtons**
 * _The number of buttons found on the detected/attached mouse with the most buttons_

###struct storageStruct
storageStruct stores data specific to certain devices that are used for storage capabilities.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" device for the storageStruct_

####Properties
* **std::string path**
 * _The path in the OS file system to the storage drive location. Used as the unique lookup for the deviceStruct paired with this storageStruct_
* **uint64_t bytesAvails**
 * _The space free in the storage drive measured in bytes_
* **uint64_t totalBytes**
 * _The total size in bytes of the storage drive_
* **uint32_t isEmulated**
 * _If the storage drive is emulated, 0 for no/unknown, 1 for yes_

###struct sensorStruct

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" device for the sensorStruct_

####Properties
* **uint32_t minDelay**
 * _The minimum delay allowed between two events, measured in microseconds. This value may also be 0 if the sensor only returns new data when actively observing a change in its readings._
* **uint32_t type**
 * _The specific type of sensor this object holds data for, based on the Android mapping found [here](http://developer.android.com/reference/android/hardware/Sensor.html)._
* **uint32_t version**
 * _The release number of the given sensor._
* **std::string vendor**
 * _The name of the vendor for the given sensor._
* **std::string name**
 * _The name of the given sensor._
* **float power**
 * _The power drawn by the sensor, measured in mA_
* **float resolution**
 * _The resolution the scanner uses for scans_
* **uint32_t fifoMaxEventCount**
 * _The max number of events the sensor can have batched, a value of 0 indicates batch mode is not supported, this value is not guaranteed as other sensors may share the same batch space at run time_
* **uint32_t fifoReservedEventCount**
 * _Guaranteed minimum number of FIFO events for the sensor that can be batch_
* **std::string stringType**
 * _A string representation of the sensor's type_
* **uint32_t maxDelay**
 * _The delay between two sensor events measured in microseconds for the lowest frequency the given sensor cna operate with.  Used only for continuous and on-change sensors, and invalid when less than 1.
* **uint32_t reportingMode**
 * _The reporting mode for the given sensor, based on the Android mapping found [here](http://developer.android.com/reference/android/hardware/Sensor.html#getFifoMaxEventCount())_
* **uint32_t isWakeUpSensor**
 * _Denotes if the given sensor is a wake up sensor, 1 for yes, 0 for no/unknown_