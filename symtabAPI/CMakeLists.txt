project(symtabAPI LANGUAGES CXX)

dyninst_add_executable(printSymbols printSymbols.cpp)
target_link_libraries(printSymbols PRIVATE Dyninst::symtabAPI)

dyninst_add_executable(addSymbol addSymbol.cpp)
target_link_libraries(addSymbol PRIVATE Dyninst::symtabAPI)

dyninst_add_executable(addType addType.cpp)
target_link_libraries(addType PRIVATE Dyninst::symtabAPI)

dyninst_add_executable(printLineInfo printLineInfo.cpp)
target_link_libraries(printLineInfo PRIVATE Dyninst::symtabAPI)

dyninst_add_executable(printLocalVars printLocalVars.cpp)
target_link_libraries(printLocalVars PRIVATE Dyninst::symtabAPI)
