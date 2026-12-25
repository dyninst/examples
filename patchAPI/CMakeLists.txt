project(patchAPI LANGUAGES CXX)

dyninst_add_executable(CFGTraversal CFGTraversal.cpp)
target_link_libraries(CFGTraversal PRIVATE Dyninst::patchAPI)

dyninst_add_executable(findingPoints findingPoints.cpp)
target_link_libraries(findingPoints PRIVATE Dyninst::patchAPI)

dyninst_add_executable(nopPatching nopPatching.cpp)
target_link_libraries(nopPatching PRIVATE Dyninst::patchAPI)

dyninst_add_library(addressSpace SHARED addressSpace.cpp)
target_link_libraries(addressSpace PRIVATE Dyninst::patchAPI)

dyninst_add_executable(CFGMaker CFGMaker.cpp)
target_link_libraries(CFGMaker PRIVATE Dyninst::patchAPI)

dyninst_add_executable(PointMaker PointMaker.cpp)
target_link_libraries(PointMaker PRIVATE Dyninst::patchAPI)

dyninst_add_executable(PatchModifier PatchModifier.cpp)
target_link_libraries(PatchModifier PRIVATE Dyninst::patchAPI)
