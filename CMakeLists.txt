cmake_minimum_required(VERSION 3.13.0)
project(examples)

find_package(
  Dyninst
  13.0.0
  REQUIRED
  COMPONENTS dyninstAPI dynC_API parseAPI symtabAPI patchAPI
)

# C++14 unless CMAKE_CXX_STANDARD says otherwise.  simple3rdPartyWalk uses
# std::chrono_literals, so C++11 is not enough.
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# cmake/common is a copy of Dyninst's, shared unchanged; see its README.md
list(
  APPEND CMAKE_MODULE_PATH
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/common/gersemi"
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/common/warnings"
)

# The cmake-check and cmake-reformat targets, with the pinned gersemi
set(
  DYNINST_GERSEMI_VERSIONS_FILE
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/dependencies.versions"
)
include(DyninstCMakeFormat)

# The warning flags the compiler accepts, and dyninst_add_executable and
# dyninst_add_library, which create a target that is compiled with them.
# The largest stack frame here is about 5 KiB.
set(REQUESTED_MAX_FRAME_SIZE 8192)
include(DyninstWarnings)

dyninst_add_executable(InterestingProgram common/mutatees/InterestingProgram.cpp)

add_subdirectory(CFGraph)
add_subdirectory(codeCoverage)
add_subdirectory(dataflowAPI)
add_subdirectory(disassemble)
add_subdirectory(DynC)
add_subdirectory(dyninstAPI)
add_subdirectory(instrumentAFunction)
add_subdirectory(instrumentMemoryAccess)
add_subdirectory(insertSnippet)
add_subdirectory(instructionAPI)
add_subdirectory(interceptOutput)
add_subdirectory(maxMallocSize)
add_subdirectory(memoryAccessCounter)
add_subdirectory(parseAPI)
add_subdirectory(patchAPI)
add_subdirectory(proccontrol)
add_subdirectory(readGlobalVariables)
add_subdirectory(stackwalker)
add_subdirectory(symbolicEvalInstructions)
add_subdirectory(symtabAPI)
add_subdirectory(tracetool)
add_subdirectory(unstrip)
add_subdirectory(unusedArgs)

include(CTest)
