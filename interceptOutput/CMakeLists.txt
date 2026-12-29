project(interceptOutput LANGUAGES CXX)

dyninst_add_executable(retee retee.cpp)
target_link_libraries(retee PRIVATE Dyninst::dyninstAPI)
