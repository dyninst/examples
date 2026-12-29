project(unusedArgs LANGUAGES CXX)

dyninst_add_executable(unusedArgs unusedArgs.C)
target_link_libraries(unusedArgs PRIVATE Dyninst::dyninstAPI)
