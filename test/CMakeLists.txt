# xxx
# (C) 2018-, Mura, All rights reserved.

cmake_minimum_required (VERSION 3.13)
enable_language(CXX)
set(CMAKE_CXX_STANDARD			20)
set(CMAKE_CXX_STANDARD_REQUIRED	ON)
set(CMAKE_CXX_EXTENSIONS		OFF)

find_package(SQLite3)
find_package(Threads		REQUIRED)	
cmake_policy(SET			CMP0076		NEW)	# converts relative paths to absolute

find_package (GTest)
if (GTest_FOUND)
	message("inc:  ${GTEST_IINCLUDE_DIRS}")
	message("lib:  ${GTEST_BOTH_LIBRARIES}")
	get_target_property(GTEST_INCLUDE_DIRS GTest::gtest INTERFACE_INCLUDE_DIRECTORIES)
	find_path(GTEST_SRC_DIR
		NAMES src/gtest-all.cc
		PATHS ${GTEST_INCLUDE_DIRS}
		PATH_SUFFIXES
			../src/googletest/googletest
			../src/gtest
			../googletest 
	)
	if(NOT GTEST_SRC_DIR)
		message(FATAL_ERROR "GoogleTest source directory (src/gtest-all.cc) not found.")
	endif()
	message("src:  ${GTEST_SRC_DIR}")

	enable_testing()

	add_library(gtest_src STATIC
		${GTEST_SRC_DIR}/src/gtest-all.cc
		${GTEST_SRC_DIR}/src/gtest_main.cc
	)
	target_link_libraries(gtest_src PUBLIC Threads::Threads)
	target_include_directories(gtest_src PUBLIC
		${GTEST_INCLUDE_DIRS}
		PRIVATE
		${GTEST_SRC_DIR}
	)

	add_executable				(test)
	target_sources				(test	PRIVATE
		ut.cxx
	)
	target_compile_definitions	(test	PUBLIC
		$<$<CONFIG:Debug>:			_DEBUG>
		$<$<NOT:$<CONFIG:Debug>>:	NDEBUG>
		$<${VC}:					_CRT_SECURE_NO_WARNINGS>
		$<${POSIX}:					xxx_posix>
		$<${WIN32}:					xxx_win32>
	)

if(SQLite3_FOUND)
	target_include_directories	(test	PRIVATE		${SQLite3_INCLUDE_DIRS})
	target_link_libraries		(test	PRIVATE		${SQLite3_LIBRARIES})
endif()

	target_compile_features		(test	PRIVATE		cxx_std_20)
	target_compile_options		(test	PRIVATE		${VALIDATOR} ${OPTIMIZER} ${LANG})
	target_include_directories	(test	PRIVATE		".." ${GTEST_INCLUDE_DIRS})
	target_link_libraries		(test	PRIVATE		xxx gtest_src)

	add_test					(unittest	test)

endif()
