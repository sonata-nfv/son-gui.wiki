# View Monitoring Data
GUI provides monitoring data related to the components comprising the Sonata service platform and also the deployed VNFs. This information is organized in two views (named 'Service platform' and 'VNFs' ) under the Monitoring menu. 

### 1. Service platform Data
The user can access the monitoring data of the Sonata Service Platform by clicking on 'Service platform' sub menu. Next, he can choose one of the machines which host the components of Sonata SP.    

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/sp_mon_data.png" width="75%" height="75%" />

In the following view we can see some standard graphs showing generic monitoring metrics like cpu usage, memory usage etc. 

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/sp_ram.png" width="75%" height="75%" />

As shown in next figure, the administrator is able to check the performance of the services (running as containers) which consists the Sonata SP.

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/sp_containers.png" width="75%" height="75%" />

Sonata GUI provides a reconfiguration mechanism which gives the user the ability to create new graphs based on metrics of his choice. Is it shown in next figures, user can add a new chart following the steps:


### a. Click on the 'add chart' button  

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/add_chart.png" width="25%" height="25%" />

### b. Select chart characteristics (metric, time duration etc) 

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/chart_conf.png" width="25%" height="25%" />

### New chart

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/new_chart.png" width="25%" height="25%" />

### 2. VNF Data
Developers can use the 'VNFs' view in order to access to monitoring data that are related with the VNFs of their Network services. 

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/vnf_mon_view.png" width="75%" height="75%" />

The presented graphs provide information about the current status of each vnf in terms of cpu, memory usage etc.  

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/vnf_cpu.png" width="75%" height="75%" />

<p align="center"><img src="https://github.com/sonata-nfv/son-gui/wiki/images/vnf_ram.png" width="75%" height="75%" />