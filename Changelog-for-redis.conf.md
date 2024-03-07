# Changelog for [redis.conf](https://github.com/UNRA1DUser/unraid-docker-templates/blob/main/.conf/redis.conf)
Original file is from redis Server with the Default Config -> https://github.com/redis/redis/blob/7.2/redis.conf


## My Changes to get rid of the Warnings

| Message  | Changes | Reason |
| ------------- | ------------- | ------------- |
| Warning: Could not create server TCP listening socket ::1:6379: bind: Cannot assign requested address | "bind 127.0.0.1 -::1" to "bind 127.0.0.1" | Because we are not using Ipv6 |
| Failed to write PID file: Permission denied | "pidfile /var/run/redis_6379.pid" to "#pidfile /var/run/redis_6379.pid" | Commented this out because the daemonize is set to "no" |
| WARNING Memory overcommit must be enabled! Without it, a background save or replication may fail under low memory condition. Being disabled, it can also cause failures without low memory condition, see https://github.com/jemalloc/jemalloc/issues/1328. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect. | - | The setting itself determines how the OS responds to memory allocation requests from applications, with the options being (take some of this with a grain of salt, been a while): 0 - default, responds to allocation requests via an algorithm to determine how much memory can be allocated based on currently reserved, free, and committed memory. Typically safe. 1 - always  accept any memory allocation request, regardless of (anything). 2 - never overcommit memory (never reserve more memory than actually exists, e.g. fail the allocation request if not enough exists). In a system like unraid where we've no swap by default, setting to 1 could be problematic for some, especially lower memory systems, and should (I feel at least) have *some* kind of consideration from the user prior to making such a change. There are numerous use cases where it's beneficial to set vm.overcommit_memory=1, just have to be aware of the consequences... Which are potentially crashing your server if unraid attempts to allocate memory for itself (mover running, parity check, file access, etc) when there's not enough available. [Link](https://forums.unraid.net/topic/47527-tips-and-tweaks-plugin-to-possibly-improve-performance-of-unraid-and-vms/?do=findComment&comment=1306662) |


