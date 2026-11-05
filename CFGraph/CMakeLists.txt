project(CFGraph LANGUAGES CXX)

add_executable(CFGraph CFGraph.cpp)
target_compile_options(CFGraph PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(CFGraph PRIVATE Dyninst::dyninstAPI)
