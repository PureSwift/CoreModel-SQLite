
coremodelsqlite_add_library(CoreModelSQLite)
target_link_libraries(CoreModelSQLite PUBLIC
  CoreModel
  SQLite)
