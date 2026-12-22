project(notifyd)

add_compile_definitions(
	SINGLE_THREADED_NOTIFY_STATE=1
	MACH_NOTIFY_SEND_POSSIBLE_EXPECTED=1
)

# ppc tasks reach notifyd too: their requests have the data in their byte order, which the server stubs convert as
# the NDR record of the message tells
if (DARLING_PPC)
	set(MIG_CHECK_NDR 1)
endif ()
mig(notify_ipc.defs)
unset(MIG_CHECK_NDR)
mig(notify.defs)

include_directories(${CMAKE_CURRENT_BINARY_DIR})

# libsystem_notify does not export its copy of these
set(collections_sources
	${CMAKE_SOURCE_DIR}/src/external/libc/collections/Source/collections_map.c
	${CMAKE_SOURCE_DIR}/src/external/libc/collections/Source/collections_set.c
)

set(notifyd_sources
	${collections_sources}
	notifyd.c
	notify_proc.c
	pathwatch.c
	service.c
	${CMAKE_CURRENT_BINARY_DIR}/notify_ipcServer.c
	${CMAKE_CURRENT_BINARY_DIR}/notifyServer.c
)

add_darling_executable(notifyd ${notifyd_sources})
target_link_libraries(notifyd system bsm.0)

install(TARGETS notifyd DESTINATION libexec/darling/usr/sbin)
install(FILES com.apple.notifyd.plist DESTINATION libexec/darling/System/Library/LaunchDaemons)
install(FILES notifyd.8 DESTINATION libexec/darling/usr/share/man/man8)
install(FILES notify.conf.MacOSX RENAME notify.conf DESTINATION libexec/darling/private/etc)
