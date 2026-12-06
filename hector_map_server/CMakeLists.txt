cmake_minimum_required(VERSION 3.8)
project(hector_map_server)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(hector_map_tools REQUIRED)
find_package(hector_marker_drawing REQUIRED)
find_package(hector_nav_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(eigen3_cmake_module REQUIRED)
find_package(Eigen3 REQUIRED)
find_package(visualization_msgs REQUIRED)
find_package(sensor_msgs)

add_executable(hector_map_server src/hector_map_server.cpp)

target_link_libraries(hector_map_server
  hector_nav_msgs::hector_nav_msgs
  nav_msgs::nav_msgs
  tf2::tf2
  tf2_ros::tf2_ros
  tf2_geometry_msgs::tf2_geometry_msgs
  Eigen3::Eigen
  visualization_msgs::visualization_msgs
  sensor_msgs::sensor_msgs
)
target_include_directories(hector_map_server PRIVATE
  ${hector_map_tools_INCLUDE_DIRS}
  ${hector_marker_drawing_INCLUDE_DIRS}
)

install(TARGETS hector_map_server
  DESTINATION lib/${PROJECT_NAME}
)

ament_export_dependencies(
  rclcpp
  hector_map_tools
  hector_marker_drawing
  hector_nav_msgs
  nav_msgs
  tf2
  tf2_ros
  tf2_geometry_msgs
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
