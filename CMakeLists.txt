cmake_minimum_required(VERSION 3.15)

if (APPLE)
    if (NOT CMAKE_OSX_SYSROOT)
        execute_process(
                COMMAND xcrun --show-sdk-path
                OUTPUT_VARIABLE CMAKE_OSX_SYSROOT
                OUTPUT_STRIP_TRAILING_WHITESPACE
        )
    endif ()
endif ()

project(SArcHelpers
        VERSION 2.1.0
        DESCRIPTION "JUST SArc Helpers"
        LANGUAGES CXX C
)

set(CMAKE_C_VISIBILITY_PRESET hidden)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (APPLE)
    set(CMAKE_OSX_ARCHITECTURES "arm64" CACHE STRING "" FORCE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "27.0" CACHE STRING "" FORCE)
endif ()

add_library(SArcHelpers STATIC)
target_include_directories(SArcHelpers PUBLIC include)
target_compile_features(SArcHelpers PUBLIC cxx_std_23)
target_compile_definitions(SArcHelpers PRIVATE OPENSSL_NO_DEPRECATED SARC_IN_SARC_BUILD)

if (MSVC)
    target_compile_options(SArcHelpers PRIVATE
            $<$<CONFIG:Debug>:/Z7 /Od>
            $<$<CONFIG:Release>:/O2>
            /permissive- /volatile:iso /EHsc /Zc:__cplusplus /Zc:__STDC__ /Zc:throwingNew
    )
elseif (CLANG OR GCC)
    target_compile_options(SArcHelpers PRIVATE
            $<$<CONFIG:Debug>:-O0>
            $<$<CONFIG:Release>:-O2>
    )
endif ()

option(SARC_LINK_PERF_EXTENSIONS "Link SArc to IPP or Apple's Accelerate library to speed up compression." ON)
if (SARC_LINK_PERF_EXTENSIONS)
    if (APPLE)
        message(STATUS "Linking to Apple Accelerate")
        target_link_libraries(SArcHelpers PRIVATE "-framework Accelerate" compression)
        target_compile_definitions(SArcHelpers PRIVATE SARC_USE_AAC)
    else ()
        set(IPP_SHARED ON)
        find_package(IPP QUIET)

        if (IPP_FOUND)
            message(STATUS "Linking to IPP")
            target_link_libraries(SArcHelpers PRIVATE "${IPP_LIBRARIES}")
            target_compile_definitions(SArcHelpers PRIVATE SARC_USE_IPP "${IPP_DEFINITIONS}")
            target_include_directories(SArcHelpers PRIVATE "${IPP_INCLUDE_DIRS}")
        else ()
            message(STATUS "IPP not found")
            if (WIN32 OR UNIX)
                message(NOTICE "IPP was not found, but likely can be installed.
Installing IPP would speed up compression.
You can get it from https://www.intel.com/content/www/us/en/developer/tools/oneapi/ipp.html")
            endif ()
        endif ()
    endif ()
endif ()

add_subdirectory(lib)

target_sources(SArcHelpers PRIVATE src/Helpers.cpp)