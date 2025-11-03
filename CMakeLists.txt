# 需要的最低 CMake 版本
cmake_minimum_required(VERSION 3.16)

# 定义项目名称和所用语言
project(SSE-Primary-Qt-Works LANGUAGES CXX)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

# 设置 C++ 标准为 C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


# 查找 Qt 6 库。需要什么模块，就在 COMPONENTS 后面添加什么。
# Widgets 是图形界面必需的，Sql 是数据库必需的。
find_package(Qt6 REQUIRED COMPONENTS Widgets Sql)


# 添加项目的所有文件。
add_executable(my_app
    main.cpp
    mainwindow.h
    mainwindow.cpp
    mainwindow.ui
)


# 把程序 my_app 和找到的 Qt 模块链接起来
target_link_libraries(my_app PRIVATE
    Qt6::Widgets
    Qt6::Sql
)

# 自动复制驱动
function(copy_qt_sql_driver driver_name target_name)
    # 找到驱动插件的完整路径
    find_file(QT_SQL_DRIVER_PATH ${driver_name}
              PATHS ${Qt6Sql_PLUGINS_DIR}/sqldrivers
              NO_DEFAULT_PATH)

    if(QT_SQL_DRIVER_PATH)
        message(STATUS "Found SQL driver: ${QT_SQL_DRIVER_PATH}")
        # 获取编译后的目标文件路径
        get_target_property(TARGET_LOCATION ${target_name} LOCATION)
        get_filename_component(TARGET_DIR ${TARGET_LOCATION} DIRECTORY)
        set(PLUGIN_DEST_DIR "${TARGET_DIR}/sqldrivers")

        # 添加一个自定义命令，在每次编译成功后执行复制操作
        add_custom_command(TARGET ${target_name} POST_BUILD
                           COMMAND ${CMAKE_COMMAND} -E copy
                           ${QT_SQL_DRIVER_PATH}
                           ${PLUGIN_DEST_DIR}
                           COMMENT "Copying Qt SQL driver ${driver_name} plugin...")
    else()
        message(WARNING "Could not find Qt SQL driver: ${driver_name}")
    endif()
endfunction()

# 调用上面的函数来复制 MinGW 对应的 MySQL 驱动
copy_qt_sql_driver(qsqlmysql.dll my_app)