cmake_minimum_required(VERSION 3.17)

set(LIBNAME "gdexample" CACHE STRING "The name of the library")
set(GODOT_PROJECT_DIR "projeto-com-cmaismais" CACHE STRING "The directory of a Godot project folder")
set(ADDON_FOLDER_NAME "meu-plugin-em-cpp" CACHE STRING "The addon folder name inside the Godot project")

find_package(Python3 3.4 REQUIRED)
find_program(GIT git REQUIRED)

if(NOT EXISTS "${CMAKE_CURRENT_LIST_DIR}/godot-cpp/src")
    execute_process(
        COMMAND git submodule update --init godot-cpp
        WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}
        COMMAND_ERROR_IS_FATAL ANY
    )
endif()

add_subdirectory(godot-cpp SYSTEM)

get_target_property(GODOTCPP_SUFFIX godot::cpp GODOTCPP_SUFFIX)
get_target_property(GODOTCPP_PLATFORM godot::cpp GODOTCPP_PLATFORM)

project(godot-gdextension-minimalist-example
    VERSION 1.0
    DESCRIPTION "Exemplo minimalista de GDExtension em C++ para a Godot 4."
    HOMEPAGE_URL "https://github.com/GuaraProductions/Godot-GDExtension-minimalist-example"
    LANGUAGES CXX
)

add_library(${LIBNAME} SHARED)

file(GLOB SRC_FILES CONFIGURE_DEPENDS "${PROJECT_SOURCE_DIR}/src/*.cpp" "${PROJECT_SOURCE_DIR}/src/*.h")
target_sources(${LIBNAME} PRIVATE ${SRC_FILES})
target_include_directories(${LIBNAME} PRIVATE "${PROJECT_SOURCE_DIR}/src")

target_link_libraries(${LIBNAME} PRIVATE godot-cpp)
set_property(TARGET ${LIBNAME} PROPERTY CXX_STANDARD 17)

set(LIB_PREFIX "lib")
if(WIN32)
    set(LIB_PREFIX "")
endif()

set_target_properties(${LIBNAME}
    PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "$<1:${PROJECT_SOURCE_DIR}/${GODOT_PROJECT_DIR}/addons/${ADDON_FOLDER_NAME}/bin>"
    LIBRARY_OUTPUT_DIRECTORY "$<1:${PROJECT_SOURCE_DIR}/${GODOT_PROJECT_DIR}/addons/${ADDON_FOLDER_NAME}/bin>"
    PREFIX "${LIB_PREFIX}"
    OUTPUT_NAME "${LIBNAME}${GODOTCPP_SUFFIX}"
)
