project(unstrip LANGUAGES CXX)

dyninst_add_executable(
  unstrip
  unstrip.C
  util.C
  types.C
  semanticDescriptor.C
  database.C
  fingerprint.C
  callback.C
)
target_link_libraries(unstrip PRIVATE Dyninst::dyninstAPI)
