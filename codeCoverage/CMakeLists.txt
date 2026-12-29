project(codeCoverage LANGUAGES CXX)

# The main code coverage tool
dyninst_add_executable(code_coverage code_coverage.C)
target_link_libraries(code_coverage PRIVATE Dyninst::dyninstAPI)

# An example instrumentation library
dyninst_add_library(Inst SHARED Inst.C)

# An example external library used by testcc
dyninst_add_library(external SHARED external.C)

# An example binary to be manipulated by codeCoverage
dyninst_add_executable(testcc testcc.C)
target_link_libraries(testcc PRIVATE Inst external)

# Some builds of gcc have PIE enabled by default. Dyninst doesn't handle them
# correctly, so disable this
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
  target_compile_options(testcc PRIVATE "-fno-pie")
  target_link_options(testcc PRIVATE "-no-pie")
endif()
