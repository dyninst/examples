project(proccontrol LANGUAGES CXX)

dyninst_add_executable(callback callback.cpp)
target_link_libraries(callback Dyninst::pcontrol)
