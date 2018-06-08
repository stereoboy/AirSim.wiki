## WINDOWS 10
### Prerequiste 
* git-scm
* cmake
* visual studio 2017

### Build for Window 
* Follow the manual: https://github.com/stereoboy/AirSim/blob/master/docs/build_windows.md
* Need to pay attention to the following scripts
```
clean_rebuild.bat
build.cmd
```
* correct the non-unicode characters 
  * If the following errors occurs while building process, correct the source file.
  * check the thread: https://github.com/Microsoft/AirSim/issues/358
```
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : error C2220: warning treated as error - no 'object' file generated [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : warning C4819: The file contains a character that cannot be represented in the current code page (949). Save the file in Unicode format to prevent data loss [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
  MavLinkConnection.cpp
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : error C2220: warning treated as error - no 'object' file generated [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : warning C4819: The file contains a character that cannot be represented in the current code page (949). Save the file in Unicode format to prevent data loss [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
  MavLinkConnectionImpl.cpp
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : error C2220: warning treated as error - no 'object' file generated [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
c:\shared\unrealprojects\airsim\mavlinkcom\mavlink\mavlink_sha256.h : warning C4819: The file contains a character that cannot be represented in the current code page (949). Save the file in Unicode format to prevent data loss [c:\Shared\UnrealProjects\AirSim\MavLinkCom\MavLinkCom.vcxproj]
```