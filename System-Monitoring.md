## Temperature
### Eureka
* CPU : `sensors`
  > For CPU Threadripper 2000
  > Driver k10temp report 27 degree higher than actual temperature
  > Ref. https://www.phoronix.com/news/Linux-4.18.6-k10temp-Correct
* GPU : `nvidia-smi -q | grep 'GPU Current Temp'`
### SPOCK
* CPU : `ipmitool sensor get 'CPU Temp.'`
  > This command only can be run in root privilege
* GPU : `nvidia-smi -a | grep 'GPU Current Temp'`

## Network Usage
* Command: `iftop`
  > This command only can be run in root privilege

## Node Status
* Node occupation status: `node`
* Monitor all node state : `cat /projectW/job_log/node_state_early`
  > This file will refresh every 10 minutes.