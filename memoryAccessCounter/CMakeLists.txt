project(memoryAccessCounter LANGUAGES CXX)

dyninst_add_executable(counter counter.cpp)
target_link_libraries(counter PRIVATE Dyninst::dyninstAPI)

install(TARGETS InterestingProgram RUNTIME DESTINATION ${PROJECT_BINARY_DIR})
