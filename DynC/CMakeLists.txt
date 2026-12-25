project(DynC LANGUAGES CXX)

dyninst_add_executable(dync_mutatee mutatee.cpp)

dyninst_add_executable(dync_mutator mutator.cpp)
target_link_libraries(dync_mutator PRIVATE Dyninst::dynC_API Dyninst::dyninstAPI)

install(FILES testStatements testStatements2 DESTINATION ${PROJECT_BINARY_DIR})
