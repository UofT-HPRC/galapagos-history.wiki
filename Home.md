### Welcome to the Galapagos Wiki!

Galapagos is a heterogeneous hardware stack for deploying multi-FPGA and CPU libraries.
This stack at the lowest level abstracts away these devices to appear as streaming devices, and at higher levels create clusters and communication layers for these heterogeneous devices to communicate. 
We provide abstractions through several layers of a hardware stack. 

The stack can be seen below:

[[https://github.com/UofT-HPRC/galapagos/blob/master/doc/stack.png|alt=octocat]]

Similar to the OSDI networking stack each layer of abstraction provides APIs for the layer above. Having multiple layers rather than one large monolithic layer provides users the flexibility to choose their layer of abstraction. Furthermore allows users to modify layers to their specific domain (as an example we have a Machine Learning domain specific layer). 

## Physical Hardware