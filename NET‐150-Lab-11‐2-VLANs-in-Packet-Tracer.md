In this lab we connected the router to the 3rd floor switch which allowed the VLANs to communicate between each other.

**Problems**
* The main problem was that the networks couldn't communicate between each other. The pcs could communicate within their VLANs but not outside of it
* When I thought I fixed that problem, I checked and apparently MKT and ACT could communicate between each other but no one could communicate with ENG.

**Solutions**
* I quadruple checked all of the VLAN configurations, and IP addresses on every device. ENG-PC2 had the wrong IP address and I fixed that but it didn't fix that particular problem. 