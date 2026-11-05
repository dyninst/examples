project(readGlobalVariables)

add_library(globals SHARED globals.cpp)
target_compile_options(globals PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})

add_executable(read_global_variables reader.cpp)
target_compile_options(read_global_variables PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(read_global_variables PRIVATE Dyninst::symtabAPI globals)
