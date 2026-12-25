project(dyninstAPI LANGUAGES CXX)

dyninst_add_executable(wrapFunction wrapFunction.cpp)
target_link_libraries(wrapFunction Dyninst::dyninstAPI)
