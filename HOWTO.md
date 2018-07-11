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
  * VS2017에서 unicode로 encoding 바꾸기 https://msdn.microsoft.com/en-us/library/ms173715.aspx
    * VS2017에서 Advanced Save Options 찾기: https://developercommunity.visualstudio.com/content/problem/8290/file-advanced-save-options-option-is-missed.html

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

## Basic Control
* Press "F1" Key for HELP
* Recording
  * Toggle "R" Button. No visual difference Record On/OFF
  * Check C:\Users\dev\Documents\AirSim 
  * Check setting.md for detailed infos

## Warning!!!
* Don't Mix up Server Robot Type and Client Call Type
  * If you select CAR in UE4 App, you must use `MultiRotorClient` not `CarClient` and vice versa.

* ``` clang: error: invalid linker name in argument '-fuse-ld=lld' ```
  * sudo apt-get install lld-5.0

## Debugging
* Enable Plugin UE4 assets
  * click "View Options" button at the right bottom corner(v4.19)
  * https://answers.unrealengine.com/questions/585156/where-does-plugin-content-show-in-editor.html
  * https://github.com/Microsoft/AirSim/issues/184