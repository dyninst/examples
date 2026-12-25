project(insertSnippet LANGUAGES CXX)

dyninst_add_executable(noop_snippet noop_snippet.cpp)
target_link_libraries(noop_snippet PRIVATE Dyninst::dyninstAPI)
