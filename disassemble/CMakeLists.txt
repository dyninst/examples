project(unstrip LANGUAGES CXX)

dyninst_add_executable(disassemble disassemble.cpp)
target_link_libraries(disassemble Dyninst::dyninstAPI)

dyninst_add_executable(unknown_instruction unknown_instruction.cpp)
target_link_libraries(unknown_instruction Dyninst::dyninstAPI)
