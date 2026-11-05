project(maxMallocSize LANGUAGES CXX)

add_executable(maxMalloc max.cpp)
target_compile_options(maxMalloc PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(maxMalloc PRIVATE Dyninst::dyninstAPI)
