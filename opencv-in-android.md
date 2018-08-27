**abstracts:**  
学习安卓调用opencv  
**references:**  
* https://blog.csdn.net/xuyankuanrong/article/category/7353598

opencv配置
----------
#### CmakeLists.txt
```
set(CMAKE_VERBOSE_MAKEFILE on)
# OPENCV_LIB
set(OPENCV_LIB "/add/your/path/OpenCV-android-sdk/sdk/native/libs")

# 头文件
include_directories(/add/your/path/OpenCV-android-sdk/sdk/native/jni/include)

add_library(libopencv SHARED IMPORTED)
set_target_properties(libopencv
                      PROPERTIES IMPORTED_LOCATION
                      "${OPENCV_LIB}/${ANDROID_ABI}/libopencv_java.so")

add_library(native-lib
            SHARED
            src/main/cpp/native-lib.cpp)

find_library(log-lib
             log)

target_link_libraries(native-lib
                      libopencv
                      android
                      ${log-lib})
```
#### native-lib.cpp
```c++
#include <jni.h>
#include <opencv2/core/core.hpp>
#include <android/log.h>
```