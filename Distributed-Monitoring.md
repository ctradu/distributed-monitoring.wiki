
## Monitored nodes
### Node and App monitoring - Collectd
Each node is monitored using collectd.
Collectd allows collecting the following information: cpu, memory, disk, load, interfaces traffic.
Also cpu/memory information can be retrieved for desired applications.

**Installation**   
:information_source: On each monitored node install collectd.   

```
yum -y install collectd
```
Add this collectd cfg file
```
Hostname "dev1410.ctradu.ezuce.ro"
 
LoadPlugin interface
LoadPlugin cpu
LoadPlugin df
LoadPlugin load
LoadPlugin memory
LoadPlugin network
LoadPlugin processes
LoadPlugin filecount

<Plugin df>
    MountPoint "/"
    MountPoint "/var/lib/mongodb"
    IgnoreSelected false
    ReportByDevice false
    ReportReserved false
    ReportInodes false
</Plugin> 

<Plugin filecount>
    <Directory "/var/log/">
    	Instance "varlog"
	IncludeHidden false
	Recursive true
    </Directory>
</Plugin>    

<Plugin interface>
    Interface "eth0"
    IgnoreSelected false
</Plugin>
# Write info to a main collectdb server (if it exists)
<Plugin network>
    Server "172.16.10.100" "25826"
</Plugin>
<Plugin processes>
    ProcessMatch "redis" "sbin/redis-server"
    ProcessMatch "reach" "2.0/reach"
    ProcessMatch "mongodb" "bin/mongod"
    ProcessMatch "freeswitch" "bin/freeswitch"
</Plugin>
# Write info also to influxdb
LoadPlugin write_http
<Plugin "write_http">
  <URL "http://172.16.10.100:8079">
    Format "JSON"
  </URL>
</Plugin>

```

**Running**
`/etc/init.d/collectd start`

## Main node
:information_source: Install the following only on the main node, that aggregates the info from all other nodes.

Install node.js 'forever' and 'http-server'
```
npm install -g forever
npm install -g http-server
```

### Timeseries DB - InfluxDB
**Installation**
```
sudo rpm -Uvh http://s3.amazonaws.com/influxdb/influxdb-latest-1.x86_64.rpm
```
**Running**
`/etc/init.d/influxdb start`


### Collectd-InfluxDB proxy
**Installation** 
```
sudo yum -y install npm
sudo npm install -g optimist
npm install
git clone https://github.com/ctradu/collectd-influxdb-proxy
cd collectd-influxdb-proxy

```
**Start it**
```
sh start.sh <proxy_http_address>
sh start.sh 172.16.10.100
```

### Dashboard - Grafana
Get grafana from `grafana.org`   
```bash
wget http://grafanarel.s3.amazonaws.com/grafana-1.8.1.tar.gz
tar xzvf grafana-1.8.1.tar.gz
cd grafana-1.8.1

```
Modify the config file of grafana to point to the correct location of influxdb.
Now start it using any web server - example using the forever and http-server:
```bash
cd grafana-1.8.1
forever start /usr/lib/node_modules/http-server/bin/http-server -p 18000
```

### Install elasticsearch 
Used to store grafana dashboards
```bash
https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.3.4.noarch.rpm
service elasticsearch start
```

### Time sync
Be sure all nodes are in sync in regard to time.
Use ntp to keep time in sync on all machines.
Following a power outage or a wake-up from hibernate the first things to do (on all affected machines) are:   
```
/etc/init.d/ntpd stop
ntpdate 0.pool.ntp.org
hwclock -w
/etc/init.d/ntpd start
```