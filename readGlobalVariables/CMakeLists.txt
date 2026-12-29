project(readGlobalVariables)

dyninst_add_library(globals SHARED globals.cpp)

dyninst_add_executable(read_global_variables reader.cpp)
target_link_libraries(read_global_variables PRIVATE Dyninst::symtabAPI globals)
