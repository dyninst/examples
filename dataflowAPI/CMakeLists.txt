project(dataflowapi)

dyninst_add_library(slicing SHARED slicing.cpp)
target_link_libraries(slicing Dyninst::parseAPI)

dyninst_add_library(symbolic_evaluation SHARED symbolic_evaluation.cpp)
target_link_libraries(symbolic_evaluation Dyninst::parseAPI)

dyninst_add_library(liveness SHARED liveness.cpp)
target_link_libraries(liveness Dyninst::parseAPI)

dyninst_add_library(stack_analysis SHARED liveness.cpp)
target_link_libraries(stack_analysis Dyninst::parseAPI)
