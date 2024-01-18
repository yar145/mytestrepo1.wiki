[Amazon EC2 On-Demand Pricing](https://aws.amazon.com/ec2/pricing/on-demand/)

[AWS VPN pricing](https://aws.amazon.com/vpn/pricing/)

**0.05 per Site-to-Site VPN connection per hour**

Data transfer out on AWS Site-to-Site VPN incurs data transfer out charges that are explained in the EC2 on-demand pricing page.
[Data Transfer](https://aws.amazon.com/ec2/pricing/on-demand/)


Data Transfer OUT From Amazon EC2 To Internet	
AWS customers receive** 100GB o**f data transfer out to the internet free each month, aggregated across all
AWS Services and Regions (except China and GovCloud). The 100 GB free tier for data transfer out to the internet
is global and does not apply separately or individually to AWS Regions.	
First** 10 TB / Month	.09 per GB**

_Data Transfer OUT From Amazon EC2 To Europe (Ireland)_	**.02 per GB**

_Data Transfer within the same AWS Region_ 
Data transferred "in" to and "out" from Amazon EC2, Amazon RDS, Amazon Redshift, Amazon DynamoDB Accelerator (DAX), and Amazon ElastiCache instances, Elastic Network Interfaces or **VPC Peering connections across Availability Zones** in the same AWS Region is charged at **.01/GB** in each direction.
IPv4: Data transferred “in” to and “out” from public or Elastic IPv4 address is charged at **.01/GB **in each direction.
IPv6: Data transferred “in” to and “out” from an IPv6 address in a different VPC is charged at** .01/GB** in each direction.

Data transferred between Amazon EC2, Amazon RDS, Amazon Redshift, Amazon ElastiCache instances, and Elastic Network Interfaces in the same Availability Zone is free.


Pricing examples
Pricing example 1: Site-to-Site VPN

You create an AWS Site-to-Site VPN connection to your Amazon VPC in US East (Ohio). The connection is active for 30 days, 24 hours a day. You transfer 1,000 GB in and transfer 500 GB out through this connection.

AWS Site-to-Site VPN connection fee: There is an hourly fee for AWS Site-to-Site VPN, while connections are active. For the US East (Ohio) Region, the fee is $0.05 per hour. You pay $36.00 per month in connection fees.
Data transfer out fee: The first 100 GB are free, so you pay for 400 GB at $0.09 per GB. You pay $36.00 per month in data transfer out fees.
You pay $72.00 per month for AWS Site-to-Site VPN.

Pricing example 2: Accelerated Site-to-Site VPN

You create an Accelerated Site-to-Site VPN connection from your Amazon VPC in US East (Ohio) to a remote site in Europe. The connection is active for 30 days, 24 hours a day. You transfer 1,000 GB in and 500 GB out through that connection.

Accelerated Site-to-Site VPN connection fee: There is an hourly fee for Accelerated Site-to-Site VPN, while connections are active. For the US East (Ohio) Region, the fee is $0.05 per hour. You pay $36.00 per month in connection fees.
Data transfer out fee: The first 100 GB are free, so you are charged for 400 GB at $0.09 per GB. You pay $36.00 per month in data transfer out fees.
AWS Global Accelerator hourly fee: You pay hourly for two Global Accelerators for each hour the connection is active. The hourly fee for each Global Accelerator is $0.025, or $0.05 per hour. You pay $36.00 per month in Global Accelerator hourly fees. 
Accelerated Site-to-Site VPN Data Transfer Premium fee: The fee for VPN Data Transfer Premium is decided by the larger direction of data transfer, in this case 1,000 GB of data transferred in. The fee is $0.015 per GB for 1,000 GB of traffic between Regions in America and Europe. You pay $15.00 per month in Accelerated Site-to-Site VPN Data Transfer Premium fees.
You pay $123.00 per month for Accelerated Site-to-Site VPN.


AWS Client VPN endpoint association	$0.10 per hour
AWS Client VPN connection	$0.05 per hour



## AWS route tables
[AWS Route Table Concepts and How Route Tables Work](https://blog.claydesk.com/aws-route-table-concepts/)

[Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html#gateway-route-table-routes)


## AWS Private Link , VPC EndPoints
[AWS PrivateLink | VPC Endpoint Service | Demo](https://www.youtube.com/watch?v=0bHXWIM4_0o&t=864s)

[AWS VPC Endpoints](https://www.youtube.com/watch?v=6QS9YFGu5WI)

**Gateway Endpoint**

![image](https://user-images.githubusercontent.com/103827443/178102065-d418d32a-48dc-4870-95de-5e6d6c4a7f98.png)

![image](https://user-images.githubusercontent.com/103827443/178102239-2a230806-7948-42d2-b8ab-964bfc855488.png)

**Interface Endpoint**

![image](https://user-images.githubusercontent.com/103827443/178102413-cbd2fa29-59db-4289-ae65-ff6ca630d75b.png)

![image](https://user-images.githubusercontent.com/103827443/178102468-e4fb60bf-59dd-4f15-800c-32b9e2367c37.png)

![image](https://user-images.githubusercontent.com/103827443/178102500-1d75f810-875b-46ab-856b-4e4a8bacad8c.png)

**Private Link  vs VPC Peering**

![image](https://user-images.githubusercontent.com/103827443/178102534-aec97a94-f483-4981-8120-9eb05f6713a6.png)




https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/create/template?stackName=near-realtime-pricing-calculator&templateURL=http://s3.amazonaws.com/concurrencylabs-cfn-templates/lambda-near-realtime-pricing/function-plus-schedule.json


[Now you can calculate AWS cost in near real-time for your serverless applications](https://www.concurrencylabs.com/blog/calculate-near-realtime-pricing-serverless-applications/)

[Concurrency Labs - AWS Price Calculator tool](https://github.com/concurrencylabs/aws-pricing-tools/blob/master/functions/calculate-near-realtime.py)

## GWLB

[Access virtual appliances through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-gateway-load-balancer.html)

![](https://docs.aws.amazon.com/images/vpc/latest/privatelink/images/gateway-load-balancer-endpoint.png)

[How to integrate Linux instances with AWS Gateway Load Balancer](https://aws.amazon.com/blogs/networking-and-content-delivery/how-to-integrate-linux-instances-with-aws-gateway-load-balancer/)

https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler

imspections methods

[Centralized inspection architecture with AWS Gateway Load Balancer and AWS Transit Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-inspection-architecture-with-aws-gateway-load-balancer-and-aws-transit-gateway/)

[Amazon VPC Routing Enhancements Allow You to Inspect Traffic Between Subnets In a VPC](https://aws.amazon.com/blogs/aws/inspect-subnet-to-subnet-traffic-with-amazon-vpc-more-specific-routing/)

[Deployment models for AWS Network Firewall with VPC routing enhancements](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall-with-vpc-routing-enhancements/)

[Implementing third-party firewall appliances in AWS: Comparing two methods](https://aws.amazon.com/blogs/publicsector/implementing-third-party-firewall-appliances-aws-comparing-two-methods/)

[Best practices for deploying Gateway Load Balancer](https://aws.amazon.com/blogs/networking-and-content-delivery/best-practices-for-deploying-gateway-load-balancer/)

Choose one-arm or two-arm firewall deployment modes for egress traffic inspection
Choose one-arm or two-arm firewall deployment modes for SSL/TLS traffic inspection


CISCO

[Cisco Secure Firewall 7.1 Release - Deployment with AWS Gateway Load Balancer](https://www.youtube.com/watch?v=EuXrVc2hpNk)

Are there any notes on how to configure the firewall for hair-pinning the traffic through the firewall as it nolonger has the traditional inside/outside setup? (see upper)

AWS Gateway Load Balancer and Geneve Single-Arm Proxy
[Deploy a Cluster for Threat Defense Virtual in a Public Cloud](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/cluster/ftdv-cluster-public.html)

![](https://www.cisco.com/c/dam/en/us/td/i/400001-500000/450001-460000/459001-460000/459911.jpg)


Configure Geneve Interfaces
[Configure Geneve Interfaces](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/710/management-center-device-config-71/interfaces-settings-ifcs-firewall.html#Cisco_Generic_Topic.dita_1778151e-e768-4581-a67d-be555f8ca57c)

Geneve is an encapsulation network protocol similar to Virtual eXtensible Local Area Network (VXLAN).

The FTDv supports Amazon Web Services (AWS) Gateway Load Balancer, which combines a transparent network gateway (that is, a single entry and exit point for all traffic) and a load balancer that distributes traffic and scales the virtual appliances such as the FTDv with the demand.

The FTDv deployed on AWS platform supports only the single-arm proxy mode.


PA

[Associate a VPC Endpoint with a VM-Series Interface](https://docs.paloaltonetworks.com/vm-series/10-1/vm-series-deployment/set-up-the-vm-series-firewall-on-aws/vm-series-integration-with-gateway-load-balancer/integrate-the-vm-series-with-an-aws-gateway-load-balancer/associate-a-vpc-endpoint-with-a-vm-series-interface)

![](https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/dita/_graphics/10-1/virtualization/aws/aws-gwlb-vpc-interface-association.png/jcr:content/renditions/original)

[Supported Cloud NGFW for AWS Deployments](https://docs.paloaltonetworks.com/cloud-ngfw/aws/cloud-ngfw-on-aws/getting-started-with-cloud-ngfw-for-aws/supported-cloud-ngfw-deployments)


FortiGate

[Configuring FortiGate in AWS](https://docs.aviatrix.com/documentation/latest/firewall-and-security/firenet-fortigate-aws.html?expand=true)

In this document, we provide an example to set up the FortiGate Next Generation Firewall instance for you to validate that packets are sent to the FortiGate Next Generation Firewall for VPC-to-VPC and from VPC-to-Internet traffic inspection.

Creating Static Routes for Routing of Traffic VPC to VPC
Packets to and from TGW VPCs, as well as on-premises, will be hairpinned off the LAN interface. As such, you need to configure appropriate route ranges that you expect traffic for packets that need to be forward back to TGW. For simplicity, you can configure the FW to send all RFC 1918 packets to LAN port, which sends the packets back to the TGW.

https://docs.aviatrix.com/documentation/latest/firewall-and-security/_images/fortigate-policy-vpc.png


## AWS diagrams, architecture, security

[List of open source tools for AWS security: defensive, offensive, auditing, DFIR, etc.  Topics](https://github.com/toniblyx/my-arsenal-of-aws-security-tools)

[AWS Vault](https://github.com/99designs/aws-vault)

[cartography](https://github.com/lyft/cartography)

[ cloudmapper](https://duo-labs.github.io/detail.html?cloudmapper)

[former2](https://former2.com/)

[holori](https://app.holori.com/dashboard/projects)

[CloudCraft: Create smart AWS and Azure diagrams](https://www.cloudcraft.co/)

[HAVA: AUTOMATED CLOUD DIAGRAMS](https://www.hava.io/)

