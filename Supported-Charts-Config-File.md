At this time these charts are supported. In addition to the chart listing, the threshold and interval average defaults are listed below.

The interval for most of this document defines how much data BNN is averaging for an alert. I don't plan on implementing or ever having BNN getting data, counting how long that data is above the threshold, and alerting if it's been such for over the interval.

It'd be dumb if at 59 seconds in, CPU usage dipped to 79% (while it was at 81% for 59 seconds), and then have it reset the timer.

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

### There are unlimited disk paths available. Replace `_` with the disk path of your choosing. Replace `/` with `_`. Root drive is `_`, and is always available. To configure additional drives, use the configuration file, and put raw disk drive names in an array.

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

### For the following CPU/memory usage fields, you need to provide BNN with your CPU cores and memory amount. In a later release BNN will be able to do this automatically. At this time this data can be inputted in the configuration file.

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

## Temperature
For temperature notifications to work, you'll need to provide how many cores you have (

### sensors.coretemp_isa_0000_temperature
* Threshold: User-defined, greater than (defaults to above 85 centigrade)
* Interval: 60 seconds

### Fans
Fans are supported in BNN. To enable fan monitoring, you'll need:
* The chart name for the fan (on one of my servers it's sensors.dell_smm_virtual_0_fan)
* How many fans are in the graph 
* Which fan you want to get alerted about in order of fan name in netdata. In a later release you'll be able to allow for averaging of fan speed, and getting alerted about multiple fans.

## UPS
BNN supports UPS notifications with apcupsd for APC uninterruptible power supplies.

I have an APC Back-UPS 850VA connected to my server, and that's what will be used for testing. I do have occasional issues with data outright dropping out, however. See what works for you.
### apcupsd_local.load
* Threshold: Load <90%
* Interval: 90 seconds

### apcupsd_local.charge
* Threshold: Charge >15%
* Interval: 30 seconds (the charge IS NOT getting averaged, instead we check for a low charge for 30 seconds continuously.)

### apcupsd_local.time
* Threshold: Time >5 minutes
* Interval: 30 seconds (the time remaining is NOT getting averaged, instead we check for a low time remaining for 30 seconds continuously.)

### apcupsd_local.battery_voltage
* Threshold: 'belownominal' (BNN will calculate if the voltage is below the nominal voltage), or define a set voltage
* Interval: 30 seconds (the voltage isn't getting averaged)

### apcupsd_local.input_voltage
* Nominal voltage: 110V (enter in a different voltage for your country if you have to, 110V is based off of the US grid, and BNN is developed in the US)
* Threshold: Voltage is equal to or more than 50% less than the nominal voltage
* Interval: 20 seconds (input voltage isn't getting averaged)

## apache
BNN supports apache.

### apache_local.requests
* Threshold: More than 50 requests/s
* Interval: 60 seconds

### apache_local.net
* Threshold: Equal to or more than 10,000 kilobits/s sent
* Interval: 60 seconds

### apache_local.workers
* Threshold: Equal to or less than 10% of workers idle
* Interval: 120 seconds

### fail2ban
BNN supports fail2ban statistics. In a future release BNN will support individual jail configurations.

### fail2ban.jails_bans
* Threshold: <0.10 bans/s
* Interval: 30 seconds

### fail2ban.jails_in_jail
* Threshold: =< 20 IPs in jail
* Interval: 120 seconds

#