project(stackwalker LANGUAGES CXX)

dyninst_add_executable(this_thread this_thread.cpp)
target_link_libraries(this_thread Dyninst::stackwalk)

dyninst_add_executable(determineWalkerParty determineWalkerParty.cpp)
target_link_libraries(determineWalkerParty Dyninst::stackwalk)

dyninst_add_library(simple3rdPartyWalk SHARED simple3rdPartyWalk.cpp)
target_link_libraries(simple3rdPartyWalk Dyninst::stackwalk)

dyninst_add_library(complex3rdPartyWalk SHARED complex3rdPartyWalk.cpp)
target_link_libraries(complex3rdPartyWalk Dyninst::stackwalk)
