CMAKE_MINIMUM_REQUIRED(VERSION 3.10)

SET(PROJ "PathFinder_test")

PROJECT(${PROJ})
SET(CMAKE_CXX_STANDARD 17)

IF (NOT DEFINED SMARTCGMS_COMMON_DIR)
	SET(SMARTCGMS_COMMON_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../common/" CACHE PATH "SmartCGMS 'common' directory location")
ENDIF()

INCLUDE_DIRECTORIES("${SMARTCGMS_COMMON_DIR}")

SET(PAGMO_DIR "" CACHE PATH "Pagmo2 directory")

FILE(GLOB src_files src/*.cpp src/*.h)
IF(WIN32)
	FILE(GLOB_RECURSE win_src_files src/win/*.cpp src/win/*.c src/win/*.def src/win/*.rc)
	SET(src_files ${src_files} ${win_src_files})
ENDIF()

ADD_EXECUTABLE(pathfinder_test ${src_files})

set_target_properties(pathfinder_test
    PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/compiled/"
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/compiled/"
)

# Link against tproblem_udp, because we need classes from TProblemData and TProblemObjective
# The SmartCGMS runtime comes from scgms-common, the same archive tproblem_udp links
target_link_libraries(pathfinder_test scgms-common tproblem_udp)