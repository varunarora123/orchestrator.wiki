This fork works for a pure binlog topology as shown below.

[[images/binlog_topology.gif]]

The forceful takeover can be done with the following command :
```
root@orchestrator1:~/go/src/github.com/outbrain/orchestrator# orchestrator -c force-master-takeover -i orch-master2.preprod-mysql -d orch-master1.preprod-mysql
```
 
orchestrator -c force-master-takeover -i orch-master2.preprod-mysql -d orch-master1.preprod-mysql

This would heal the topology as shown below.