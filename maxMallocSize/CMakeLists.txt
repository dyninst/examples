project(maxMallocSize LANGUAGES CXX)

dyninst_add_executable(maxMalloc max.cpp)
target_link_libraries(maxMalloc PRIVATE Dyninst::dyninstAPI)
