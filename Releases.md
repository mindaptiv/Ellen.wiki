###Ellen v1.0: Barebones
[Download Source (.zip)](https://github.com/mindaptiv/Ellen/archive/v1.0.zip)  
[Download Source (tar.gz)](https://github.com/mindaptiv/Ellen/archive/v1.0.tar.gz)  
[Release Notes](https://github.com/mindaptiv/Ellen/releases/tag/v1.0)  
[Browse the Code](https://github.com/mindaptiv/Ellen/commit/38cc1f9bd6426699941aead9bad0300449e581a7)

Barebones is the first, most basic version of the Ellen library as a part of the Final Five project. Barebones seeks out data from various LSB library functions and translates and stores returned metadata about the device, operating system, and user before storing the metadata in a cylonStruct object for later use. Barebones does translation to make all metadata meet the same platform-agnostic mappings used by other libraries within the Final Five Project. For contexts where Ellen can not find certain fields for a cylonStruct, or the data does not exist in a Linux space, Ellen will populate these fields with default values.
 
For a more in depth report on the features of this release, please read the [Release Notes](https://github.com/mindaptiv/Ellen/releases/tag/v1.0)