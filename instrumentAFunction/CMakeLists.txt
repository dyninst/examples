project(instrumentAFunction LANGUAGES CXX)

dyninst_add_executable(instrumenting_a_function instrumenting_a_function.cpp)
target_link_libraries(instrumenting_a_function Dyninst::dyninstAPI)

install(TARGETS InterestingProgram RUNTIME DESTINATION ${PROJECT_BINARY_DIR})
