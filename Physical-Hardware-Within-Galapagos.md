# Physical Hardware within Galapagos


## Datacenter Setup

This page provides more details on the Physical Hardware that we have setup within the University of Toronto for Galapagos. 
The same principals we use to build on top of our physical hardware can be applied to your own setup. 

We built our cluster within the SAVI datacenter (More information can be found https://www.ece.utoronto.ca/research/centres/savi/)

SAVI is a multi-tier Canada wide Heterogeneous Datacenter. 
There is a CORE tier consisting of large CPU servers, this tier is further from the user and used for large batch compute (non latency-sensitive operations). 

This core is connected through high bandwidth links to EDGES dispersed around Canada (from Victoria to Montreal). An EDGE is a miniature data center consisting of several racks (on the order of tens of racks). 
These EDGEs can be heterogeneous consisting of CPUs, FPGAs, Wireless Access Points etc. 

Below is a figure showing the SAVI datacenter.

[[https://github.com/UofT-HPRC/galapagos/blob/master/doc/savi.png|alt=savi]]

## Heterogeneous FPGA Hardware EDGE

We are currently developing our heterogeneous FPGA/CPU cluster on one of these aforementioned edges. 
Our FPGAs are either PCIe connected to an x86 CPU server or an arm processor. 
The connection to a CPU provides the control path to the FPGA.
Our FPGAs are also connected to a network backplane via an Ethernet port (either 10G, 100G).
Below is a figure showing the heterogeneous setup of our edge. Note the heterogeneous network connections and CPU/FPGA connections. 

[[https://github.com/UofT-HPRC/galapagos/blob/master/doc/galapagos_phy_hw.png|alt=phy_hw]]

Our PCIe connected FPGAs include the Alphadata 7v3 (connected to 10G switch), Alphadata 8v3 (connected to 100G switch), and the Alphadata 8k5 (connected to 10G switch). The CPUs that are connected to these FPGAs are connected to the 10G switch.

Our ARM FPGA is the Fidus Sidewinder FPGA (connected to 100G switch for data, ARM connected to 1G switch).