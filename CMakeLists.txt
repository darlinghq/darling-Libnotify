project(libnotify)

cmake_minimum_required(VERSION 3.13)

include_directories(${CMAKE_CURRENT_SOURCE_DIR})
include_directories(${CMAKE_CURRENT_BINARY_DIR})

add_definitions(-nostdinc -w)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fblocks -include ${CMAKE_SOURCE_DIR}/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/sys/fileport.h -Wno-error=int-conversion")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -nostdlib")

mig(notify_ipc.defs)
# only for its header: notify_client.c includes it, notifyd does not serve the old message ids
set(MIG_NO_XTRACE 1)
mig(notify_old_ipc.defs)
unset(MIG_NO_XTRACE)

# os_map and os_set are in libsystem_collections on macOS, which Darling does not build: take libc's sources
set(collections_sources
	${CMAKE_SOURCE_DIR}/src/external/libc/collections/Source/collections_map.c
	${CMAKE_SOURCE_DIR}/src/external/libc/collections/Source/collections_set.c
)

if (DARLING_PPC)
	# GCC, which compiles the ppc slice, has no Blocks, and the client of this version needs them: the ppc slice
	# is built from legacy/ (Libnotify-279.40.4). notify_client.c includes the plain header, the slice links the
	# 32-bit big-endian stubs of the GCC based mig run
	set(MIG_NO_XTRACE 1)
	mig(legacy/notify_ipc.defs)
	set(MIG_MULTIARCH ppc)
	mig(legacy/notify_ipc.defs)
	unset(MIG_MULTIARCH)
	unset(MIG_NO_XTRACE)
	set(notify_ppc_sources
		legacy/libnotify.c
		legacy/notify_client.c
		legacy/table.c
		${CMAKE_CURRENT_BINARY_DIR}/legacy/notify_ipc-ppc-User.c
	)
	set(notify_ppc_includes
		${CMAKE_CURRENT_SOURCE_DIR}/legacy
		${CMAKE_CURRENT_BINARY_DIR}/legacy
	)
endif ()

set(notify_sources
	libnotify.c
	notify_client.c
	table.c
	${CMAKE_CURRENT_BINARY_DIR}/notify_ipcUser.c
	${CMAKE_CURRENT_BINARY_DIR}/notify_old_ipc.h
	${collections_sources}
)

set(DYLIB_INSTALL_NAME "/usr/lib/system/libsystem_notify.dylib")
add_circular(system_notify FAT PPC PPC_STRICT
	LINK_FLAGS "-Wl,-unexported_symbols_list,${CMAKE_CURRENT_SOURCE_DIR}/darling/unexported_symbols"
	PPC_SOURCES ${notify_ppc_sources}
	PPC_INCLUDE_DIRECTORIES ${notify_ppc_includes}
	PPC_SIBLINGS system_c system_kernel platform system_malloc system_pthread system_dyld launch
	PPC_OPTIONS -I${CMAKE_CURRENT_SOURCE_DIR} -I${CMAKE_CURRENT_BINARY_DIR}
	SOURCES
		${notify_sources}
	SIBLINGS
		system_darwin
	DEPENDENCIES
		system_c
		system_kernel
		system_blocks
		libdispatch_shared
		launch
		system_dyld
		system_malloc
		system_pthread
		platform
		system_asl
		xpc
)
#target_link_libraries(system_notify system_c system_kernel system_blocks libdispatch_shared launch system_dyld system_malloc system_pthread)

add_darling_executable(notifyutil notifyutil/notifyutil.c)

install(TARGETS system_notify DESTINATION libexec/darling/usr/lib/system)
install(TARGETS notifyutil DESTINATION libexec/darling/usr/bin)
install(FILES notifyutil/notifyutil.1 DESTINATION libexec/darling/usr/share/man/man1)

add_subdirectory(notifyd)
