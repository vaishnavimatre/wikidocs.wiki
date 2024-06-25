**Volumes in docker**

•	Volume are persistant data stores implemented by the container engine.

•	The db-data volume is mounted at the /var/lib/backup/data and /etc/data container for backup and backend respectively

•	Running docker  compose up creates  the volume if it doesn’t already exist

•	Volumes are easier to back up or migrate than bind mounts.

•	We  can manage volumes using Docker CLI commands or the Docker API.

•	Volumes work on both Linux and Windows containers.

•	Volumes can be more safely shared among multiple Choose the -v or --mount flag

**Choose the -v or --mount flag**

•	In the case of named volumes, the first field is the name of the volume, and is unique on a given host machine. For anonymous volumes, the first field is omitted.

•	The second field is the path where the file or directory are mounted in the container.

•	The third field is optional, and is a comma-separated list of option

•	--mount: Consists of multiple key-value pairs, separated by commas and each consisting of a <key>=<value> tuple. The --mount syntax is more 
verbose than -v or --volume, but the order of the keys isn't significant, and the value of the flag is easier to understand.

•	The type of the mount, which can be bind, volume, or tmpfs. This topic discusses volumes, so the type is always volume.

•	The source of the mount. For named volumes, this is the name of the volume. For anonymous volumes, this field is omitted. Can be specified as source or src.

•	The destination takes as its value the path where the file or directory is mounted in the container. Can be specified as destination, dst, or target.
