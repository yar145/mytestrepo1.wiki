[Use FMC and FTD Smart License Registration and Common Issues to Troubleshoot](https://www.cisco.com/c/en/us/support/docs/security/firepower-management-center/215838-fmc-and-ftd-smart-license-registration-a.html)

VXLAN
[VXLAN and GENEVE Support](https://secure.cisco.com/secure-firewall/docs/vxlan-and-geneve-support)

[VxLAN configuration on FTD](https://community.cisco.com/t5/network-security/vxlan-configuration-on-ftd/td-p/4118320)

EIGRP
[Chapter: Enhanced Interior Gateway Routing Protocol (EIGRP)](https://www.cisco.com/c/en/us/td/docs/security/firepower/670/fdm/fptd-fdm-config-guide-670/fptd-fdm-eigrp.html)


## Troubleshooting FMC and Cisco Firepower

[Truobleshut as TAC](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2020/pdf/R6BGArNQ/TECSEC-3004.pdf)

[https://www.grandmetric.com/troubleshoot-fmc-firepower-sensor-communication/](https://www.grandmetric.com/troubleshoot-fmc-firepower-sensor-communication/)

**manage_procs.pl **

> expert
admin@FTDv:~$ sudo su
Password:
root@FTDv:/home/admin# manage_procs.pl

**pigtail **

**sftunnel_status.pl**

Another great tool inherited by Sourcefire is sftunnel_status.pl. It is a script that shows all details related to the communication between the sensor and the FMC. The most important are the outputs showing the status of the Channel A and Channel B. These are the management and the eventing channels. In more complex Cisco Firepower designs these are two separate physical connections which enhance the policy push time and the logging features.

[FTD registration with FMC](https://integratingit.wordpress.com/2018/10/20/ftd-registration-with-fmc/)

[Is your Cisco FTD’s Sending IPS Events to your FMC? Are you receiving them all?](https://www.lammle.com/post/is-your-cisco-ftds-sending-ips-events-to-your-fmc-are-you-receiving-them-all/)

**ls -lha /var/sf/detection_engines/221a35a4-6b7d-11eb-a196-4feda4364b2c/instance-1|grep bookmark**

and now we see the current events which should correlate with your FMC…if not, restart your “sftunnel” with the following command from expert mode:

**pmtool restartbyid sftunnel**

Then check again, and if you still don’t have events, restart the sfdatacorrelator with the following commands:

root@todd\\-Sourcefire3D:/var/sf/user_enforcement# 

**OmniQuery.pl -db mdb -e “select count(*) from rna_client_app_map;”**


[Cisco Secure Firewall 7.1 Release - Deployment with AWS Gateway Load Balancer](https://www.youtube.com/watch?v=EuXrVc2hpNk&ab_channel=CiscoSecureFirewall)

[Deploy a Cluster for Threat Defense Virtual in a Public Cloud](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/cluster/ftdv-cluster-public.html)

[FTDv Integration with AWS Transit Gateway](https://community.cisco.com/t5/network-security/ftdv-integration-with-aws-transit-gateway/td-p/4267100)


## pmtool

[Managing Firepower processes with pmtool](https://dependencyhell.net/2021/ftd-process-management)

---------------------------------------
pmtool disablebyid SFDataCorrelator
---------------------------------------


SFDataCorrelator | Processes various (event) data streams and correlates received data with other datasets. SFDC stitchestogether sensor events with vulnerability data available on FMC to enrich events but also processes things like user identity mappings and a lot of data correlation related tasks.
-- | --


[Database Integrity Check Failed on FirePOWER](https://www.speaknetworks.com/database-integrity-check-failed-on-firepower/)

Repair Database Integrity
pmtool disablebyid SFDataCorrelator
pmtool status | grep -i SFD

repair_table.pl -farms rna_flow_stats

mysql -padmin sfsnort -e "DROP TABLE rna_flow_stats_1455819600"
