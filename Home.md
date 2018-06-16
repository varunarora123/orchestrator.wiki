This fork works for a pure binlog topology as shown below.

[[images/binlog_topology.gif]]

## Change 1
The forceful takeover can be done with the following command :
```
root@orchestrator1:~/go/src/github.com/outbrain/orchestrator# orchestrator -c force-master-takeover -i orch-master2.preprod-mysql -d orch-master1.preprod-mysql
```
This would heal the topology as shown below.

[[images/healed_binlog_topology.gif]]

## Change 2
In the case of an OS or machine crash of the master, the recover function called will be checkAndRecoverDeadMaster, rather than checkAndRecoverUnreachableMasterWithStaleSlaves. This will cause the recovery to start and call the pre failover hooks, heal the topology, and then the post failover hooks.