### Physical Hardware within Galapagos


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