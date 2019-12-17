## Configuration to be added to /usr/lib/systemd/system/mariadb.service
### mariadb.service
```
LimitNOFILE=32768
LimitNPROC=65535 
```
## Configuration to be added to /etc/security/limits.conf
### limits.conf
```
mysql   soft    nofile          32768
mysql   hard    nofile          32768
```
## Configuration files to be created under /etc/my.cnf.d/
### encoding.cnf
```
[mysqld]

#
#   Description: If set to 0 (the default on Unix-based systems), table names and aliases and database names are compared in a case-sensitive manner. If set to 1 (the default on Windows), names are stored in lowercase and not compared in a case-sensitive manner. If set to 2 (the default on Mac OS X), names are stored as declared, but compared in lowercase.
#   Commandline: --lower-case-table-names[=#]
#   Scope: Global
#   Dynamic: No
#   Data Type: numeric
#   Default Value: 0 (Unix), 1 (Windows), 2 (Mac OS X)
#   Range: 0 to 2
lower_case_table_names=1

#
#    Description: Default collation used by the server. This is set to the default collation for a given character set automatically when character_set_server is changed, but it can also be set manually. Defaults may be different on some systems, see for example Differences in MariaDB in Debian.
#    Commandline: --collation-server=name
#    Scope: Global, Session
#    Dynamic: Yes
#    Data Type: string
#    Default Value: latin1_swedish_ci
#
collation_server=utf8mb4_general_ci

#
#    Description: Default character set used by the server. See character_set_database for character sets used by the default database. Defaults may be different on some systems, see for example Differences in MariaDB in Debian.
#    Commandline: --character-set-server
#    Scope: Global, Session
#    Dynamic: Yes
#    Data Type: string
#    Default Value: latin1
#
character_set_server=utf8mb4
```

### innodb.cnf
```
[mysqld]

#
#    Description: If set to 1, new XtraDB/InnoDB tables are created with data and indexes stored in their own .ibd file. If set to 0, the default, new tables are created in the system tablespace. Compression is only available with per table storage. Note that this value is also used when a table is re-created with an ALTER TABLE which requires a table copy.
#    Commandline: --innodb-file-per-table
#    Scope: Global
#    Dynamic: Yes
#    Data Type: boolean
#    Default Value: ON (>= MariaDB 5.5), OFF (<= MariaDB 5.3)
#
innodb_file_per_table=on

#
#    Description: InnoDB buffer pool size in bytes. The primary value to adjust on a database server with entirely/primarily XtraDB/InnoDB tables, can be set up to 80% of the total memory in these environments. If set to 2 GB or more, you will probably want to adjust innodb_buffer_pool_instances as well. See the XtraDB/InnoDB Buffer Pool for more on setting this variable, and also Setting Innodb Buffer Pool Size Dynamically if doing so dynamically.
#    Commandline: --innodb-buffer-pool-size=#
#    Scope: Global
#    Dynamic: Yes (>= MariaDB 10.2.2), No (<= MariaDB 10.2.1)
#    Data Type: numeric
#    Default Value: 134217728 (128MB)
#    Range: 5242880 (5MB) to 9223372036854775807 (8192PB)
#
innodb_buffer_pool_size=1G

#
#    Description: If innodb_buffer_pool_size is set to more than 1GB, innodb_buffer_pool_instances divides the InnoDB buffer pool into this many instances. The default was 1 in MariaDB 5.5, but for large systems with buffer pools of many gigabytes, many instances can help reduce contention concurrency. The default is 8 in MariaDB 10 (except on Windows 32-bit, where it varies according to innodb_buffer_pool_size, or from MariaDB 10.2.2, where it is set to 1 if innodb_buffer_pool_size < 1GB). Each instance manages its own data structures and takes an equal portion of the total buffer pool size, so for example if innodb_buffer_pool_size is 4GB and innodb_buffer_pool_instances is set to 4, each instance will be 1GB. Each instance should ideally be at least 1GB in size.
#    Commandline: --innodb-buffer-pool-instances=#
#    Scope: Global
#    Dynamic: No
#    Data Type: numeric
#    Default Value: <= MariaDB 10.0.3: 1
#    Default Value: >= MariaDB 10.0.4: 8, 1 (>= MariaDB 10.2.2 if innodb_buffer_pool_size < 1GB), or dependent on innodb_buffer_pool_size (Windows 32-bit)
#    Introduced: MariaDB 5.5.20
#
innodb_buffer_pool_instances=8

#
#    Description: Size in bytes of each log file in the log group. The combined size can be no more than 4GB prior to MariaDB 10.0, and no more than 512GB in MariaDB 10.0 and later. Larger values mean less disk I/O due to less flushing checkpoint activity, but also slower recovery from a crash.
#    Commandline: --innodb-log-file-size=#
#    Scope: Global
#    Dynamic: No
#    Data Type: numeric
#    Default Value: 50331648 (48MB) (from MariaDB 10.0), 5242880 (5MB) (before MariaDB 10.0)
#    Range: 1048576 to 512GB (1MB to 512GB) (>= MariaDB 10.0), 1048576 to 4294967295 (1MB to 4096MB) (<= MariaDB 5.5)
#
innodb_log_file_size=256M

#
#    Description: Size in bytes of the buffer for writing XtraDB/InnoDB log files to disk. Increasing this means larger transactions can run without needing to perform disk I/O before committing.
#    Commandline: --innodb-log-buffer-size=#
#    Scope: Global
#    Dynamic: No
#    Data Type: numeric
#    Default Value: 16777216 (16MB) >= MariaDB 10.1.9, 8388608 (8MB) <= MariaDB 10.1.8
#    Range: 262144 to 4294967295 (256KB to 4096MB)
#
innodb_log_buffer_size=64M
```

### limits.cnf
```
# this is only for the mysqld standalone daemon
[mysqld]

# Optimizing usage of cached data by
# SELECT COUNT(*) FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE='BASE TABLE'; for getting number of tables and
# show global status like '%Threads_connected%'; for getting threads.
# Then optimal amount of cache is: (threads) * (number of tables) / 2
table_open_cache=16383

# Next, we need to optimize the number of files opened
# it is table_open_cache * 2
open_files_limit=32768

#
# MEMORY CONSUMPTION:
# innodb_buffer_pool_size + key_buffer_size + max_connections * (sort_buffer_size + read_buffer_size + binlog_cache_size) + max_connections * 2097152
# 1073741824              + 8388608         + 256             * (262144           + 131072           + 32768)             + 256             * 2097152 = 1728053248 = 1,609375 GB
#

#
#    Description: The maximum number of simultaneous client connections. See also Handling Too Many Connections. Note that this value affects the number of file descriptors required on the operating system.
#    Commandline: --max-connections=#
#    Scope: Global
#    Dynamic: Yes
#    Data Type: numeric
#    Default Value: 151
#    Range: 1 to 100000
#
max_connections=256

#
#    Description: Time in seconds that the server waits for a connect packet before returning a 'Bad handshake'. Increasing may help if clients regularly encounter 'Lost connection to MySQL server at 'X', system error: error_number' type-errors
#    Commandline: --connect-timeout=#
#    Scope: Global
#    Dynamic: Yes
#    Type: numeric
#    Default Value: 10
#
connect_timeout=600

#
#    Description: Time in seconds the server will wait for a client connection to send more data before aborting the read. See also net_write_timeout and slave_net_timeout
#    Commandline: --net-read-timeout=#
#    Scope: Global, Session
#    Dynamic: Yes
#    Data Type: numeric
#    Default Value: 30
#    Range: 1 upwards
#
net_read_timeout=600

#
#    Description: Time in seconds to wait on writing a block to a connection before aborting the write. See also net_read_timeout and slave_net_timeout.
#    Commandline: --net-write-timeout=#
#    Scope: Global, Session
#    Dynamic: Yes
#    Data Type: numeric
#    Default Value: 60
#    Range: 1 upwards
#
net_write_timeout=600

#
#    Description: Maximum size in bytes of a packet or a generated/intermediate string. The packet message buffer is initialized with the value from net_buffer_length, but can grow up to max_allowed_packet bytes. Set as large as the largest BLOB, in multiples of 1024. If this value is changed, it should be changed on the client side as well. See slave_max_allowed_packet for a specific limit for replication purposes.
#    Commandline: --max-allowed-packet=#
#    Scope: Global
#    Dynamic: Yes
#    Data Type: numeric
#    Default Value:
#        16777216 (16M) >= MariaDB 10.2.4
#        4194304 (4M) >= MariaDB 10.1.7
#        1048576 (1MB) <= MariaDB 10.1.6
#        1073741824 (1GB) (client-side)
#    Range: 1024 to 1073741824
#
max_allowed_packet=32M

#
#    In MySQL 5.6.6 and later, this variable sets the maximum packet size for the
#    slave SQL and I/O threads, so that large updates using row-based replication
#    do not cause replication to fail because an update exceeded
#    max_allowed_packet.
#
#    This global variable always has a value that is a positive integer multiple
#    of 1024; if you set it to some value that is not, the value is rounded down
#    to the next highest multiple of 1024 for it is stored or used;
#    setting slave_max_allowed_packet to 0 causes 1024 to be used.
#    (A truncation warning is issued in all such cases.) The default and maximum
#    value is 1073741824 (1 GB); the minimum is 1024.
#
#
#    slave_max_allowed_packet can also be set at startup,
#    using the --slave-max-allowed-packet option.
#
slave_max_allowed_packet=32M

#
#    Description: Time in seconds that the server waits for an interactive connection (one that connects with the mysql_real_connect() CLIENT_INTERACTIVE option) to become active before closing it. See also wait_timeout.
#    Commandline: --interactive-timeout=#
#    Scope: Global, Session
#    Dynamic: Yes
#    Data Type: numeric
#    Default Value: 28800
#    Minimum Value: 1
#
interactive_timeout=31536000

#
#    Description: Time in seconds that the server waits for a connection to become active before closing it. The session value is initialized when a thread starts up from either the global value, if the connection is non-interactive, or from the interactive_timeout value, if the connection is interactive.
#    Commandline: --wait-timeout=#
#    Scope: Global, Session
#    Dynamic: Yes
#    Type: numeric
#    Default Value: 28800
#    Range: 1 to 2147483
#
wait_timeout=31536000
```
### log.cnf
```
# This group is only read by MariaDB servers, not by MySQL.
# If you use the same .cnf file for MySQL and MariaDB,
# you can put MariaDB-only options here
[mariadb]

#
#    Description: If set to 0, the default unless the --general-log option is used, the general query log is disabled, while if set to 1, the general query log is enabled. See log_output for how log files are written. If that variable is set to NONE, no logs will be written even if general_query_log is set to 1.
#    Commandline: --general-log
#    Scope: Global
#    Dynamic: Yes
#    Data Type: boolean
#    Default Value: 0
#
general_log=1

#
#    Description: Name of the general query log file. If this is not specified, the name is taken from the log-basename setting or from your system hostname with .log as a suffix.
#    Commandline: --general-log-file=file_name
#    Scope: Global
#    Dynamic: Yes
#    Data Type: file name
#    Default Value: host_name.log
#
general_log_file=/var/log/mariadb/general.log

#
#    Description: If set to 0, the default unless the --slow-query-log option is used, the slow query log is disabled, while if set to 1 (both global and session variables), the slow query log is enabled. MariaDB 10.1 added support for session variables.
#    Commandline: --slow-query-log
#    Scope: Global, Session (MariaDB 10.1)
#    Dynamic: Yes
#    Data Type: boolean
#    Default Value: 0
#    See also: See log_output to see how log files are written. If that variable is set to NONE, no logs will be written even if slow_query_log is set to 1.
#
slow_query_log=1

#
#    Description: Name of the slow query log file.
#    Commandline: --slow-query-log-file=file_name
#    Scope: Global
#    Dynamic: Yes
#    Data Type: file name
#    Default Value: host_name-slow.log
#
slow_query_log_file=/var/log/mariadb/slow.log

#
#    Description: Specifies the name of the error log. If --console is specified later in the configuration (Windows only) or this option isn't specified, errors will be logged to stderr. If no name is provided, errors will still be logged to hostname.err.
#    Commandline: --log-error[=name]
#    Scope: Global
#    Dynamic: No
#    Data Type: file name
#    Default Value: (empty string)
#
log_error=/var/log/mariadb/error.log

#
#    Commandline: --plugin-load-add=name
#    Description: Takes the same type of arguments that --plugin-load does and complements --plugin-load by appending its argument to the list specified by --plugin-load. So --plugin-load can be considered a composite option consisting of resetting the plugin load list and then calling --plugin-load-add to process the argument. Note that the order in which you specify --plugin-load and --plugin-load-add is important : "--plugin-load=x --plugin-load-add=y" will be equivalent to "--plugin-load=x,y" whereas "--plugin-load-add=y --plugin-load=x" will be equivalent to "plugin-load=x".
#    Introduced: MariaDB 10.0.1
#
plugin-load-add=server_audit.so

#
#    Description: Enables/disables the logging. Expected values are ON/OFF. For example: SET GLOBAL server_audit_logging=on If the server_audit_output_type is FILE, this will actually create/open the logfile so the server_audit_file_path should be properly specified beforehand. Same about the SYSLOG-related parameters. The logging is turned off by default.
#    Commandline: --server-audit-logging[={0|1}]
#    Scope: Global
#    Dynamic: Yes
#    Data Type: boolean
#    Default Value: OFF
#
server_audit_logging=ON

#
#    Description: When server_audit_output_type=file, sets the path and the filename to the log file. If the specified path exists as a directory, then the log will be created inside that directory with the name 'server_audit.log'. Otherwise the value is treated as a filename. The default value is 'server_audit.log', which means this file will be created in the database directory.
#    Commandline: --server-audit-file-path=value
#    Scope: Global
#    Dynamic: Yes
#    Data Type: string
#    Default Value: server_audit.log
#
server_audit_file_path=/var/log/mariadb/

#
#    Description: If set it specifies the set of types of events to log. For example: SET GLOBAL server_audit_events='connect, query'
#    Commandline: --server-audit-events=value
#    Scope: Global
#    Dynamic: Yes
#    Data Type: string
#    Default Value: Empty string
#    Valid Values: CONNECT, QUERY and TABLE (QUERY_DDL, QUERY_DML added in 1.2.0 and QUERY_DCL added in 1.3.0)
#
server_audit_events = 'CONNECT,QUERY,TABLE'
```