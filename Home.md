Welcome to the imnodes wiki!

```CMakeLists.txt
project(imnodes)
cmake_minimum_required(VERSION 3.0.0)
set(CMAKE_CXX_STANDARD 20)

add_library(sdl2 INTERFACE)
target_include_directories(sdl2
INTERFACE
    $ENV{VCPKG_DIR}/installed/x64-windows/include/sdl2
    )
target_link_libraries(sdl2
INTERFACE
    $ENV{VCPKG_DIR}/installed/x64-windows/lib/sdl2.lib
    debug $ENV{VCPKG_DIR}/installed/x64-windows/debug/lib/manual-link/sdl2maind.lib
    optimized $ENV{VCPKG_DIR}/installed/x64-windows/lib/manual-link/sdl2main.lib
    )

add_library(gl3w
    dependencies/gl3w/src/gl3w.c
    )
target_include_directories(gl3w
PUBLIC
    dependencies/gl3w/include
    )
target_link_libraries(gl3w
PUBLIC
    opengl32
    )
    
add_library(imgui
    dependencies/imgui-1.76/imgui.cpp
    dependencies/imgui-1.76/imgui_draw.cpp
    dependencies/imgui-1.76/imgui_widgets.cpp
    dependencies/imgui-1.76/imgui_impl_opengl3.cpp
    dependencies/imgui-1.76/imgui_impl_sdl.cpp
    )
target_include_directories(imgui
PUBLIC
    dependencies/imgui-1.76
    )
target_link_libraries(imgui
PUBLIC
    gl3w
    sdl2
    )

add_library(imnodes
    imnodes.cpp
    )
target_include_directories(imnodes
PUBLIC
    ${CMAKE_CURRENT_LIST_DIR}
    )
target_compile_definitions(imnodes
PRIVATE
    _CRT_SECURE_NO_WARNINGS
    )
target_link_libraries(imnodes
PUBLIC
    imgui
    )

add_executable(example
    example/main.cpp
    example/color_node_editor.cpp
    example/uinode.cpp
    )
target_link_libraries(example
PUBLIC
    imnodes
    )

```