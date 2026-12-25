project(tracetool LANGUAGES CXX)

# Mutator
dyninst_add_executable(trace_tool tracetool.cpp)
target_link_libraries(trace_tool PRIVATE Dyninst::dyninstAPI)

# Instrumentation library
dyninst_add_library(tracelib SHARED tracelib.cpp)

# Mutatee
dyninst_add_library(userapp SHARED userapp.cpp)
