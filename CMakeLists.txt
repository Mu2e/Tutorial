cmake_minimum_required (VERSION 3.19 FATAL_ERROR)

find_package(cetmodules REQUIRED)

project(tutorial VERSION 1.1.0)

include(CetCMakeEnv)
cet_cmake_env()
SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

cet_set_compiler_flags(DIAGS VIGILANT
 WERROR
 NO_UNDEFINED
 EXTRA_FLAGS -pedantic -Wall
             -Wno-unused-parameter
             -Wno-type-limits
             -Wno-ignored-qualifiers
             -Wno-extra
             -Wno-non-virtual-dtor
)

find_package(Offline REQUIRED EXPORT)
find_package(art_root_io REQUIRED EXPORT)

include(BuildPlugins)

# Only the AllInOne example is built; the rest of the Tutorial is
# documentation, ROOT macros and sources built by other means.
add_subdirectory(AllInOne)

cet_cmake_config()
