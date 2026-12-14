

India and USA  
India - Asia-soutth-1 fully setup 

Use - us-central-1 to us - east -1 


**Architecture**

GKE - for all internal workloads  

Region - pro  
**process** - all your pipeline gke, kafkaesque, secret  
data proc nodes  
stateful sets - (dragonfly - multithreaded redis, )

**store** - db workloads ( click house: cortex - Siem, Scala - product) mongo, keeper all are self hosted  
mysql managed by cloud  
backup in iceberg format  
related data)  
**external** - internet facing traffic from so portal , map goblet cloud run - containers or code 

Usa - 3projects  
  
CPU Family in cloud  
arm and intel- c4a cloud  
  
Spot nodes - what is it  
all of GKE nodes are spot nodes  
kube workloads  
manifest reads  
  
GKE - taint, compute class, labels, node tag  

  
current infra requirements- work with  femi

move us workloads to c4 a  
IAM setup
GKE is optimised  
  
realm terraform project to make IAC as a practice

See [[Trench Infrastructure]] for the expanded onboarding notes.
