# Info specific to ONS 
https://events.linuxfoundation.org/events/open-networking-summit-north-america-2019/attend/

# setup scripts
https://wiki.onap.org/display/DW/Cloud+Native+Deployment
# ssh keys
onap_rsa and onap_rsa.pub
# security groups
all 0.0.0.0/0 open in/out
# rbac
for rancher/k8s dashboards - I need to immediately register with github oauth as the VPC is public (to avoid the RU cryptominers that arrive within 24h to exploit the k8s 10249-10255 ports) - I should be able to add your github account

changed to user: o****m pass: a************s
# IP/DNS access
use the EIP to setup rancher, otherwise you can use the domain name

onap.cloud = azure

ons.zone = aws

onap.info = windriver (private ips)


# AWS systems - ons.zone
Azure VMs are full price and rebootable - AWS VMs are spot and not rebootable (can be AMI'd to save state)

setup: https://wiki.onap.org/display/DW/Cloud+Native+Deployment#CloudNativeDeployment-AmazonAWS
and
https://wiki.onap.org/display/DW/Cloud+Native+Deployment#CloudNativeDeployment-Scriptedundercloud(Helm/Kubernetes/Docker)andONAPinstall-clustered

Self serve if you need a console account.  Try to use the us-east-2 ohio DC and use the spot market (to get 85% off) - use R4 instances to avoid market fluctuations - cost is $10/day for a 128g level VM/set-of-VMs with 160G EBS volume.
You cannot reboot spot VMs - you will loose them, create an AMI for backup


## Long Duration cluster
ubuntu@master0-13.ons.zone, rancher 1.6.25, cluster (master0.ons.zone is the host), NFS=EFS

##Master (Ami'd)
http://master.ons.zone:8880

##slaves
Using 32g/4cpu R4.xlarge nodes (the 16vms are too slow) - 

##EFS/NFS

## state
Let me know when you are using the cluster - for now I am turning down 4 of the 6 nodes to save.  

`ubuntu@ip-172-31-4-133:~$ kubectl top nodes

NAME                                          CPU(cores)   CPU%      MEMORY(bytes)   MEMORY%   

ip-172-31-0-109.us-east-2.compute.internal    1880m        47%       18697Mi         61%    
   
ip-172-31-29-55.us-east-2.compute.internal    2098m        52%       25976Mi         84%    
   
ip-172-31-31-78.us-east-2.compute.internal    2820m        70%       18056Mi         59%   
    
ip-172-31-34-192.us-east-2.compute.internal   3847m        96%       17626Mi         57%  
     
ip-172-31-42-189.us-east-2.compute.internal   980m         24%       24008Mi         78%  
     
ip-172-31-7-225.us-east-2.compute.internal    2837m        70%       21985Mi         71% 
    
`


# Azure Systems - ons.zone
Azure VMs are full price and rebootable - AWS VMs are spot and not rebootable (can be AMI'd to save state)

Jumpbox/AZ cli = ubuntu@onap-dmz.onap.cloud

setup: https://wiki.onap.org/display/DW/Cloud+Native+Deployment#CloudNativeDeployment-Scriptedundercloud(Helm/Kubernetes/Docker)andONAPinstall-SingleVM

This account is managed by Dan - you can get a SSO account - we look to have about 1024G ram for each DC - cost per 128G vm is close to $60/day

If the k8s cluster is down after 2 weeks - reboot the VM

## Long Duration single VMs
Note: these have the onap template manually modified to accept >110 pods
ubuntu@ons0.onap.cloud, 137.116.80.67, rancher 1.6.25/casablanca 3.0.1-ONAP tag, no SO openstack config!,single 256g vm - no NFS, 500G HD

UP OK
http://azure0.ons.zone:8880
ubuntu@azure0.ons.zone

UP OK - owned by Glen
http://azure1.ons.zone:8880
ubuntu@azure1.ons.zone, 52.167.128.66, rancher 1.6.25/casablanca 3.0.1-ONAP tag, no SO openstack config!, single 256g vm - no NFS, 500G HD


# deploying ONAP pods
follow
https://wiki.onap.org/display/DW/Cloud+Native+Deployment#CloudNativeDeployment-Scriptedundercloud(Helm/Kubernetes/Docker)andONAPinstall-SingleVM

edit your dev0.yaml first with all SO parameters - turn off all the enabled flags if your are running a managed deploy (-f true)

sudo nohup ./cd.sh -b 3.0.1-ONAP -e onap -p false -n nexus3.onap.info:10001 -f true -s 300 -c true -d false -w false -r false
