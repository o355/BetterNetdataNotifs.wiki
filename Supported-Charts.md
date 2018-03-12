At this time these charts are supported. In addition to the chart listing, the threshold and interval average defaults are listed below.

### system.cpu
* Threshold: <80% total CPU usage
* Interval: 60 seconds

### system.ram
* Threshold: >5% RAM free
* Interval: 240 seconds

### system.net
* Threshold: <250 Mbps received, <100 Mbps sent
* Interval: 30 seconds

### system.ipv4
* Threshold: <250 Mbps received, <100 Mbps sent
* Interval: 30 seconds

### system.ipv6
* Threshold: 250 Mbps received, 100 Mbps sent
* Interval: 30 seconds

### system.forks
* Threshold: <10 process/s started
* Interval: 60 seconds


### system.idlejitter
* Threshold: <4,000 microseconds/lost at max
* Interval: 60 seconds

### system.entropy
* Threshold: >50
* Interval: 120 seconds

### mem.available
* Threshold: >50 MB
* Interval: 120 seconds

### There are up to 10 available disk names. Replace disk name with the disk name of your choosing.

### disk_backlog.diskname
* Threshold: <10,000ms
* Interval: 120 seconds

### disk_util.diskname
* Threshold: <99.50%
* Interval: 240 seconds

### There are up to 10 available disk space utilization paths. Replace `_` with the disk path of your choosing. Replace `/` with `_`. Root drive is `_`, and is always available.

### disk_space._ 
* Threshold: >5% of available disk space
* Interval: 480 seconds

### disk_inodes._
* Threshold: >2% of available inodes
* Interval: 240 seconds

### For the section below, the ipv4 prefix is used, but the same data exists for ipv6 data as well.

### ipv4.tcperrors
* Threshold: Combined more than 50 packets/s errors
* Interval: 120 seconds

### ipv4.udperrors
* Threshold: Combined more than 50 packets/s errors
* Interval: 120 seconds

### For the following CPU/memory usage fields, you need to provide BNN with your CPU cores and memory amount. In a later release BNN will be able to do this automatically.

### services.cpu
* Threshold: Any one service consuming more than 75% CPU usage
* Interval: 60 seconds

### services.mem_usage
* Threshold: Any one service consuming more than 75% memory usage 
* Interval: 120 seconds

### apps.cpu
* Threshold: Any one app consuming more than 75% CPU usage
* Interval: 60 seconds

### apps.mem
* Threshold: Any one app consuming more than 75% memory usage
* Interval: 120 seconds

### users.cpu
* Threshold: Any one user consuming more than 75% CPU usage
* Interval: 60 seconds

### users.mem
* Threshold: Any one user consuming more than 75% memory usage
* Interval: 120 seconds


## Optional extensions

Coming soon.

