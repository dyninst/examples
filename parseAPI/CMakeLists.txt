project(parseAPI LANGUAGES CXX)

dyninst_add_library(loopAnalysis SHARED loopAnalysis.cpp)
target_link_libraries(loopAnalysis PRIVATE Dyninst::parseAPI)

dyninst_add_library(edgePredicate SHARED edgePredicate.cpp)
target_link_libraries(edgePredicate PRIVATE Dyninst::parseAPI)
