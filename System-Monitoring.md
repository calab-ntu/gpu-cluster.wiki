## Temperature
* CPU : `sensors`
  > For CPU Threadripper 2000
  > Driver k10temp report 27 degree higher than actual temperature

* GPU : `nvidia-smi -a | grep 'GPU Current Temp'`

## Network Usage
* Command: `iftop`
  > This command only can be run in root privilege

## Node Status
* Check file at `/projectW/job_log/node_state_early`