project(symtabAPI LANGUAGES CXX)

add_executable(printSymbols printSymbols.cpp)
target_compile_options(printSymbols PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(printSymbols PRIVATE Dyninst::symtabAPI)

add_executable(addSymbol addSymbol.cpp)
target_compile_options(addSymbol PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(addSymbol PRIVATE Dyninst::symtabAPI)

add_executable(addType addType.cpp)
target_compile_options(addType PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(addType PRIVATE Dyninst::symtabAPI)

add_executable(printLineInfo printLineInfo.cpp)
target_compile_options(printLineInfo PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(printLineInfo PRIVATE Dyninst::symtabAPI)

add_executable(printLocalVars printLocalVars.cpp)
target_compile_options(printLocalVars PRIVATE ${SUPPORTED_CXX_WARNING_FLAGS})
target_link_libraries(printLocalVars PRIVATE Dyninst::symtabAPI)
