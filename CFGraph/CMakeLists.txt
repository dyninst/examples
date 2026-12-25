project(CFGraph LANGUAGES CXX)

dyninst_add_executable(CFGraph CFGraph.cpp)
target_link_libraries(CFGraph PRIVATE Dyninst::dyninstAPI)
