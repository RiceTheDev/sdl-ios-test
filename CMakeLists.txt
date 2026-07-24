cmake_minimum_required(VERSION 3.14)
project(my_sdl_app C)

set(CMAKE_C_STANDARD 99)

# Automatically fetch and compile SDL2
include(FetchContent)
FetchContent_Declare(
    SDL2
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG        release-2.30.0
)
FetchContent_MakeAvailable(SDL2)

# Source files
add_executable(my_sdl_app source/main.c)

# Include directories and linking
target_include_directories(my_sdl_app PRIVATE ${SDL2_SOURCE_DIR}/include)
target_link_libraries(my_sdl_app PRIVATE SDL2::SDL2main SDL2::SDL2)

# Platform-specific settings for iOS
if(IOS)
    set_target_properties(my_sdl_app PROPERTIES
        MACOSX_BUNDLE TRUE
        MACOSX_BUNDLE_GUI_IDENTIFIER "com.example.mysdlapp"
        MACOSX_BUNDLE_BUNDLE_NAME "MySDLApp"
        XCODE_ATTRIBUTE_TARGETED_DEVICE_FAMILY "1,2" # iPhone and iPad
    )
endif()
